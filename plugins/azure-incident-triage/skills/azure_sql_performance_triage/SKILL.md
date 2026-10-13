---
name: azure_sql_performance_triage
description: Triage Azure SQL Database performance and availability incidents. Use when asked about a slow database, high CPU or DTU, query timeouts, blocking, deadlocks, connection failures, or a database hitting its storage or worker limits.
---

# Azure SQL Performance Triage

## Purpose

Identify which resource limit or query pattern is behind an Azure SQL Database incident and report the most likely cause with evidence. This skill only reads state; it does not scale, fail over, or kill sessions.

## Procedure

### Step 1: Database configuration

```bash
az sql db show -g <rg> -s <server> -n <db> \
  --query "{status:status, sku:currentSku.name, tier:currentSku.tier, capacity:currentSku.capacity, maxSizeGb:maxSizeBytes, zoneRedundant:zoneRedundant, pool:elasticPoolId, autoPause:autoPauseDelay}" -o table
```

If the database is in an elastic pool, the pool's limits apply and a neighbouring database may be the consumer. If it is serverless, a paused database explains a slow or failed first connection.

### Step 2: Resource metrics

```bash
az monitor metrics list --resource <db-id> \
  --metric cpu_percent physical_data_read_percent log_write_percent workers_percent sessions_percent storage_percent \
  --interval PT5M --offset 3h --aggregation Average Maximum -o table
az monitor metrics list --resource <db-id> \
  --metric connection_successful connection_failed blocked_by_firewall deadlock \
  --interval PT5M --offset 3h --aggregation Total -o table
```

For DTU tiers also read `dtu_consumption_percent`. Note which metric saturates first and when.

| Saturated metric | Meaning |
|------------------|---------|
| `cpu_percent` | Expensive or regressed queries, missing indexes, plan change |
| `physical_data_read_percent` | Scans reading from disk; missing index or memory pressure |
| `log_write_percent` | Heavy writes, large transactions, bulk loads |
| `workers_percent` or `sessions_percent` | Blocking chain or connection leak; requests queue behind a lock |
| `storage_percent` | Data file at max size; writes will fail |

### Step 3: Recent changes

```bash
az monitor activity-log list --resource-id <db-id> --offset 48h \
  --query "[].{time:eventTimestamp, op:operationName.localizedValue, status:status.value, caller:caller}" -o table
az sql db op list -g <rg> -s <server> -d <db> -o table
```

Look for tier changes, failovers, and restores. Then ask what the application deployed near the first symptom; a plan regression usually follows a schema change, statistics update, or new query shape.

### Step 4: Top queries

With diagnostic settings sending Query Store categories to Log Analytics:

```kusto
AzureDiagnostics
| where TimeGenerated > ago(3h) and Category == "QueryStoreRuntimeStatistics"
| where ResourceId =~ "<db-id>"
| summarize cpuSec = sum(cpu_time_d) / 1000000.0, executions = sum(count_executions_d), avgMs = avg(duration_d) / 1000.0
    by query_hash_s
| top 10 by cpuSec desc
```

```kusto
AzureDiagnostics
| where TimeGenerated > ago(3h) and Category == "QueryStoreWaitStatistics"
| where ResourceId =~ "<db-id>"
| summarize waitSec = sum(total_query_wait_time_ms_d) / 1000.0 by wait_category_s
| order by waitSec desc
```

`LOCK` waits dominating means blocking. `CPU` dominating with one query hash on top means a single expensive query. A new query hash that did not appear in the previous day is a strong lead.

### Step 5: Errors, blocking, and deadlocks

```kusto
AzureDiagnostics
| where TimeGenerated > ago(3h) and ResourceId =~ "<db-id>"
| where Category in ("Errors", "Timeouts", "Blocks", "Deadlocks")
| summarize count = count(), firstSeen = min(TimeGenerated) by Category, error_number_d, Message
| order by count desc
```

Common error numbers: 10928 and 10929 (resource limit reached), 40613 (database unavailable, often a reconfiguration), 40501 (service busy, throttled), 1205 (deadlock victim), 18456 (login failed), 40615 (blocked by firewall).

If Query Store categories are not exported, say so and recommend the database's Query Performance Insight blade, or ask a database owner to run the DMV query for `sys.dm_exec_requests` joined to `sys.dm_exec_sql_text`.

### Step 6: Interpret

- Saturation that tracks traffic growth is a capacity problem: recommend scaling the tier or pool.
- Saturation with flat traffic is a query problem: name the query hash and recommend an index review or forcing the previous plan.
- Workers or sessions exhausted with low CPU is blocking: name the lock wait share and the head blocker if visible.
- A short burst of 40613 errors with a failover in the activity log is a planned or unplanned reconfiguration; the app needs retry logic.

## Report format

| Field | Value |
|-------|-------|
| Database | sql-orders-prod / orders (GP_Gen5_4) |
| Symptom | Query timeouts since 10:40 UTC |
| Saturated resource | `cpu_percent` at 100% for 35 minutes |
| Likely cause | Query hash `0x8F2A...` rose from 2% to 81% of CPU after 10:38 deployment |
| Evidence | Query Store runtime stats, flat `connection_successful` rate, no tier change |
| Recommended action | Force the previous plan or roll back the deployment; scale to 8 vCores as a stopgap; needs approval |

State confidence as high, medium, or low, and list what was not checked.

## References

- Monitor Azure SQL Database: https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-sql-database-azure-monitor
- Diagnose high CPU: https://learn.microsoft.com/en-us/azure/azure-sql/database/high-cpu-diagnose-troubleshoot
- Resource limit errors: https://learn.microsoft.com/en-us/azure/azure-sql/database/troubleshoot-common-errors-issues
