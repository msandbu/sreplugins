---
name: certificate_secret_expiry
description: Find certificates, secrets, and keys that have expired or will expire soon across Azure. Use when asked about expiring certificates or secrets, TLS certificate errors, a sudden authentication failure with no deployment, app registration client secret expiry, or a credential rotation audit.
---

# Certificate and Secret Expiry

## Purpose

List credentials that have expired or will expire within a lookahead window so they can be rotated before they cause an outage. Also use this during an incident: a sudden authentication or TLS failure with no recent change is very often an expiry.

This skill reads metadata only (names, expiry dates, thumbprints). Never read, print, or log secret values.

## Procedure

Default lookahead is 30 days. Use 60 or 90 if the user asks for a rotation plan. Compute the cutoff date once and reuse it in each query.

### Step 1: Key Vault certificates, secrets, and keys

```bash
az keyvault list --query "[].name" -o tsv
az keyvault certificate list --vault-name <vault> \
  --query "[?attributes.enabled].{name:name, expires:attributes.expires}" -o table
az keyvault secret list --vault-name <vault> \
  --query "[?attributes.enabled].{name:name, expires:attributes.expires, managed:managed, contentType:contentType}" -o table
az keyvault key list --vault-name <vault> \
  --query "[?attributes.enabled].{name:name, expires:attributes.expires, managed:managed}" -o table
```

Run these for each vault in scope and filter to items expiring before the cutoff. Secrets with `managed: true` back a certificate and renew with it, so report the certificate and skip the duplicate. Report secrets with no expiry date separately as a hygiene finding, not as an expiry.

For each expiring certificate, check whether it will renew by itself:

```bash
az keyvault certificate show --vault-name <vault> -n <cert> \
  --query "{issuer:policy.issuerParameters.name, autoRenew:policy.lifetimeActions[0].action.actionType, trigger:policy.lifetimeActions[0].trigger, subject:policy.x509CertificateProperties.subject}" -o json
```

An issuer of `Self` or `Unknown`, or an action of `EmailContacts`, means someone must renew it manually.

A vault that returns `Forbidden` is a coverage gap. List it in the report; do not skip it silently.

### Step 2: App Service certificates and bindings

```bash
az graph query -q "
resources
| where type =~ 'microsoft.web/certificates'
| extend expires = todatetime(properties.expirationDate), subject = tostring(properties.subjectName), thumbprint = tostring(properties.thumbprint), kvSecret = tostring(properties.keyVaultSecretName)
| where expires < now() + 30d
| project name, resourceGroup, subject, expires, thumbprint, kvSecret
| order by expires asc" -o table
az webapp config ssl list -g <rg> --query "[].{name:name, subject:subjectName, expires:expirationDate, thumbprint:thumbprint}" -o table
```

App Service managed certificates renew automatically as long as the custom domain still validates. Imported and uploaded certificates do not.

### Step 3: Gateways and front ends

```bash
az network application-gateway ssl-cert list -g <rg> --gateway-name <appgw> \
  --query "[].{name:name, keyVaultSecretId:keyVaultSecretId}" -o table
az afd secret list -g <rg> --profile-name <profile> \
  --query "[].{name:name, type:parameters.type, subject:parameters.subject, expires:parameters.expirationDate, useLatest:parameters.useLatestVersion}" -o table
az apim list --query "[].{name:name, hostnames:hostnameConfigurations[].{host:hostName, expires:certificate.expiry, source:certificateSource}}" -o json
```

Application Gateway certificates that reference a versionless Key Vault secret ID pick up renewals automatically; a pinned version or an uploaded PFX does not. The same applies to Front Door when `useLatestVersion` is false.

### Step 4: App registration and service principal credentials

```bash
az ad app list --all \
  --query "[].{app:displayName, appId:appId, secrets:passwordCredentials[].{hint:hint, name:displayName, expires:endDateTime}, certs:keyCredentials[].{name:displayName, expires:endDateTime}}" -o json
```

Filter to credentials ending before the cutoff. Requires Microsoft Graph `Application.Read.All`; if the call is denied, report it as a coverage gap. Where the user can name the owning team or the apps that matter, narrow with `--display-name` or `--filter`.

Expired client secrets are the most common silent failure here: the workload's sign-in logs show error `AADSTS7000222`.

### Step 5: Other credentials worth a look

- AKS cluster certificates: `az aks show -g <rg> -n <cluster> --query "{autoUpgrade:autoUpgradeProfile.upgradeChannel, version:kubernetesVersion}"`. Clusters not upgraded or rotated for long periods may need `az aks rotate-certs`.
- Storage SAS tokens and stored access policies: these cannot be enumerated from the control plane. Ask the user whether any integrations depend on long-lived SAS tokens.
- VPN Gateway and ExpressRoute certificates, and third-party API keys held as Key Vault secrets with an expiry date set (covered by Step 1).

### Step 6: During an incident

If this skill was triggered by a failure, compare each expiry time to the incident start. An expiry within minutes of the first error on a credential the failing service uses is the cause with high confidence. Confirm with the service's logs: TLS handshake failures, `401` with `invalid_client`, or `AADSTS7000222`.

## Scoring

| Risk | Condition |
|------|-----------|
| 🔴 Critical | Already expired, or expires within 7 days with manual renewal |
| 🟡 Medium | Expires within 30 days with manual renewal |
| 🟢 Low | Expires within 30 days with automatic renewal configured and a healthy issuer |

## Report format

Lookahead: 30 days from 2026-03-04. Scope: contoso-prod-001. Vaults read: 6 of 7 (kv-legacy returned Forbidden).

| Credential | Type | Location | Expires | Renewal | Risk |
|------------|------|----------|---------|---------|------|
| api-contoso-com | Certificate | kv-prod-weu | 2026-03-08 | Manual (issuer Unknown) | 🔴 |
| sp-orders-api secret `ci` | Client secret | Entra ID app | 2026-03-21 | Manual | 🟡 |
| wildcard-contoso | Certificate | kv-shared | 2026-03-29 | Auto (DigiCert) | 🟢 |

Follow the table with the consumers of each critical item if known (which gateway, app, or pipeline uses it), and note that rotation is a recommendation that needs an owner and approval.

## References

- Key Vault certificate renewal: https://learn.microsoft.com/en-us/azure/key-vault/certificates/overview-renew-certificate
- Application Gateway Key Vault certificates: https://learn.microsoft.com/en-us/azure/application-gateway/key-vault-certs
- App registration credentials: https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials
