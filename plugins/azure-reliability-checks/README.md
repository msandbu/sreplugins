# Azure Reliability Checks Plugin

Reliability check skills for Azure SRE Agent. They answer three recurring questions: what changed, can we recover, and what is about to expire. No external MCP server or connector required.

## Skills included

| Skill | Description |
|-------|-------------|
| `change_correlation` | Builds a timeline of deployments, configuration changes, and platform events around an incident start time |
| `backup_dr_readiness` | Backup coverage, failed backup jobs, zone and region redundancy, and replication health |
| `certificate_secret_expiry` | Expiring Key Vault certificates, secrets, and keys, App Service certificates, and app registration credentials |

## Prerequisites

- Azure SRE Agent configured on your subscription
- The identity running SRE Agent needs **Reader** role on the target subscription
- The `resource-graph` extension for the Azure CLI (used by `az graph query`)
- For backup checks: **Backup Reader** role is recommended
- For Key Vault checks: **Key Vault Reader** on the vaults; the skill reads metadata only, never secret values
- For app registration credentials: Microsoft Graph `Application.Read.All` on the agent identity

## How it works

These skills are **instruction-based**, not MCP integrations. They guide the SRE Agent to run `az` CLI commands, Azure Resource Graph queries, and Kusto queries against your Azure environment, then produce a structured report.

`backup_dr_readiness` and `certificate_secret_expiry` work well as scheduled tasks, for example weekly, in addition to on-demand use.

## Usage

Once installed, trigger skills by asking the SRE Agent:

- "What changed in rg-orders-prod in the hour before the incident?"
- "Are all production VMs and databases backed up?"
- "Could we survive losing a zone in West Europe?"
- "Which certificates and secrets expire in the next 30 days?"

## License

MIT
