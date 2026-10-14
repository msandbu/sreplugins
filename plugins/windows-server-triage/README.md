# Windows Server Triage Plugin

Windows Server troubleshooting skills for Azure SRE Agent. The skill is a structured, read-only triage runbook for Windows Server on Azure VMs and Azure Arc-enabled servers that ends in a short findings report with a likely cause and recommended next action. No external MCP server or connector required.

## Skills included

| Skill | Description |
|-------|-------------|
| `windows_server_troubleshooting` | Unexpected reboots, heartbeat gaps, CPU, memory, and disk pressure, failing services, IIS 503s and application pool crashes, AD lockouts and replication, and failed Windows updates |

## Prerequisites

- Azure SRE Agent configured on your subscription
- The identity running SRE Agent needs **Reader** role on the target subscription
- For log queries: **Log Analytics Reader** on the workspace, and an Azure Monitor Agent data collection rule that sends the System and Application event logs to it. For full coverage, also collect:
  - Performance counters, or VM insights (`InsightsMetrics`)
  - IIS logs (`W3CIISLog`) on web servers
  - The Security, Directory Service, and DFS Replication logs on domain controllers
- The `resource-graph` extension for the Azure CLI (used by `az graph query`)
- For Arc-enabled servers: the `connectedmachine` extension for the Azure CLI
- For Windows Update checks: machines assessed by Azure Update Manager
- Optional, for in-guest checks only: **Virtual Machine Contributor**, or a custom role with `Microsoft.Compute/virtualMachines/runCommand/action` (or `Microsoft.HybridCompute/machines/runCommands/write` for Arc)

## How it works

This skill is **instruction-based**, not an MCP integration. It guides the SRE Agent to run `az` CLI commands, Azure Resource Graph queries, and Kusto queries against your Azure environment, then produce a findings report.

The skill reads state from Azure and Log Analytics first. In-guest checks through Run Command are a last resort: the scripts only read state, but Run Command is a write operation in Azure, so the skill asks for approval before using it. Any remediation (service restart, app pool recycle, account unlock, update repair, reboot) is presented as a recommendation for a human to approve.

## Usage

Once installed, trigger the skill by asking the SRE Agent:

- "web-prod-01 rebooted overnight, why?"
- "IIS on web-prod-01 is returning 503 for the Orders site"
- "app-srv-03 is out of disk space"
- "Who keeps locking out the svc-backup account?"
- "Did last night's patching fail on the file servers?"

## License

MIT
