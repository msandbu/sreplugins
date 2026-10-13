---
name: aks_troubleshooting
description: Triage Azure Kubernetes Service incidents across cluster, node, and workload layers. Use when asked about crash looping or pending pods, NotReady nodes, failed AKS upgrades, image pull errors, OOM kills, or an unhealthy AKS cluster.
---

# AKS Troubleshooting

## Purpose

Find the failing layer of an AKS incident (control plane, node pool, or workload) and report the most likely cause with evidence. This skill only reads state; it does not restart, scale, or delete anything.

## Procedure

Work top down. Stop descending once a layer explains the symptom.

### Step 1: Cluster state

```bash
az aks show -g <rg> -n <cluster> \
  --query "{state:provisioningState, power:powerState.code, k8s:kubernetesVersion, sku:sku.tier, network:networkProfile.networkPlugin}" -o table
az aks nodepool list -g <rg> --cluster-name <cluster> \
  --query "[].{name:name, state:provisioningState, power:powerState.code, count:count, min:minCount, max:maxCount, vmSize:vmSize, version:orchestratorVersion, mode:mode}" -o table
```

A `Failed` provisioning state usually means an upgrade or scale operation did not complete. Check the activity log for the failed operation and its error message:

```bash
az monitor activity-log list -g <rg> --offset 24h --status Failed \
  --query "[?contains(resourceId, '<cluster>')].{time:eventTimestamp, op:operationName.localizedValue, msg:properties.statusMessage}" -o table
```

### Step 2: Nodes

```bash
kubectl get nodes -o wide
kubectl describe node <node>          # Conditions, Allocatable, taints, recent events
kubectl top nodes
```

If the API server is private and not reachable, run the same commands through `az aks command invoke -g <rg> -n <cluster> --command "<kubectl command>"`.

Look for `NotReady`, `MemoryPressure`, `DiskPressure`, `PIDPressure`, and nodes at the node pool `maxCount` while pods are pending.

### Step 3: Workloads

```bash
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
kubectl get events -A --sort-by=.lastTimestamp | tail -50
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous --tail=100
```

Map the pod status to a cause:

| Status | Usual cause | What to check |
|--------|-------------|---------------|
| `CrashLoopBackOff` | App exits on start, failing liveness probe | `--previous` logs, exit code, probe config |
| `OOMKilled` (exit 137) | Memory limit too low or leak | Limits vs `kubectl top pod` |
| `ImagePullBackOff` | Wrong tag, ACR not attached, registry firewall | `az aks check-acr -g <rg> -n <cluster> --acr <acr>` |
| `Pending` | No capacity, taints, unbound PVC, zone affinity | `describe pod` events, autoscaler at max |
| `CreateContainerConfigError` | Missing ConfigMap or Secret, CSI secret mount failure | `describe pod` events |
| `Evicted` | Node pressure | Node conditions in Step 2 |

### Step 4: Networking and ingress

Only when pods are healthy but traffic fails.

```bash
kubectl get svc,ingress,endpointslices -n <ns>
kubectl get pods -n kube-system -o wide | grep -E "coredns|konnectivity|azure-cns|cilium"
```

A Service with no endpoints means the selector does not match ready pods. A `LoadBalancer` Service stuck in `<pending>` usually points to subnet exhaustion or a missing role assignment on the VNet for the cluster identity. For subnet exhaustion with Azure CNI, compare free IPs in the node subnet against node count times max pods.

### Step 5: Logs in Container Insights

If the cluster sends logs to Log Analytics, confirm the timeline:

```kusto
KubePodInventory
| where TimeGenerated > ago(2h) and ClusterName == "<cluster>"
| where ContainerStatusReason in ("CrashLoopBackOff", "OOMKilled", "ImagePullBackOff", "Error")
| summarize restarts = max(ContainerRestartCount), firstSeen = min(TimeGenerated) by Namespace, Name, ContainerStatusReason
| order by firstSeen asc
```

```kusto
KubeEvents
| where TimeGenerated > ago(2h) and ClusterName == "<cluster>" and KubeEventType == "Warning"
| summarize count = count(), firstSeen = min(TimeGenerated) by Reason, ObjectKind, Namespace
| order by count desc
```

### Step 6: What changed

Compare the first failure time to recent deployments (`kubectl rollout history deployment/<name> -n <ns>`), node image or Kubernetes upgrades, and autoscaler activity. A failure that starts within minutes of a rollout is that rollout until proven otherwise.

## Report format

| Field | Value |
|-------|-------|
| Cluster | aks-prod-weu (1.31.2, Standard tier) |
| Failing layer | Workload |
| Scope | 3 of 12 pods in `payments` |
| First seen | 2026-03-04 09:12 UTC |
| Likely cause | `OOMKilled` after rollout revision 41 lowered the memory limit to 256Mi |
| Evidence | Exit code 137, `kubectl top` shows 250Mi steady state, rollout at 09:10 |
| Recommended action | Roll back to revision 40 or raise the memory limit; needs approval |

State confidence as high, medium, or low, and list what was not checked.

## References

- AKS troubleshooting: https://learn.microsoft.com/en-us/troubleshoot/azure/azure-kubernetes/welcome-azure-kubernetes
- az aks command invoke: https://learn.microsoft.com/en-us/azure/aks/access-private-cluster
- Container Insights log queries: https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-log-query
