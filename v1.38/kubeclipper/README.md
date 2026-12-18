# KubeClipper conformance for Kubernetes v1.38

The tested KubeClipper build was `v1.8.0-rc.0+6cd425d` on linux/amd64. Its [source revision](https://github.com/kubeclipper/kubeclipper/commit/6cd425dba6de2bb10a2a02ef324f46517ffac90c) is `6cd425dba6de2bb10a2a02ef324f46517ffac90c`. The offline bundle `kc-amd64.tar.gz` included Kubernetes v1.38.0, containerd v2.3.8, and Calico v3.33.1. The bundle SHA-256 was `c3747eb3aa41111c73f883bc02ef1448373411a53651923734604fdea2040db4`.

## Environment

Use three amd64 hosts with four CPUs and 8 GiB of memory each. The control plane and one worker used Ubuntu 24.04.3 LTS. The other worker used Ubuntu 22.04.5 LTS. Allow containerd to pull the upstream test images from `registry.k8s.io` and Docker Hub, including registry redirects. If a proxy is needed for these pulls, configure it for containerd and bypass the proxy for cluster and service traffic.

## Create the cluster

Use the release-1.8 daily build bundle whose SHA-256 matches the value above. The daily build URL can change as new bundles are published. See the [KubeClipper documentation](https://kubeclipper.io/en/docs/) for additional installation details.

Set `CONTROL_PLANE`, `WORKER_1`, and `WORKER_2` to the host IPs, `SSH_KEY` to the deployment key, and `NODE_INTERFACE` to the interface used for node-to-node traffic. Use the `kcctl` binary from `kc/bin/kcctl` in the bundle.

```sh
kcctl deploy --server "$CONTROL_PLANE" \
  --agent "$CONTROL_PLANE,$WORKER_1,$WORKER_2" \
  --pk-file "$SSH_KEY" --pkg ./kc-amd64.tar.gz \
  --ip-detect "interface=$NODE_INTERFACE" \
  --node-ip-detect "interface=$NODE_INTERFACE" \
  --kc-server-health-check-timeout 2m -y

kcctl create cluster --name conformance --master "$CONTROL_PLANE" \
  --worker "$WORKER_1,$WORKER_2" \
  --calico.ipv4-auto-detection "interface=$NODE_INTERFACE" \
  --k8s-version v1.38.0 --cri-version 2.3.8 --cni-version v3.33.1 -y
```

On the control-plane host, use `/etc/kubernetes/admin.conf` to access the cluster. Wait for all three nodes to be Ready and for Calico and CoreDNS to be operational. Set `CONTROL_PLANE_NODE` to the Kubernetes node name of the control-plane host. Remove its control-plane scheduling taints on this dedicated test cluster, as was done during suite initialization.

```sh
export KUBECONFIG=/etc/kubernetes/admin.conf
kubectl taint node "$CONTROL_PLANE_NODE" \
  node-role.kubernetes.io/master:NoSchedule- \
  node-role.kubernetes.io/control-plane:NoSchedule-
kubectl get nodes -o wide
```

## Run conformance

Use [Sonobuoy v0.57.6](https://github.com/vmware-tanzu/sonobuoy/releases/tag/v0.57.6) with the upstream conformance image.

```sh
sonobuoy run --mode=certified-conformance --plugin e2e \
  --kubernetes-version=v1.38.0 \
  --image-pull-policy IfNotPresent --force-image-pull-policy
sonobuoy status
```

Once the run completes, retrieve the result archive. The original `e2e.log` and `junit_01.xml` are under `plugins/e2e/results/global/`.

```sh
outfile=$(sonobuoy retrieve)
sonobuoy results "$outfile"
```
