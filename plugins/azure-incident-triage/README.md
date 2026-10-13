# Azure Incident Triage Plugin

Reactive troubleshooting skills for Azure SRE Agent. Each skill is a structured, read-only triage runbook that ends in a short findings report with a likely cause and recommended next action. No external MCP server or connector required.

## Skills included

| Skill | Description |
|-------|-------------|
| `aks_troubleshooting` | Cluster, node, and workload triage for AKS: failing pods, NotReady nodes, pending scheduling, failed upgrades |
| `app_service_troubleshooting` | HTTP 5xx, slow responses, restarts, and failed deployments on App Service and Function Apps |
| `azure_sql_performance_triage` | CPU/DTU saturation, blocking, deadlocks, and connection failures on Azure SQL Database |
| `network_connectivity_triage` | Reachability problems between Azure resources: NSG rules, routes, private endpoints, and DNS |

## Prerequisites

- Azure SRE Agent configured on your subscription
- The identity running SRE Agent needs **Reader** role on the target subscription
- For AKS workload inspection: **Azure Kubernetes Service Cluster User Role** plus a Kubernetes read role (for example **Azure Kubernetes Service RBAC Reader**)
- For log queries: **Log Analytics Reader** on the workspace that receives diagnostic logs
- For Network Watcher checks: **Network Contributor** on the Network Watcher resource (the diagnostic calls are POST operations)

## How it works

These skills are **instruction-based**, not MCP integrations. They guide the SRE Agent to run `az` CLI commands and Kusto queries against your Azure environment, then produce a findings report.

The skills only read state. Any remediation (restart, scale, failover, rule change) is presented as a recommendation for a human to approve.

## Usage

Once installed, trigger skills by asking the SRE Agent:

- "Pods are crash looping in the payments namespace on aks-prod"
- "Why is the web app returning 503s?"
- "The orders database is slow, what is going on?"
- "The API can't reach the storage account over the private endpoint"

## License

MIT
