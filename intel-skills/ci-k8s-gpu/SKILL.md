---
name: ci-k8s-gpu
description: Use for Intel CI Kubernetes GPU allocation, Pending pods, NotReady workers, Buildkite agent termination, DiskPressure and ephemeral-storage eviction on vllm-ci-121 or vllm-ci-122, and single-XPU fencing from ai007.
---

# Intel CI: inspect K8s GPU allocation and isolate a faulty card

## 1. Access and setup on ai007 (fill in locally)

<!-- Add your ai007 login and K8s setup instructions here. Keep credentials,
tokens and kubeconfig contents out of this shared file. -->

```bash
# TODO: access ai007 and configure the vllm-ci context.
export KUBECONFIG=""      # Local kubeconfig path
FENCE_SCRIPT=""           # Absolute path to the approved fence-gpu.sh
```

Use Bash on ai007 with `kubectl` and `jq`. Get the script from the cluster
maintainer or [vllm-ci-fluxCD](https://github.com/sharvil10/vllm-ci-fluxCD).
Run each section separately. Start read-only; never apply a change just
because a dry run passed.

## 2. Confirm the cluster and device (ai007)

```bash
set -o pipefail
kubectl config current-context
kubectl get nodes
```

Stop unless the context is `vllm-ci`. Replace the example node and PCI
address with the confirmed incident details. Keep the same shell on ai007.

```bash
NODE=vllm-ci-122
GPU=0000:9e:00.0
kubectl get node "$NODE"
kubectl get devicetaintrules
bash "$FENCE_SCRIPT" list
bash "$FENCE_SCRIPT" gpus "$NODE"
```

Match the full PCI address to the device on **this node**. For example,
`0000:9e:00.0` maps to `0000-9e-00-0-0xe223` on the example host.
Do not infer it from a card index. Check both device taints and rules:

```bash
kubectl get resourceslices -o json | jq -r --arg node "$NODE" '
  .items[] | select(.spec.driver == "gpu.intel.com" and .spec.nodeName == $node)
  | .spec.devices[] | [.name, (.taints // [] | tostring)] | @tsv'
```

On the **affected worker**, not ai007, compare hardware discovery with
Kubernetes registration. Use the same PCI address as above.

```bash
hostname
xpu-smi discovery
lspci -s 0000:9e:00.0
systemctl is-active kubelet
```

Registration does not prove health. A fenced card can still appear in
`xpu-smi`. If the node is `NotReady`, inspect `kubectl describe node "$NODE"`
on ai007 and `sudo journalctl -u kubelet -n 80 --no-pager` on the worker.
Fencing one GPU does not repair an unhealthy node.

### Buildkite agent stopped or exit -1: check 121 and 122 first

On **ai007**, compare both workers even if they are `Ready`. This check
does not change `$NODE`. Match the failed attempt's job UUID to its pod
and `k8s:node` metadata before selecting a worker for maintenance.

```bash
kubectl get nodes vllm-ci-121 vllm-ci-122 -o json | jq -r '
  .items[] | .metadata.name as $node | .status.conditions[]
  | select(.type == "Ready" or .type == "DiskPressure")
  | [$node, .type, .status, .lastTransitionTime, .reason] | @tsv'
for worker in vllm-ci-121 vllm-ci-122; do
  kubectl get events -A --field-selector "involvedObject.kind=Node,involvedObject.name=$worker" \
    --sort-by=.metadata.creationTimestamp
done
```

Check pod events as in section 4. Pressure may have cleared by the time
you look. On **each affected worker**, replace the example UTC window
and job UUID with the failed attempt's values:

```bash
hostname
JOB=01a29ce6-7e58-427f-bfb3-0ef6b28fc63d
sudo journalctl -u kubelet --utc --no-pager \
  --since '2026-12-22 08:40:00 UTC' --until '2026-12-22 08:50:00 UTC' |
  grep -Ei "ephemeral-storage|DiskPressure|eviction manager|$JOB"
```

In [Intel build 21998](https://buildkite.com/vllm/intel-ci/builds/21998),
121 reported `NodeHasDiskPressure` at 08:45:05 UTC. After evicting another
pod, kubelet still needed `ephemeral-storage`, killed the matching test
and agent containers at 08:45:24 and confirmed eviction at 08:45:25.
The later ResourceClaim lookup errors did not trigger the eviction.
Neither exit -1 nor a GPU address proves a card fault. Do not fence a
GPU for disk pressure or assume 122 had the same incident.

Check free bytes and inodes on the worker before cleanup. Compare mount
points: model and asset caches may be on a separate filesystem.

```bash
df -hT / /var/lib/containerd /var/lib/kubelet /var/log /data
df -i / /var/lib/containerd /var/lib/kubelet /var/log /data
sudo crictl imagefsinfo
sudo grep -A10 -E 'evictionHard|evictionSoft|imageGC' /var/lib/kubelet/config.yaml
```

If pressure persists, follow section 3 to cordon only the confirmed
worker. Keep kubelet running for garbage collection. When I/O permits,
inspect the affected filesystem, for example:

```bash
sudo du -xhd1 /var/lib /var/log /data | sort -hr | head -30
```

Do not delete containerd or kubelet files manually. Confirm free space
and inodes have recovered before resuming CI.

## 3. Take a worker offline for maintenance and bring it back

For a single faulty GPU, use section 5 instead. To pause new scheduling
without stopping kubelet, only cordon the worker. Stopping kubelet alone
does not drain pods or immediately prevent scheduling.

**On ai007**, verify the target is a worker and note whether it already
shows `SchedulingDisabled`. Coordinate with the owner before maintenance.

```bash
kubectl get node "$NODE"
kubectl get pods -A --field-selector "spec.nodeName=$NODE" -o wide
```

With approval, cordon the worker and wait for active CI jobs to finish.
If other workloads need eviction, coordinate a drain with the cluster
maintainer before proceeding.

```bash
kubectl cordon "$NODE"
kubectl get pods -A --field-selector "spec.nodeName=$NODE" -o wide
```

**On the affected worker**, confirm `hostname` matches the target. Only
if maintenance requires taking kubelet offline, run:

```bash
sudo systemctl stop kubelet
systemctl is-active kubelet
```

Expect `inactive`. On ai007, `kubectl get node "$NODE"` may take a short
time to show `NotReady,SchedulingDisabled` as heartbeats expire.

**Routine Hub cache cleanup on `vllm-ci-121` and `vllm-ci-122` only:**
after stopping kubelet, the usual maintenance step is to delete
`/data/huggingface/hub` on the worker being serviced. Stopping kubelet
does not stop existing containers. Check the host, running workloads,
resolved path, backing filesystem and cache size first:

```bash
hostname
sudo crictl ps
sudo realpath -e /data/huggingface/hub
findmnt -T /data/huggingface/hub
sudo du -sh /data/huggingface/hub
```

Proceed only with approval, no active cache users, and a confirmed
node-local cache at that exact path. Skip deletion if the path resolves
elsewhere, is shared, or is not on the filesystem under pressure.
Remove only the `hub` directory, not its parent. Recheck free space and
inodes as in section 2. Subsequent jobs will need to download models again.

**On the same worker**, after maintenance, restore kubelet if you stopped it:

```bash
sudo systemctl start kubelet
systemctl is-active kubelet
xpu-smi discovery
```

**On ai007**, verify readiness, no disk pressure, GPU health and any
intended fences. `Ready` alone is not sufficient:

```bash
kubectl wait --for=condition=Ready "node/$NODE" --timeout=180s
kubectl wait --for=condition=DiskPressure=false "node/$NODE" --timeout=600s
kubectl get node "$NODE"
bash "$FENCE_SCRIPT" gpus "$NODE"
```

If checks fail, keep the worker cordoned and follow section 2. Only if you
cordoned it for this maintenance and the owner approves resuming jobs:

```bash
kubectl uncordon "$NODE"
kubectl get node "$NODE"
```

## 4. Investigate queued jobs and GPU allocation (ai007)

Buildkite `Provisioning agent` alone does not prove a GPU was assigned.
Compare registered devices with allocated claims, not with agent counts.

```bash
kubectl get resourceslices -o json | jq -r '
  .items[] | select(.spec.driver == "gpu.intel.com")
  | .spec as $s | $s.devices[] | [$s.pool.name, .name] | @tsv' |
  sort -u | cut -f1 | uniq -c

kubectl get resourceclaims -A -o json | jq -r '
  .items[] | .metadata as $m | .status.allocation.devices.results[]?
  | select(.driver == "gpu.intel.com")
  | [.pool, .device, $m.namespace, $m.name] | @tsv' | sort

kubectl get pods -A --field-selector=status.phase=Pending -o wide
```

For a specific job, match its Buildkite job UUID to the pod or ask the
controller owner for the mapping. Then inspect its events:

```bash
NS='<namespace>'
POD='<pod-name>'
kubectl describe pod -n "$NS" "$POD"
kubectl get events -n "$NS" --field-selector "involvedObject.name=$POD" \
  --sort-by=.metadata.creationTimestamp
```

- `FailedScheduling`: check claim availability on a single node, taints,
  CPU and memory. The GPU gate may count fenced cards as capacity.
- `Scheduled` followed by a long `Pulling` to `Pulled` interval: investigate
  image size, cache and network. Allocation is not compute utilization.
- No matching pod: check the Buildkite queue and controller before blaming
  GPU capacity. Missing or expired events do not rule out earlier delays.

## 5. Fence one GPU (ai007)

Confirm the incident, target, permissions and any existing claims first.
If access is denied, ask the cluster maintainer. For a persistent change,
use a FluxCD PR; a manual rule is not tracked in Git.

```bash
kubectl auth can-i create devicetaintrules.resource.k8s.io
REASON=xe-wedged
NOTE="GPU repeatedly goes down after recovery"
bash "$FENCE_SCRIPT" fence "$NODE" "$GPU" -r "$REASON" -m "$NOTE" --dry-run
```

Use the actual reason and note. Verify the dry run names the exact node,
PCI address and `NoSchedule`. `created (server dry run)` saves nothing.
Only after explicit approval, apply and verify:

```bash
bash "$FENCE_SCRIPT" fence "$NODE" "$GPU" -r "$REASON" -m "$NOTE"
bash "$FENCE_SCRIPT" list
bash "$FENCE_SCRIPT" gpus "$NODE"
kubectl get node "$NODE"
```

Expect `NoSchedule:<rule>` on the target only, with other fences unchanged.
This blocks new allocations without evicting current jobs. Do not use
`--evict` for routine fencing. For worker maintenance, see section 3.

## 6. Restore scheduling after repair (ai007)

Verify discovery and a successful compute test on the repaired GPU first.
The fence follows the PCI slot even after replacing the card.

```bash
bash "$FENCE_SCRIPT" list
bash "$FENCE_SCRIPT" gpus "$NODE"
kubectl auth can-i delete devicetaintrules.resource.k8s.io
```

If `MANAGED` names a Flux resource, remove the rule through a FluxCD PR
instead. For a manual rule, check the proposed deletion:

```bash
bash "$FENCE_SCRIPT" unfence "$NODE" "$GPU" --dry-run
```

Only after approval, remove the fence and confirm `-` for the target:

```bash
bash "$FENCE_SCRIPT" unfence "$NODE" "$GPU"
bash "$FENCE_SCRIPT" gpus "$NODE"
kubectl get devicetaintrules
kubectl get node "$NODE"
```

No kubelet restart or reboot is required to remove a fence.
