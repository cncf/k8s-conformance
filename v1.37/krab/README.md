# Conformance results: kubeadm control plane + krab worker nodes (krab)

Product: **krab** — a lightweight Kubernetes distribution whose worker nodes run the
`krab` agent, a single static Linux binary that replaces kubelet, kube-proxy, the CNI
agent and the container runtime (it embeds WireGuard mesh networking, nftables
ClusterIP services, cluster DNS and [youki](https://youki.dev)-based OCI execution).
The control plane is upstream `kubeadm`, unmodified. Type: distribution.

- Source repository: https://github.com/telotonet/krabkube
- krab version certified: **v0.2.10**
- Kubernetes version tested: **v1.37.0**
- Tool: Sonobuoy **v0.57.6** (`sonobuoy/sonobuoy@sha256:e98e6d3d276d0db48c124e798aa61157c6d404cd9142333033b7f659c1cdd146`), run with `--mode=certified-conformance`
- Runner for the recorded run: GitHub Actions `ubuntu-latest`, full cluster inside Docker (see "Automated reproduction")

## Cluster layout

One `kubeadm` control-plane node (kept tainted `NoSchedule`, so every conformance
workload pod runs on a krab worker) and **two krab worker nodes** (`krab1`, `krab2`).
CoreDNS is kept on the control plane as with plain kubeadm; `kube-proxy` is pinned to
the control-plane node only (krab workers implement ClusterIP and cluster DNS inside
the `krab` agent itself). A CNI plugin (`ptp`) is installed on the control-plane node
only; krab workers do not use CNI.

## Prerequisites

- Linux workers, x86_64, root.
- `kubeadm`, `kubelet`, `containerd` on the control-plane node (any standard kubeadm setup).
- krab worker nodes need only: the `krab` binary, the `youki` binary
  ([v0.8.0](https://github.com/youki-dev/youki/releases/download/v0.8.0/youki-0.8.0-x86_64-musl.tar.gz),
  sha256 `e3ec521c90b4885b8e9a32494d98cf95e742957a6f010bccac78090ed69186ca`),
  `iproute2`, `nftables`, `wireguard-tools`, and kernel modules `wireguard` and `br_netfilter`.
- Bootstrap token and CA hash: `kubeadm token create --print-join-command`.

## Control plane

`kubeadm init` with the standard configuration (pod CIDR `10.42.0.0/16`, service CIDR
`10.43.0.0/16`). Do not remove the `node-role.kubernetes.io/control-plane:NoSchedule`
taint and do not delete CoreDNS. Pin `kube-proxy` to the control-plane node:

```sh
kubectl patch daemonset kube-proxy -n kube-system --type merge -p \
'{"spec":{"template":{"spec":{"affinity":{"nodeAffinity":{"requiredDuringSchedulingIgnoredDuringExecution":{"nodeSelectorTerms":[{"matchExpressions":[{"key":"krab.io/agent","operator":"DoesNotExist"}]}]}}}}}}}'
```

Install a CNI on the control-plane node only (any working CNI is acceptable; the
recorded run used `ptp` + `portmap` with the node's `podCIDR` in
`/etc/cni/net.d/10-krab-ptp.conflist`).

RBAC the krab agents need:

```sh
kubectl apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata: {name: krab-network-reader}
rules:
- apiGroups: [""]
  resources: [nodes]
  verbs: [list, watch]
- apiGroups: [discovery.k8s.io]
  resources: [endpointslices]
  verbs: [list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata: {name: krab-network-reader}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: krab-network-reader}
subjects: [{apiGroup: rbac.authorization.k8s.io, kind: Group, name: "system:nodes"}]
EOF
```

```sh
kubectl apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: krab-network-policy-reader
rules:
- apiGroups: [networking.k8s.io]
  resources: [networkpolicies]
  verbs: [list, watch]
- apiGroups: [""]
  resources: [namespaces, pods]
  verbs: [list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: krab-network-policy-reader
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: krab-network-policy-reader
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:nodes
EOF
```

Approve the `kubelet-serving` CSRs the agents create (as with kubelet
`serverTLSBootstrap`): `kubectl certificate approve <csr>` for each
`csr-krab-*` with signer `kubernetes.io/kubelet-serving`.

## Worker nodes (krab)

Download the release tarball from
https://github.com/telotonet/krabkube/releases (krab v0.2.10) or build with
`cargo build --release --target x86_64-unknown-linux-musl -p krabkube`. On each
worker (`krab1`, `krab2`), as root:

```sh
krab agent join \
  --server https://<API-VIP>:6443 --token-file /path/to/join-token \
  --ca-hash sha256:<hash> --node-name krab1 \
  --data-dir /var/lib/krab \
  --runtime native --youki /usr/local/bin/youki \
  --native-root /var/lib/krab/native --volume-root /var/lib/krab/volumes \
  --serving-dir /var/lib/krab/serving \
  --native-allow-cidr <API-SERVER-ADDRESS>/32 --native-trust-cidr <API-SERVER-ADDRESS>/32 \
  --native-seccomp-profile /var/lib/krab/seccomp.json \
  --native-subnet auto --cluster-cidr 10.42.0.0/16 --wireguard \
  --service-proxy --cluster-dns \
  --network-policy --allow-host-network --allow-privileged --allow-probe-host \
  --allow-host-path /tmp --allow-host-path /etc/hosts --allow-host-path /var/lib/sonobuoy --allow-host-path /
```

Configuration notes (all defaults are security opt-ins enabled here for the
conformance suite; see `docs/AGENT.md` in the source repository for semantics):

- `--native-subnet auto` takes the worker's `spec.podCIDR` assigned by the control
  plane; `--wireguard` builds the encrypted pod network between krab workers.
- `--native-allow-cidr <api>/32` lets pods reach the API server address (so they can
  use `kubernetes.default`); `--native-trust-cidr <api>/32` makes the agent trust
  connections from that same address, which the aggregated APIs need to reach webhook
  pods. Both take the address used with `--server`; conformance webhook specs need
  them.
- `--native-seccomp-profile <file>` applies an operator-provided seccomp profile to
  native pods; without the flag no profile is injected. The recorded run generated a
  profile allowing every syscall defined for x86_64 (see `bench/kubeadm-certified.sh`).
- `--network-policy` enables NetworkPolicy enforcement (conformance NetworkPolicy specs).
- `--allow-host-network` / `--allow-privileged` / `--allow-probe-host` enable, per
  node, hostNetwork pods, privileged containers and host-targeted probes, all used by
  conformance specs (for example `KubeletManagedEtcHosts` creates a hostNetwork pod).
- `--allow-host-path <path>` opens exact host paths for hostPath volumes: `/etc/hosts`
  (kubelet-managed `/etc/hosts` conformance spec, `HostPathFileOrCreate` mount),
  `/tmp` (exact entry used by the stand), `/var/lib/sonobuoy` (Sonobuoy worker
  DaemonSet hostPath) and `/` (the Sonobuoy `systemd-logs` node-log plugin mounts the
  node root; an exact `/` entry never acts as a prefix).
- Routing between the control-plane pod network and the krab pod networks: the
  recorded run added host routes for each node's `spec.podCIDR`
  (`ip route replace <podCIDR> via <node-ip>` on each side). On an ordinary
  multi-VM cluster the same connectivity is provided by your router or by static
  routes; krab workers advertise their podCIDR via the standard `Node` object.

`kubectl get nodes -o wide` must show `krab1`/`krab2` Ready with
`CONTAINER-RUNTIME` `krab-native://...`, and their `INTERNAL-IP` addresses.

## Running the conformance tests

```sh
sonobuoy run --mode=certified-conformance --wait \
  --sonobuoy-image sonobuoy/sonobuoy@sha256:e98e6d3d276d0db48c124e798aa61157c6d404cd9142333033b7f659c1cdd146 \
  --kubernetes-version v1.37.0 \
  --plugin-env=e2e.E2E_EXTRA_ARGS="--non-blocking-taints=node-role.kubernetes.io/control-plane"
outfile=$(sonobuoy retrieve)
mkdir ./results; tar xzf "$outfile" -C ./results
# submission files: ./results/plugins/e2e/results/global/{e2e.log,junit_01.xml}
sonobuoy delete --wait --all
```

The `--non-blocking-taints` argument lets the e2e suite start while the control
plane keeps its `NoSchedule` taint. Before Sonobuoy starts, the automated
fixture verifies that a two-replica workload lands on `krab1` and `krab2`
and that both pods can serve requests.

## Automated reproduction

The GitHub Actions job uses an `ubuntu-latest` runner with a 360-minute
timeout. It builds krab with the Rust stable toolchain
(`x86_64-unknown-linux-musl`), downloads youki v0.8.0 and Sonobuoy v0.57.6 (both
pinned by sha256, as above), then executes `bench/kubeadm-certified.sh` from the krab
source tree with `KRAB`, `YOUKI`, `SONOBUOY` environment variables pointing at
those binaries. The script creates the whole cluster described above inside Docker
(one control-plane node, two krab workers, the `spread` two-pod anti-affinity
placement check that asserts both pods land on `krab1`/`krab2`, cross-node HTTP
checks, then the `sonobuoy run --mode=certified-conformance` command above with
`--wait=340 --timeout=19800`), and writes `e2e.log`, `junit_01.xml` and
`results.tar.gz` as job artifacts.

The worker image includes `journalctl` for Sonobuoy's built-in `systemd-logs`
plugin. The worker journals are empty in this fixture. Agent output is
available in the Docker container logs.
