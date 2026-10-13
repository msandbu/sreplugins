---
name: app_service_troubleshooting
description: Triage Azure App Service and Function App incidents. Use when asked about HTTP 5xx or 503 errors, slow responses, app restarts, failed deployments, cold starts, or an unavailable web app or function app.
---

# App Service Troubleshooting

## Purpose

Determine whether an App Service incident is caused by the app, the plan, a dependency, or a recent change, and report the most likely cause with evidence. This skill only reads state; it does not restart, scale, or swap slots.

## Procedure

### Step 1: App and plan state

```bash
az webapp show -g <rg> -n <app> \
  --query "{state:state, plan:appServicePlanId, kind:kind, https:httpsOnly, lastModified:lastModifiedTimeUtc, usage:usageState}" -o table
az appservice plan show --ids <plan-id> \
  --query "{sku:sku.name, workers:sku.capacity, sites:numberOfSites, zoneRedundant:zoneRedundant}" -o table
az webapp config show -g <rg> -n <app> \
  --query "{alwaysOn:alwaysOn, healthCheck:healthCheckPath, linux:linuxFxVersion, workerProcs:numberOfWorkers}" -o table
```

`state` other than `Running`, or `usageState` of `Exceeded`, explains the outage directly. Note whether Always On and a health check path are configured.

### Step 2: Error and latency shape

```bash
az monitor metrics list --resource <app-id> \
  --metric Requests Http5xx Http4xx HttpResponseTime \
  --interval PT5M --offset 3h --aggregation Total Average -o table
```

Establish when it started, whether it is all requests or a fraction, and whether errors rise with traffic or independently of it.

### Step 3: Plan saturation

```bash
az monitor metrics list --resource <plan-id> \
  --metric CpuPercentage MemoryPercentage HttpQueueLength \
  --interval PT5M --offset 3h --aggregation Average Maximum -o table
```

Sustained CPU or memory above 85%, or a growing HTTP queue, points at the plan. Every app on the plan shares these instances, so check whether a neighbouring app is the consumer.

### Step 4: Recent changes

```bash
az webapp log deployment list -g <rg> -n <app> -o table
az monitor activity-log list --resource-id <app-id> --offset 24h \
  --query "[].{time:eventTimestamp, op:operationName.localizedValue, status:status.value, caller:caller}" -o table
```

Look for deployments, slot swaps, app setting changes, restarts, and scale operations just before the first error. App setting changes restart the app.

### Step 5: Logs

With diagnostic settings sending to Log Analytics:

```kusto
AppServiceHTTPLogs
| where TimeGenerated > ago(3h) and _ResourceId =~ "<app-id>"
| summarize requests = count(), errors = countif(ScStatus >= 500), p95ms = percentile(TimeTaken, 95)
    by bin(TimeGenerated, 5m), ScStatus, ScSubStatus
| where errors > 0
| order by TimeGenerated asc
```

```kusto
AppServiceConsoleLogs
| where TimeGenerated > ago(3h) and _ResourceId =~ "<app-id>"
| where ResultDescription has_any ("Exception", "Error", "Unhandled", "OutOfMemory", "timeout")
| project TimeGenerated, Host, ResultDescription
| order by TimeGenerated desc
| take 50
```

```kusto
AppServicePlatformLogs
| where TimeGenerated > ago(3h) and _ResourceId =~ "<app-id>"
| project TimeGenerated, Level, Message
| order by TimeGenerated desc
| take 50
```

With Application Insights connected, find the failing dependency:

```kusto
AppDependencies
| where TimeGenerated > ago(3h) and Success == false
| summarize failures = count(), p95ms = percentile(DurationMs, 95) by Target, Type, ResultCode
| order by failures desc
```

### Step 6: Interpret

| Signal | Likely cause |
|--------|--------------|
| 503 with plan CPU or memory pegged | Plan saturation; scale out or up |
| 503 right after a deployment, container start errors in platform logs | Bad build, wrong startup command, or failed health check |
| 502 or 504 with normal plan metrics | Slow or failing downstream dependency, or request over the 230 second limit |
| 500 with exceptions in console logs | Application defect or bad configuration |
| Errors on one instance only | Unhealthy instance; health check should be replacing it |
| Intermittent outbound connection failures under load | SNAT port exhaustion; use connection pooling, VNet integration with NAT Gateway |
| 403 or timeouts to Key Vault, Storage, SQL after a network change | Access restrictions, private endpoint, or DNS; use `network_connectivity_triage` |
| Slow first request after idle | Always On disabled, or a Consumption plan cold start |

## Report format

| Field | Value |
|-------|-------|
| App | app-orders-prod (P1v3, 3 instances) |
| Symptom | 18% of requests returning 503 since 14:05 UTC |
| Likely cause | Deployment at 14:02 fails health check on `/healthz`; instances cycling |
| Evidence | Deployment log entry 14:02, platform logs show container exit code 1, plan CPU 22% |
| Recommended action | Swap back to the previous slot; needs approval |

State confidence as high, medium, or low, and list what was not checked, including any log tables that were missing.

## References

- Troubleshoot HTTP 502 and 503: https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-http-502-http-503
- Health check: https://learn.microsoft.com/en-us/azure/app-service/monitor-instances-health-check
- App Service log tables: https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs
