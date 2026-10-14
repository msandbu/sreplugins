# sreplugins

A plugin marketplace for [Azure SRE Agent](https://learn.microsoft.com/en-us/azure/sre-agent/plugin-marketplace). All plugins here are instruction-based skills that use the agent's built-in Azure tools, so no MCP connector is needed.

## Plugins

| Plugin | Skills |
|--------|--------|
| [azure-incident-triage](plugins/azure-incident-triage) | `aks_troubleshooting`, `app_service_troubleshooting`, `azure_sql_performance_triage`, `network_connectivity_triage` |
| [azure-reliability-checks](plugins/azure-reliability-checks) | `change_correlation`, `backup_dr_readiness`, `certificate_secret_expiry` |
| [windows-server-triage](plugins/windows-server-triage) | `windows_server_troubleshooting` |

## Add this marketplace to an agent

1. In the SRE Agent portal, go to **Builder > Plugins > Add marketplace**.
2. Enter `https://github.com/msandbu/sreplugins`.
3. This repository is private, so choose an authentication method (OAuth, PAT, or GitHub App) with read access to it.
4. When the clone finishes, browse the plugins and import the skills you want.

Each install is pinned to the commit that was current at install time. Later changes here reach an agent only when you update the plugin there.

## Repository layout

```
.github/plugin/marketplace.json     Marketplace manifest listing every plugin
plugins/<plugin-name>/
  plugin.json                       Plugin manifest
  README.md
  skills/<skill_name>/SKILL.md      One folder per skill
```

## Add a skill

1. Create `plugins/<plugin-name>/skills/<skill_name>/SKILL.md` with `name` and `description` frontmatter. The `name` must match the folder name, and the `description` should say when the agent should use the skill.
2. Add the skill to the plugin's `README.md`.
3. For a new plugin, also add a `plugin.json` and an entry in `.github/plugin/marketplace.json`.

Keep skills read-only by default and present remediation as a recommendation. Never commit secrets; `.mcp.json` files may only contain placeholder references such as `${API_KEY}`.

## License

MIT
