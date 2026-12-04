# MyKube Distribution v1.0.0 - Kubernetes v1.37 conformance

MyKube Distribution is a Kubernetes distribution by OnPoom Corporation, based on RKE2.
It installs a pinned component set on Rocky Linux 9 from a single bastion host,
with the CIS profile, SELinux, an audit log and etcd snapshots turned on.

| Component | Version |
|---|---|
| Kubernetes | v1.37.2 |
| RKE2 | v1.37.2+rke2r1 |
| CNI | Canal |

Documentation: https://mykube.axbase.co.kr/docs/

## Test environment

Rocky Linux 9 VMs (x86_64, SELinux enforcing): 1 bastion, 1 master, 2 workers.

## Create the cluster

On the bastion:

```sh
curl -LO https://mykube.axbase.co.kr/download/mykube-1.0.0.tar.gz
tar xzf mykube-1.0.0.tar.gz
cd mykube-1.0.0
./bastion-setup.sh
./kubernetes-setup.sh
```

Answers used for this test: 1 master and 2 workers, load balancer on the bastion, no optional add-ons.

Check the cluster:

```sh
kubectl get nodes -o wide
```

## Run the conformance test

Install Sonobuoy on the bastion:

```sh
curl -LO https://github.com/vmware-tanzu/sonobuoy/releases/download/v0.57.5/sonobuoy_0.57.5_linux_amd64.tar.gz
tar xzf sonobuoy_0.57.5_linux_amd64.tar.gz sonobuoy
sudo install -m 755 sonobuoy /usr/local/bin/sonobuoy
```

Run the test:

```sh
sonobuoy run --mode=certified-conformance \
  --plugin-env=e2e.E2E_EXTRA_ARGS="--non-blocking-taints=node-role.kubernetes.io/control-plane,node-role.kubernetes.io/etcd,CriticalAddonsOnly"
sonobuoy status          # repeat until the status is "complete"
outfile=$(sonobuoy retrieve)
mkdir ./results; tar xzf $outfile -C ./results
```

The control-plane node has the `CriticalAddonsOnly` taint, so it is listed as non-blocking. No tests are skipped.
The `sonobuoy` namespace is exempt from the default `restricted` Pod Security level, so the test pods can run.

The results are in:

```sh
./results/plugins/e2e/results/global/e2e.log
./results/plugins/e2e/results/global/junit_01.xml
```

Result of this run (2026-12-04): 462 Passed, 0 Failed, 0 Pending, 2744 Skipped.
