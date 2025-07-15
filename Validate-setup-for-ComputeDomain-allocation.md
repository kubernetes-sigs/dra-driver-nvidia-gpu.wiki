## Prerequisites

This page assumes that

* you have followed the installation instructions.
* all relevant GPU Operator components are running, and in a `Ready` state.
* all DRA driver components are running, and in a `Ready` state.

## Validate `nvidia.com/gpu.clique` node labels

Next up, a meaningful validation step is to confirm that all GPU nodes have been decorated with the Kubernetes node label `nvidia.com/gpu.clique`. Example:

```
$ (echo -e "NODE\tLABEL\tCLIQUE"; kubectl get nodes -o json | \
    jq -r '.items[] | [.metadata.name, "nvidia.com/gpu.clique", .metadata.labels["nvidia.com/gpu.clique"]] | @tsv') | \
    column -t
NODE                 LABEL                  CLIQUE
gb-nvl-043-bianca-1  nvidia.com/gpu.clique  9277d399-0674-44a9-b64e-d85bb19ce2b0.32766
gb-nvl-043-bianca-2  nvidia.com/gpu.clique  9277d399-0674-44a9-b64e-d85bb19ce2b0.32766
```

Notes for troubleshooting:

* The label value is expected to have the shape `<CLIQUE_UUID,CLIQUE_ID>`.
* The [GPU Feature Discovery](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/gpu-feature-discovery) component of the GPU Operator inspects the nodes and sets these labels ([docs](https://github.com/NVIDIA/k8s-device-plugin/tree/main/docs/gpu-feature-discovery#generated-labels)).
* On a given node, per-GPU clique configuration can be inspected with e.g. `nvidia-smi -q | grep -E "ClusterUUID|CliqueId"`.

## Run validation workloads

### Simple IMEX channel injection

Run a simple test to validate that IMEX daemons are started and IMEX channels are injected:

```
cat <<EOF > imex-channel-injection.yaml
---
apiVersion: resource.nvidia.com/v1beta1
kind: ComputeDomain
metadata:
  name: imex-channel-injection
spec:
  numNodes: 1
  channel:
    resourceClaimTemplate:
      name: imex-channel-0
---
apiVersion: v1
kind: Pod
metadata:
  name: imex-channel-injection
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: nvidia.com/gpu.clique
            operator: Exists
  containers:
  - name: ctr
    image: ubuntu:22.04
    command: ["bash", "-c"]
    args: ["ls -la /dev/nvidia-caps-imex-channels; trap 'exit 0' TERM; sleep 9999 & wait"]
    resources:
      claims:
      - name: imex-channel-0
  resourceClaims:
  - name: imex-channel-0
    resourceClaimTemplateName: imex-channel-0
EOF
```
```
$ kubectl apply -f imex-channel-injection.yaml
computedomain.resource.nvidia.com/imex-channel-injection created
pod/imex-channel-injection created
```
```
$ kubectl get pods
NAME                     READY   STATUS    RESTARTS   AGE
imex-channel-injection   1/1     Running   0          3s
```

```
$ kubectl get pods -n nvidia-dra-driver-gpu -l resource.nvidia.com/computeDomain
NAME                                 READY   STATUS    RESTARTS   AGE
imex-channel-injection-6k9sx-ffgpf   1/1     Running   0          3s
```

```
$ kubectl logs imex-channel-injection
total 0
drwxr-xr-x 2 root root     60 Feb 19 10:43 .
drwxr-xr-x 6 root root    380 Feb 19 10:43 ..
crw-rw-rw- 1 root root 507, 0 Feb 19 10:43 channel0
```

```
$ kubectl logs -n nvidia-dra-driver-gpu -l resource.nvidia.com/computeDomain --tail=-1
[...]
IMEX Log initializing at: 3/27/2025 15:47:10.092
[...]
[Mar 27 2025 15:47:10] [INFO] [tid 39] Identified this node as ID 0, using bind IP of '10.115.131.8', and network interface of enP5p9s0
[Mar 27 2025 15:47:10] [INFO] [tid 39] nvidia-imex persistence file /var/run/nvidia-imex/persist.dat does not exist.  Assuming no previous importers.
[Mar 27 2025 15:47:10] [INFO] [tid 39] NvGpu Library version matched with GPU Driver version
[Mar 27 2025 15:47:10] [INFO] [tid 63] Started processing of incoming messages.
[Mar 27 2025 15:47:10] [INFO] [tid 64] Started processing of incoming messages.
[Mar 27 2025 15:47:10] [INFO] [tid 65] Started processing of incoming messages.
[Mar 27 2025 15:47:10] [INFO] [tid 39] Creating gRPC channels to all peers (nPeers = 1).
[Mar 27 2025 15:47:10] [INFO] [tid 66] Started processing of incoming messages.
[Mar 27 2025 15:47:10] [INFO] [tid 39] IMEX_WAIT_FOR_QUORUM != FULL, continuing initialization without waiting for connections to all nodes.
[Mar 27 2025 15:47:10] [INFO] [tid 67] Connection established to node 0 with ip address 10.115.131.8. Number of times connected: 1
[Mar 27 2025 15:47:10] [INFO] [tid 39] GPU event successfully subscribed
```

Clean up:
```
$ kubectl delete -f imex-channel-injection.yaml
computedomain.resource.nvidia.com "imex-channel-injection" deleted
pod "imex-channel-injection" deleted
```




