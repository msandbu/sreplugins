---
name: windows_server_troubleshooting
description: Triage Windows Server incidents on Azure VMs and Azure Arc-enabled servers. Use when asked about an unresponsive or unhealthy Windows server, high CPU or memory, low disk space, a stopped or crashing Windows service, IIS returning 503 or other errors, Active Directory account lockouts or replication problems, failed Windows updates, unexpected reboots, or RDP access problems.
---

# Windows Server Troubleshooting

## Purpose

Determine whether a Windows Server incident is caused by the platform, OS resource pressure, a failing service or role (IIS, AD DS), patching, or a recent change, and report the most likely cause with evidence. This skill only reads state; it does not restart services, recycle application pools, unlock accounts, install updates, or reboot.

## Procedure

Fix the inputs first: the server name, whether it is an Azure VM or an Azure Arc-enabled server, the symptom start time in UTC, and the Log Analytics workspace that receives its logs. Work from Azure and Log Analytics first; go inside the guest (Step 6) only when the logs do not answer the question.

### Step 1: Platform state

For an Azure VM:

```bash
az vm get-instance-view -g <rg> -n <vm> \
  --query "{power:instanceView.statuses[?starts_with(code,'PowerState/')].displayStatus | [0], agent:instanceView.vmAgent.statuses[0].displayStatus, os:instanceView.osName, version:instanceView.osVersion}" -o table
az graph query -q "
healthresources
| where type =~ 'microsoft.resourcehealth/availabilitystatuses' and id contains '/virtualMachines/<vm>/'
| project state = tostring(properties.availabilityState), reason = tostring(properties.reasonType), summary = tostring(properties.summary), occurred = todatetime(properties.occurredTime)" -o table
```

For an Arc-enabled server (needs the `connectedmachine` CLI extension):

```bash
az connectedmachine show -g <rg> -n <machine> \
  --query "{status:status, lastStatusChange:lastStatusChange, agent:agentVersion, os:osSku}" -o table
```

A stopped or deallocated VM, Resource Health `Unavailable` or `Degraded`, or an Arc machine in `Disconnected` explains the incident or limits what the logs can show. Record it before going further.

### Step 2: Heartbeat and reboots

```kusto
Heartbeat
| where Computer startswith "<server>" and TimeGenerated > ago(24h)
| order by TimeGenerated asc
| extend Gap = TimeGenerated - prev(TimeGenerated)
| where Gap > 5m
| project TimeGenerated, Gap
```

```kusto
Event
| where Computer startswith "<server>" and TimeGenerated > ago(7d)
| where EventLog == "System" and EventID in (41, 1074, 6005, 6006, 6008)
| project TimeGenerated, EventID, Source, RenderedDescription
| order by TimeGenerated desc
```

Event 1074 is a planned restart and names the process or user that started it. Events 41 and 6008 without a preceding 1074 mean the server went down unexpectedly. A heartbeat gap with no reboot points to a hung server, a stopped agent, or lost network connectivity.

### Step 3: Resource pressure

Platform metrics work for Azure VMs without any guest agent:

```bash
az monitor metrics list --resource <vm-id> \
  --metric "Percentage CPU" "Available Memory Bytes" "OS Disk IOPS Consumed Percentage" \
  --interval PT5M --offset 6h --aggregation Average Maximum -o table
```

With VM insights, guest metrics are in `InsightsMetrics`:

```kusto
InsightsMetrics
| where Computer startswith "<server>" and TimeGenerated > ago(6h)
| where (Namespace == "Processor" and Name == "UtilizationPercentage")
    or (Namespace == "Memory" and Name == "AvailableMB")
    or (Namespace == "LogicalDisk" and Name == "FreeSpacePercentage")
| extend Disk = tostring(todynamic(Tags)["vm.azm.ms/mountId"])
| summarize Avg = avg(Val), Max = max(Val), Min = min(Val) by Namespace, Name, Disk, bin(TimeGenerated, 15m)
| order by TimeGenerated asc
```

If the data collection rule sends performance counters to `Perf` instead, query the same counters there (`% Processor Time`, `Available MBytes`, `% Free Space`). Sustained CPU above 90 percent, available memory below 10 percent of installed memory, or a volume below 10 percent free are each enough to cause the symptom.

### Step 4: Errors in the event logs

