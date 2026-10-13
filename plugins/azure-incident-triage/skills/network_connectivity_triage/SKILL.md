---
name: network_connectivity_triage
description: Triage connectivity failures between Azure resources. Use when asked why one resource cannot reach another, about connection timeouts or refused connections, NSG or firewall blocks, routing through a firewall or NVA, private endpoint access, or private DNS resolution problems.
---

# Network Connectivity Triage

## Purpose

Find where a connection between a source and a destination is being dropped (DNS, NSG, route, firewall, or the destination's own access rules) and report the blocking hop with evidence. This skill does not change rules or routes.

## Procedure

Start by pinning down the flow: source resource and its IP, destination FQDN and IP, port, protocol, and the exact error. A timeout suggests a silent drop (NSG, route, firewall). A refusal or a 403 means the packet arrived and the destination rejected it.

### Step 1: Name resolution

Most private endpoint incidents are DNS incidents.

```bash
az network private-endpoint show -g <rg> -n <pe> \
  --query "{state:privateLinkServiceConnections[0].privateLinkServiceConnectionState.status, ips:customDnsConfigs[].ipAddresses, fqdns:customDnsConfigs[].fqdn}" -o json
az network private-dns zone list --query "[].{zone:name, rg:resourceGroup, records:numberOfRecordSets}" -o table
az network private-dns link vnet list -g <dns-rg> -z <zone> \
  --query "[].{link:name, vnet:virtualNetwork.id, state:virtualNetworkLinkState}" -o table
az network private-dns record-set a list -g <dns-rg> -z <zone> -o table
az network vnet show -g <rg> -n <source-vnet> --query "dhcpOptions.dnsServers" -o tsv
```

Check that the connection state is `Approved`, the `privatelink` zone has an A record for the resource, and the zone is linked to the VNet that actually performs resolution. With custom DNS servers, that is the DNS server's VNet, and the servers need a conditional forwarder to 168.63.129.16.

### Step 2: NSG evaluation

For a VM or VMSS source:

```bash
az network nic list-effective-nsg -g <rg> -n <nic> -o json
az network watcher test-ip-flow -g <rg> --vm <vm> --direction Outbound --protocol TCP \
  --local <source-ip>:* --remote <dest-ip>:<port>
```

Run `test-ip-flow` again with `--direction Inbound` on the destination if it is also a VM. The output names the rule that allowed or denied the flow. Remember that both the subnet NSG and the NIC NSG must allow the traffic.

For sources without a NIC you can query (App Service VNet integration, AKS pods, Container Apps), read the NSG on the integration or node subnet directly:

```bash
az network vnet subnet show -g <rg> --vnet-name <vnet> -n <subnet> \
  --query "{nsg:networkSecurityGroup.id, routeTable:routeTable.id, natGateway:natGateway.id, delegations:delegations[].serviceName, peNetworkPolicies:privateEndpointNetworkPolicies}" -o json
az network nsg rule list -g <rg> --nsg-name <nsg> --include-default \
  --query "sort_by([], &priority)[].{pri:priority, name:name, dir:direction, access:access, src:sourceAddressPrefix, dst:destinationAddressPrefix, port:destinationPortRange}" -o table
```

### Step 3: Routing

```bash
az network nic show-effective-route-table -g <rg> -n <nic> -o table
az network watcher show-next-hop -g <rg> --vm <vm> --source-ip <source-ip> --dest-ip <dest-ip>
az network vnet peering list -g <rg> --vnet-name <vnet> \
  --query "[].{name:name, state:peeringState, sync:peeringSyncLevel, forwarded:allowForwardedTraffic, gwTransit:allowGatewayTransit, useRemoteGw:useRemoteGateways}" -o table
```

Watch for a `0.0.0.0/0` user-defined route to a firewall or NVA, a next hop of `None` (black hole), peering not in `Connected` state, and asymmetric paths where the return traffic skips the firewall. Private endpoint traffic follows a /32 system route unless private endpoint network policies are enabled on the subnet.

### Step 4: End-to-end test

```bash
az network watcher test-connectivity -g <rg> --source-resource <vm-id> \
  --dest-address <fqdn-or-ip> --dest-port <port> --protocol Tcp
```

The result lists each hop and the issue type at the failing hop (`NetworkSecurityRule`, `UserDefinedRoute`, `DNSResolution`, `Platform`, and so on). This requires the Network Watcher agent extension on the source VM.

### Step 5: Firewall in the path

If the next hop is Azure Firewall and its logs go to Log Analytics:

```kusto
union AZFWNetworkRule, AZFWApplicationRule
| where TimeGenerated > ago(1h)
| where SourceIp == "<source-ip>"
| where DestinationIp == "<dest-ip>" or Fqdn has "<dest-host>"
| project TimeGenerated, Type, SourceIp, DestinationIp, DestinationPort, Fqdn, Action, Rule, RuleCollection
| order by TimeGenerated desc
```

A `Deny` with an empty rule name is the default deny: no rule matches the flow.

### Step 6: Destination access rules

When the packet arrives but is rejected, check the destination service's own firewall:

```bash
az storage account show -g <rg> -n <account> \
  --query "{publicAccess:publicNetworkAccess, defaultAction:networkRuleSet.defaultAction, bypass:networkRuleSet.bypass, vnetRules:networkRuleSet.virtualNetworkRules[].virtualNetworkResourceId}" -o json
az keyvault show -n <vault> \
  --query "{publicAccess:properties.publicNetworkAccess, defaultAction:properties.networkAcls.defaultAction, bypass:properties.networkAcls.bypass}" -o json
az sql server show -g <rg> -n <server> --query "publicNetworkAccess" -o tsv
az webapp config access-restriction show -g <rg> -n <app> -o json
```

If public access is disabled and the client resolves the public IP, the fault is back in Step 1.

## Interpretation

| Finding | Cause |
|---------|-------|
| FQDN resolves to a public IP from inside the VNet | Private DNS zone missing, not linked, or custom DNS not forwarding |
| `test-ip-flow` returns Deny with a rule name | That NSG rule; report its priority and NSG |
| Next hop `None` | Black hole route or disconnected peering |
| Next hop `VirtualAppliance`, firewall log shows Deny | Missing firewall rule |
| Next hop `VirtualAppliance`, no firewall log entry at all | Traffic not reaching the firewall, or asymmetric routing |
| TCP connects, service returns 403 | Destination firewall or access restriction, or an identity problem rather than a network one |
| Intermittent outbound failures under load | SNAT port exhaustion; check NAT Gateway or load balancer outbound rules |

## Report format

| Field | Value |
|-------|-------|
| Flow | app-api-prod (10.20.4.0/24) to stcontosodata.blob.core.windows.net:443 |
| Symptom | Timeouts since 08:15 UTC |
| Blocking hop | DNS resolution |
| Likely cause | `privatelink.blob.core.windows.net` is not linked to the hub VNet that hosts the DNS resolvers |
| Evidence | Zone has the A record 10.20.8.5, VNet link list has only the spoke, VNet uses custom DNS 10.0.0.4 |
| Recommended action | Link the zone to the hub VNet; needs approval |

State confidence as high, medium, or low, and list the hops that could not be verified.

## References

- Network Watcher connection troubleshoot: https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview
- Private endpoint DNS configuration: https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns
- Diagnose a VM routing problem: https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-routing-problem
