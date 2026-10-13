---
name: backup_dr_readiness
description: Assess backup coverage and disaster recovery readiness for Azure workloads. Use when asked whether resources are backed up, about failed backup jobs, RPO and RTO, zone or region redundancy, geo-replication health, or whether a workload could survive a zone or region outage.
---

# Backup and DR Readiness

## Purpose

Find resources that cannot be restored or would not survive a zone or region failure, and report the gaps ranked by risk. Reports configuration and job state only; it does not prove that a restore works, so always recommend a restore test for critical workloads.

## Procedure

Agree on the scope (subscription, resource groups, or a tag such as `environment=prod`) and, if the user has them, the target RPO and RTO.

### Step 1: Backup vaults and protected items

```bash
az backup vault list --query "[].{name:name, rg:resourceGroup, location:location}" -o table
az backup vault show -g <rg> -n <vault> \
  --query "{redundancy:properties.redundancySettings.standardTierStorageRedundancy, crossRegionRestore:properties.redundancySettings.crossRegionRestore, softDelete:properties.securitySettings.softDeleteSettings.softDeleteState, immutability:properties.securitySettings.immutabilitySettings.state}" -o table
az backup item list -g <rg> --vault-name <vault> \
  --query "[].{name:properties.friendlyName, type:properties.workloadType, state:properties.protectionState, health:properties.healthStatus, lastStatus:properties.lastBackupStatus, lastRecoveryPoint:properties.lastRecoveryPoint, policy:properties.policyName}" -o table
```

Flag items where the protection state is not `Protected`, the last backup failed, or the last recovery point is older than the policy schedule allows. Flag vaults on locally redundant storage, and vaults with soft delete disabled.

For Backup vaults (disks, blobs, PostgreSQL flexible server, AKS) use `az dataprotection backup-vault list` and `az dataprotection backup-instance list -g <rg> --vault-name <vault>`.

### Step 2: Failed jobs

```bash
az backup job list -g <rg> --vault-name <vault> --status Failed \
  --start-date <dd-mm-yyyy> --end-date <dd-mm-yyyy> \
  --query "[].{item:properties.entityFriendlyName, op:properties.operation, start:properties.startTime, error:properties.errorDetails[0].errorString}" -o table
```

Use a 7 day window. Repeated failures on the same item matter more than a single miss.

### Step 3: Unprotected virtual machines

```bash
az graph query -q "
resources
| where type =~ 'microsoft.compute/virtualmachines'
| extend vmId = tolower(id)
| join kind=leftouter (
    recoveryservicesresources
    | where type =~ 'microsoft.recoveryservices/vaults/backupfabrics/protectioncontainers/protecteditems'
    | extend vmId = tolower(tostring(properties.sourceResourceId))
    | project vmId, protectionState = tostring(properties.protectionState)
  ) on vmId
| where isempty(protectionState)
| project name, resourceGroup, location, env = tostring(tags.environment)" --first 500 -o table
```

### Step 4: Database protection

```bash
az sql db list -g <rg> -s <server> \
  --query "[?name!='master'].{name:name, sku:currentSku.name, zoneRedundant:zoneRedundant, backupRedundancy:currentBackupStorageRedundancy}" -o table
az sql db str-policy show -g <rg> -s <server> -n <db> --query "{pitrDays:retentionDays, diffHours:diffBackupIntervalInHours}" -o table
az sql db ltr-policy show -g <rg> -s <server> -n <db> -o table
az sql failover-group list -g <rg> -s <server> \
  --query "[].{name:name, role:replicationRole, state:replicationState, policy:readWriteEndpoint.failoverPolicy, partner:partnerServers[0].location}" -o table
az postgres flexible-server list \
  --query "[].{name:name, ha:highAvailability.mode, haState:highAvailability.state, geoBackup:backup.geoRedundantBackup, retentionDays:backup.backupRetentionDays}" -o table
az cosmosdb list \
  --query "[].{name:name, backup:backupPolicy.type, regions:length(locations), multiWrite:enableMultipleWriteLocations, autoFailover:enableAutomaticFailover}" -o table
```

### Step 5: Storage and Key Vault

```bash
az storage account list \
  --query "[].{name:name, sku:sku.name, kind:kind, rg:resourceGroup}" -o table
az storage account blob-service-properties show -g <rg> --account-name <account> \
  --query "{blobSoftDelete:deleteRetentionPolicy.enabled, days:deleteRetentionPolicy.days, containerSoftDelete:containerDeleteRetentionPolicy.enabled, versioning:isVersioningEnabled, pitr:restorePolicy.enabled}" -o table
az keyvault list --query "[].{name:name, rg:resourceGroup}" -o table
az keyvault show -n <vault> --query "{softDelete:properties.enableSoftDelete, purgeProtection:properties.enablePurgeProtection, retentionDays:properties.softDeleteRetentionInDays}" -o table
```

Flag production storage accounts on `Standard_LRS` or `Premium_LRS`, blob data without soft delete or versioning, and key vaults without purge protection.

### Step 6: Zone and region resilience

```bash
az graph query -q "
resources
| where type in~ ('microsoft.compute/virtualmachines', 'microsoft.compute/virtualmachinescalesets', 'microsoft.network/publicipaddresses', 'microsoft.network/applicationgateways', 'microsoft.network/azurefirewalls', 'microsoft.cache/redis')
| extend zoneCount = array_length(zones)
| project name, type, resourceGroup, location, zoneCount = coalesce(zoneCount, 0)
| where zoneCount < 2
| order by type asc" --first 500 -o table
az aks list --query "[].{name:name, pools:agentPoolProfiles[].{pool:name, zones:availabilityZones}}" -o json
az appservice plan list --query "[].{name:name, sku:sku.name, workers:sku.capacity, zoneRedundant:zoneRedundant}" -o table
```

A single-instance VM pinned to one zone is zonal, not zone redundant: it does not survive losing that zone. Then check whether a second region exists at all for the workload, and whether traffic can be shifted there (Front Door or Traffic Manager profile with more than one healthy origin).

## Scoring

| Risk | Condition |
|------|-----------|
| 🔴 Critical | Production data with no backup, or backups failing for more than 3 days |
| 🔴 Critical | Purge protection or soft delete disabled on a vault holding production keys or backups |
| 🟡 Medium | Backed up, but locally redundant only, or no zone redundancy for a production tier |
| 🟡 Medium | Geo-replication configured but lagging, or failover policy manual with no runbook |
| 🟢 Low | Protected, redundant, recent recovery point, replication healthy |

## Report format

| Field | Value |
|-------|-------|
| Scope | contoso-prod-001, tag environment=prod |
| Resources assessed | 64 |
| Critical gaps | 3 |
| Medium gaps | 7 |

| Resource | Gap | Risk | Recommended action |
|----------|-----|------|--------------------|
| vm-batch-02 | No backup configured | 🔴 | Add to policy `DailyVM-30d` |
| sql-orders / orders | Backup storage is local, no failover group | 🟡 | Switch to geo-redundant backup, add a failover group |
| rsv-prod-weu | Soft delete disabled | 🔴 | Enable soft delete and immutability |
| asp-web-prod | Not zone redundant (P1v3, 2 workers) | 🟡 | Enable zone redundancy with 3 or more workers |

Close with the date of the last known restore test if the user can supply it, and recommend one if it is unknown or older than six months.

## References

- Azure Backup overview: https://learn.microsoft.com/en-us/azure/backup/backup-overview
- Reliability in Azure: https://learn.microsoft.com/en-us/azure/reliability/overview
- Azure SQL business continuity: https://learn.microsoft.com/en-us/azure/azure-sql/database/business-continuity-high-availability-disaster-recover-hadr-overview