```kusto
Event
| where Computer startswith "<server>" and TimeGenerated > ago(24h)
| where EventLevelName in ("Error", "Critical")
| summarize Count = count(), First = min(TimeGenerated), Last = max(TimeGenerated), Sample = take_any(RenderedDescription) by EventLog, Source, EventID
| order by Count desc
```

Events worth recognising:

| Source | Event ID | Meaning |
|--------|----------|---------|
| Service Control Manager | 7000, 7009 | Service failed to start, or timed out starting |
| Service Control Manager | 7031, 7034 | Service terminated unexpectedly |
| Service Control Manager | 7038 | Service could not log on with its configured account |
| Application Error, .NET Runtime | 1000, 1026 | Application or service process crash |
| NETLOGON | 5719 | No domain controller available for the secure channel |
| Microsoft-Windows-WindowsUpdateClient | 20 | Update installation failed |

Compare `First` with the symptom start time. An error that began minutes before the symptom is a lead; one that has been firing for weeks is background noise.

### Step 5: Role-specific checks

**IIS.** With IIS logs collected to `W3CIISLog`:

```kusto
W3CIISLog
| where Computer startswith "<server>" and TimeGenerated > ago(3h)
| summarize Requests = count(), Errors5xx = countif(scStatus startswith "5"), P95ms = percentile(TimeTaken, 95) by sSiteName, bin(TimeGenerated, 5m)
| order by TimeGenerated asc
```

```kusto
Event
| where Computer startswith "<server>" and TimeGenerated > ago(24h)
| where Source == "WAS" and EventID in (5002, 5009, 5010, 5011)
| project TimeGenerated, EventID, RenderedDescription
```

WAS 5002 means rapid-fail protection stopped an application pool after repeated worker process crashes, which produces 503 for every request to that pool. 5009 to 5011 are the individual crashes or unresponsive workers; match them to Application log events 1000 or 1026 to find the faulting module.

**Active Directory (domain controllers).** Account lockouts and failed logons come from the Security log. With Microsoft Sentinel's Windows Security Events connector, they are in `SecurityEvent`; without it, the Azure Monitor Agent writes them to `Event` with `EventLog == "Security"`, and the fields below have to be parsed from `EventData`.

```kusto
SecurityEvent
| where TimeGenerated > ago(24h) and EventID == 4740
| project TimeGenerated, DC = Computer, TargetAccount, CallerComputer = TargetDomainName
```

```kusto
SecurityEvent
| where TimeGenerated > ago(24h) and EventID == 4625 and TargetAccount has "<account>"
| summarize Failures = count(), Last = max(TimeGenerated) by TargetAccount, IpAddress, WorkstationName, LogonType
| order by Failures desc
```

For event 4740, the caller computer is stored in the `TargetDomainName` column. Repeated lockouts from the same caller usually mean a stale credential on a device, a mapped drive, or a service account.

For replication, check the Directory Service and DFS Replication logs if the data collection rule includes them: Directory Service events 1311, 1388, 1988, 2042, 2087, and 2088, and DFS Replication 4012 (SYSVOL has stopped replicating because the server was offline too long).

**Windows Update.** With Azure Update Manager:

```bash
az graph query -q "
patchassessmentresources
| where type in~ ('microsoft.compute/virtualmachines/patchassessmentresults', 'microsoft.hybridcompute/machines/patchassessmentresults')
| where id contains '/<server>/'
| project lastAssessed = todatetime(properties.lastModifiedDateTime), rebootPending = tostring(properties.rebootPending), critical = toint(properties.availablePatchCountByClassification.critical), security = toint(properties.availablePatchCountByClassification.security)" -o table
az graph query -q "
patchinstallationresources
| where type in~ ('microsoft.compute/virtualmachines/patchinstallationresults', 'microsoft.hybridcompute/machines/patchinstallationresults')
| where id contains '/<server>/'
| project start = todatetime(properties.startDateTime), status = tostring(properties.status), installed = toint(properties.installedPatchCount), failed = toint(properties.failedPatchCount)
| order by start desc" --first 10 -o table
```

A failed installation or a pending reboot shortly before the symptom is a strong lead, as is a 1074 restart from Step 2 inside a maintenance window.

### Step 6: In-guest checks (needs approval)

Use this only when Steps 1 to 5 leave the cause open, for example when no data collection rule covers the server. Run Command executes a script inside the guest; it is a write operation in Azure (`Microsoft.Compute/virtualMachines/runCommand/action`) and needs approval before it runs, even though the script below only reads state.

