## Prerequisites

* Kubernetes v1.32 or newer.
* DRA and corresponding API groups must be enabled ([see Kubernetes docs](https://kubernetes.io/docs/tasks/configure-pod-container/assign-resources/set-up-dra-cluster/#enable-dra)).
* [CDI](https://github.com/cncf-tags/container-device-interface?tab=readme-ov-file#how-to-configure-cdi) must be enabled in the underlying container runtime (such as containerd or CRI-O).
* NVIDIA GPU Driver 565 or later.

We recommend [installing](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/getting-started.html#common-chart-customization-options) GPU Operator v25.10.x or newer to cover the last two items on the list above (as well as for many other good reasons!).
Soon, the preferred method to install this DRA driver will be through the GPU Operator anyway (this driver will then no longer require installation as a separate Helm chart).
The state of this integration work can be followed [here](https://github.com/NVIDIA/gpu-operator/pull/1541).

#### If you want to use ComputeDomains and a pre-installed ("host-provided") GPU Driver:

* Make sure to have the corresponding `nvidia-imex-*` packages installed (via your Linux distribution's package manager).
* Disable the IMEX systemd service before installing the GPU Operator (on all GPU nodes), with e.g. `systemctl disable --now nvidia-imex.service && systemctl mask nvidia-imex.service`.
* Refer to the [docs on installing the GPU Operator with a pre-installed GPU driver](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/getting-started.html#pre-installed-nvidia-gpu-drivers).

## Configure and install the DRA driver with Helm

Release artifacts of this DRA driver are published to NVIDIA's container registry NGC ([Helm chart](https://catalog.ngc.nvidia.com/orgs/nvidia/helm-charts/nvidia-dra-driver-gpu), [container images](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/k8s-dra-driver-gpu)).
The instructions below consume those artifacts.
If you're interested in testing nightly development builds at your own risk, head over to [this page](https://github.com/NVIDIA/k8s-dra-driver-gpu/wiki/Installing-a-development-build).

1. Add the [NVIDIA NGC Catalog's](https://catalog.ngc.nvidia.com/) Helm chart repository:

    ```
    helm repo add nvidia https://helm.ngc.nvidia.com/nvidia && helm repo update
    ```

2. Install the DRA driver, providing install-time configuration parameters.

    Example for _Operator-provided_ GPU driver:

    ```
    helm install nvidia-dra-driver-gpu nvidia/nvidia-dra-driver-gpu \
        --version="25.12.0" \
        --create-namespace \
        --namespace nvidia-dra-driver-gpu \
        --set resources.gpus.enabled=false \
        --set nvidiaDriverRoot=/run/nvidia/driver
    ```


    Example for _host-provided_ GPU driver:

    ```
    helm install nvidia-dra-driver-gpu nvidia/nvidia-dra-driver-gpu \
        --version="25.12.0" \
        --create-namespace \
        --namespace nvidia-dra-driver-gpu \
        --set resources.gpus.enabled=false
    ```

All install-time configuration parameters can be listed by running `helm show values nvidia/nvidia-dra-driver-gpu`.

#### Notes on selecting either of ComputeDomain and GPU support

* By default, both resource types [are enabled](https://github.com/NVIDIA/k8s-dra-driver-gpu/blob/cfe35ffd3d2c8872a83c029e26376ca168e2c409/deployments/helm/nvidia-dra-driver-gpu/values.yaml#L56). 
* A common mode of operation for now is to enable only the ComputeDomain subsystem (to have GPUs allocated using the traditional device plugin). The examples above achieve that by using `--set resources.gpus.enabled=false`.
* Likewise, if you only want to enable GPU support, you can also use `--set resources.computeDomains.enabled=false`.

#### Notes on `nvidiaDriverRoot`

* Setting this parameter incorrectly is a common source of error.
* The examples above use `nvidiaDriverRoot=/run/nvidia/driver` -- that location is where an GPU Operator-provided GPU driver is placed.
* That configuration parameter must be changed in case the GPU driver is installed straight on the host (typically at `/`, which is the default value for nvidiaDriverRoot).


## Validate installation

A lot can go wrong, depending on the exact nature of your Kubernetes environment and specific hardware and driver choices as well as configuration options chosen. That is why NVIDIA recommends performing a set of validation tests to confirm the basic functionality of your setup. To that end, NVIDIA has prepared separate documentation:

* [Testing ComputeDomain allocation](https://github.com/NVIDIA/k8s-dra-driver-gpu/wiki/Validate-setup-for-ComputeDomain-allocation)
* [Testing GPU allocation](https://github.com/NVIDIA/k8s-dra-driver-gpu/wiki/Validate-setup-for-GPU-allocation)

## Special topics


### Upgrading

It is critical that you read and follow this section carefully.

When you upgrade from "last stable" (e.g., `v25.8.1`) to "next stable" (e.g., `v25.12.0`), the driver guarantees that

* old workload keeps running
* old workload is deleteable after the upgrade

To achieve that, adhere to the following order:

#### 1) Update custom resource definitions

The exact command for this can be found in the release notes for a particular release.
Generally, this is to be done with `kubectl apply`, as in the following example

```
kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-dra-driver-gpu/refs/tags/v25.12.0/deployments/helm/nvidia-dra-driver-gpu/crds/resource.nvidia.com_computedomains.yaml
```

#### 2) Update the chart

Do this by running `helm upgrade -i ...`.
This method is decisively different from `helm uninstall ... && helm install ...` (it for example ensures to not remove service accounts underneath existing Kubernetes objects).


### Downgrading

TBD

### Feature gates

TBD

### Installing a Validating Admission Webhook

This component is disabled by default.

The webhook inspects user-given `ResourceClaim` and `ResourceClaimTemplate` specifications and validates their so-called opaque configuration parameters (user-given data otherwise not validated by the Kubernetes API server). This is helpful to enforce invariants and to provide actionable feedback to the user early in the information flow.

Also see Kubernetes' [docs for admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/).

To enable the webhook, first install cert-manager and its CRDs (see below); then set `webhook.enabled=true` upon Helm chart installation.

```bash
helm install \
  --repo https://charts.jetstack.io \
  --version v1.16.3 \
  --create-namespace \
  --namespace cert-manager \
  --wait \
  --set crds.enabled=true \
  cert-manager \
  cert-manager
```