We push build artifacts (container images, Helm charts) to [GHCR](https://github.com/NVIDIA/k8s-dra-driver-gpu/pkgs/container/k8s-dra-driver-gpu).

You can Helm-install a development version by using `oci://ghcr.io/nvidia/k8s-dra-driver-gpu` as the chart repository locator, and by referring to a specific build via `--version` constraint.

The argument to `--version` must be an item with a `-chart` suffix from [this package list](https://github.com/NVIDIA/k8s-dra-driver-gpu/pkgs/container/k8s-dra-driver-gpu).

Example: `--version "25.12.0-dev-f8fceeae-chart"`.

A complete `helm install` example:

```
$ helm install \
    nvidia-dra-driver-gpu \
    oci://ghcr.io/nvidia/k8s-dra-driver-gpu \
    --version "25.12.0-dev-66e0153f-chart" \
    --namespace nvidia-dra-driver-gpu \
    --create-namespace \
    --set logVerbosity=6 \
    --set resources.gpus.enabled=true \
    --set featureGates.DynamicMIG=true \
    --set 'gpuResourcesEnabledOverride=true \
    --set nvidiaDriverRoot=/run/nvidia/driver
```

Of course, pick chart parameters suited for _your_ use case.

If you need to take control of a specific feature gate, use a `helm` CLI flag of the following shape: `--set featureGates.IMEXDaemonsWithDNSNames=false`.