```bash
az vm run-command invoke -g <rg> -n <vm> --command-id RunPowerShellScript --scripts '
"Uptime: " + ((Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime)
"Reboot pending: " + (Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired")
Get-Service | Where-Object { $_.StartType -eq "Automatic" -and $_.Status -ne "Running" } | Select-Object Name, Status | Format-Table -AutoSize
Get-PSDrive -PSProvider FileSystem | Select-Object Name, @{N="FreeGB";E={[math]::Round($_.Free/1GB,1)}}, @{N="UsedGB";E={[math]::Round($_.Used/1GB,1)}} | Format-Table -AutoSize
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name, Id, CPU, @{N="WorkingSetMB";E={[math]::Round($_.WorkingSet64/1MB)}} | Format-Table -AutoSize
if (Get-Module -ListAvailable IISAdministration) { Get-IISAppPool | Select-Object Name, State | Format-Table -AutoSize }
'
```

On a domain controller, add `repadmin /replsummary` and `dcdiag /q`. On a domain member with authentication problems, add `Test-ComputerSecureChannel` and `w32tm /query /status`. For Arc-enabled servers, run the same script with `az connectedmachine run-command create`.

Keep in-guest scripts to `Get-`, `Test-`, and query commands. Never run `Restart-`, `Set-`, `Install-`, `Clear-`, `Unlock-`, or `Remove-` commands from this skill.

### Step 7: Interpret

| Signal | Likely cause |
|--------|--------------|
| VM stopped or Resource Health `Unavailable` | Platform or host issue, or someone stopped the VM; see `change_correlation` |
| Events 41 or 6008 without a preceding 1074 | Unexpected reboot: bugcheck, host failure, or power loss; check for a memory dump |
| 1074 restart inside a maintenance window | Planned patch reboot; check whether services came back afterwards |
| Heartbeat gap with no reboot | Hung server, stopped monitoring agent, or network loss |
| CPU pegged by one process | Runaway application, `w3wp.exe`, or a scan or backup job |
| Free space below 10 percent | Logs, temp files, or the component store filling the volume |
| Service Control Manager 7000 or 7038 | Service dependency failed, or its account password changed or expired |
| IIS 503 with WAS 5002 | Application pool stopped by rapid-fail protection after repeated crashes |
| IIS 5xx with normal CPU and memory | Slow or failing downstream dependency; see `network_connectivity_triage` |
| Repeated 4740 lockouts from one caller | Stale credential on a device, mapped drive, scheduled task, or service |
| NETLOGON 5719, secure channel test fails | Domain controller unreachable, DNS misconfiguration, or time skew |
| Update installation failed or reboot pending | Failed or incomplete patching; component store corruption is a common cause |
| RDP refused while the VM is running | NSG, Windows Firewall, or RDP disabled; see `network_connectivity_triage` |
| TLS or authentication failures with no change | Expired certificate; see `certificate_secret_expiry` |

Common fixes to recommend once the cause is confirmed, each needing approval: restart the failed service or recycle the application pool, free disk space (IIS logs, temp files, `DISM /Online /Cleanup-Image /StartComponentCleanup`), repair the update stack (`sfc /scannow`, `DISM /Online /Cleanup-Image /RestoreHealth`), update the stored credential and unlock the account, or resize the VM if the load is legitimate.

## Report format

| Field | Value |
|-------|-------|
| Server | web-prod-01 (Azure VM, Windows Server 2022, D4s_v5) |
| Symptom | All requests to the Orders site returning 503 since 14:05 UTC |
| Likely cause | Application pool `OrdersPool` stopped by rapid-fail protection after five worker crashes |
| Evidence | WAS 5002 at 14:04, five WAS 5009 events from 13:58, Application Error 1000 faulting module `orders.dll`, deployment at 13:55 |
| Recommended action | Roll back the 13:55 deployment, then start the application pool; needs approval |

State confidence as high, medium, or low, and list what was not checked, including any log tables that were missing and whether in-guest checks were run.

## References

- Run Command for Windows VMs: https://learn.microsoft.com/en-us/azure/virtual-machines/windows/run-command
- Collect Windows events with Azure Monitor Agent: https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-windows-events
- Event table reference: https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/event
- W3CIISLog table reference: https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/w3ciislog
- Azure Update Manager Resource Graph queries: https://learn.microsoft.com/en-us/azure/update-manager/query-logs
- Troubleshoot RDP connections to an Azure VM: https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/troubleshoot-rdp-connection
