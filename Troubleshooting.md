## Collecting data

#### Kubelet plugin logs 

Collect all kubelet plugin logs into a single file:
```
kubectl logs \
    -n nvidia-dra-driver-gpu \
    -l nvidia-dra-driver-gpu-component=kubelet-plugin \
    --prefix \
    --all-containers \
    --timestamps \
    --tail=-1 \
    > dra-driver-dbg_plugins_$(date -u +"%Y-%m-%dT%H:%M:%SZ").log
```

Notes:
- In a larger-scale environment, this may fetch a lot of data.
- Adding `--prefix` and `--timestamps` is critical for debuggability.

## Controlling log verbosity


#### Kubelet plugins
Set log verbosity across kubelet plugin instances (restarts all plugin pods):

```
kubectl set env ds nvidia-dra-driver-gpu-kubelet-plugin -n nvidia-dra-driver-gpu LOG_VERBOSITY=6
```

#### Controller

Set log verbosity of just the controller pod (restarts the pod):
```
kubectl set env deployment nvidia-dra-driver-gpu-controller -n nvidia-dra-driver-gpu LOG_VERBOSITY=6
```

#### ComputeDomain daemons

Set log verbosity of CD daemons started _in the future_ (this restarts the controller pod):
```
kubectl set env deployment nvidia-dra-driver-gpu-controller -n nvidia-dra-driver-gpu LOG_VERBOSITY_CD_DAEMON=6
```