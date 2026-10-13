---
name: change_correlation
description: Correlate an incident with recent changes in Azure. Use when asked what changed, whether a deployment caused an incident, to build a change timeline for a resource group or subscription, or to check for Azure platform events and service health issues around an incident.
---

# Change Correlation

## Purpose

Build a timeline of deployments, configuration changes, and platform events around an incident and rank the changes most likely to have caused it. Most incidents follow a change, so this is worth running early in any investigation.

## Procedure

Fix the inputs first: the incident start time in UTC, the affected resources or resource group, and a lookback window. Default to 24 hours before the start time, and widen to 72 hours if nothing turns up.

### Step 1: Control plane operations

```bash
az monitor activity-log list -g <rg> --start-time <start-minus-24h> --end-time <incident-start-plus-1h> \
  --query "[?category.value=='Administrative' && status.value!='Started'].{time:eventTimestamp, op:operationName.localizedValue, status:status.value, resource:resourceId, caller:caller}" -o table
```

Ignore read and list operations. Pay attention to writes, deletes, restarts, scale operations, role assignments, and policy assignments. Record the caller: a pipeline service principal means a deployment, a user means a manual change.

### Step 2: Property-level changes

The activity log says an operation ran; Resource Graph says what it changed.

```bash
az graph query -q "
resourcechanges
| extend changeTime = todatetime(properties.changeAttributes.timestamp), targetId = tostring(properties.targetResourceId), changeType = tostring(properties.changeType), changedBy = tostring(properties.changeAttributes.changedBy), clientType = tostring(properties.changeAttributes.clientType)
| where changeTime > ago(24h) and targetId contains '/resourceGroups/<rg>/'
| project changeTime, changeType, targetId, changedBy, clientType, changes = properties.changes
| order by changeTime desc" --first 200 -o json
```

The `changes` object lists each property with its previous and new value. Changes to SKUs, instance counts, app settings, network rules, TLS settings, and image tags matter most.

### Step 3: Deployments

```bash
az deployment group list -g <rg> \
  --query "sort_by([?properties.timestamp>='<start-minus-24h>'], &properties.timestamp)[].{name:name, time:properties.timestamp, state:properties.provisioningState, duration:properties.duration}" -o table
az deployment operation group list -g <rg> -n <deployment> \
  --query "[?properties.provisioningState=='Failed'].{resource:properties.targetResource.id, error:properties.statusMessage.error.message}" -o table
```

A failed or partially applied deployment can leave resources in a mixed state, which is a common cause in its own right.

For application code, check the deployment source for the affected service: `az webapp log deployment list`, `az containerapp revision list`, `kubectl rollout history`, or the pipeline run history in the connected source control system.

### Step 4: Platform events

```bash
az monitor activity-log list --start-time <start-minus-24h> \
  --query "[?category.value=='ServiceHealth' || category.value=='ResourceHealth'].{time:eventTimestamp, category:category.value, title:properties.title, status:properties.currentHealthStatus, resource:resourceId}" -o table
az graph query -q "
servicehealthresources
| where type =~ 'microsoft.resourcehealth/events'
| extend eventType = tostring(properties.EventType), status = tostring(properties.Status), title = tostring(properties.Title), start = todatetime(properties.ImpactStartTime)
| where start > ago(3d)
| project start, eventType, status, title" -o table
```

Planned maintenance, a service issue in the region, or a resource health transition to `Unavailable` or `Degraded` can explain an incident with no customer change at all.

### Step 5: Rank the candidates

Score each change on three factors:

| Factor | Stronger | Weaker |
|--------|----------|--------|
| Timing | Minutes before the first symptom | Many hours before, or after |
| Scope | Same resource or a direct dependency | Unrelated resource in the same group |
| Kind | Code, config, network, identity, or SKU change | Tag update, diagnostic setting, lock |

Do not stop at the first match. A change close in time but on an unrelated resource is a coincidence until a dependency path is shown. If nothing changed in the customer's environment, say so plainly and point to dependency failure, load, expiry (see `certificate_secret_expiry`), or a platform event.

## Report format

Incident start: 2026-03-04 14:05 UTC. Window: 24 hours. Scope: rg-orders-prod.

| Time (UTC) | Change | Resource | By | Likelihood |
|------------|--------|----------|----|------------|
| 14:02 | App setting `DB_POOL_MAX` 100 to 10 | app-orders-prod | sp-ado-release | High |
| 13:40 | NSG rule added, priority 200 deny outbound 1433 | nsg-data | jane@contoso.com | Medium |
| 09:15 | Tag update | sql-orders-prod | Azure Policy | Low |

Follow the table with one or two sentences on the leading candidate, how to confirm it, and how to revert it. Reverting is a recommendation that needs approval.

## References

- Change Analysis with Resource Graph: https://learn.microsoft.com/en-us/azure/governance/resource-graph/changes/resource-graph-changes
- Activity log schema: https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log-schema
- Service Health in Resource Graph: https://learn.microsoft.com/en-us/azure/service-health/resource-graph-samples
