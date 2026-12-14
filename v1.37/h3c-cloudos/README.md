# Conformance tests on H3C CloudOS cluster

This document describes how to provision a Kubernetes cluster with H3C CloudOS
and run the CNCF Certified Kubernetes Conformance tests against it,
so that the results in this submission can be reproduced.

## Test environment

- H3C CloudOS version: E7118P01
- Kubernetes version: v1.37.2
- Node OS: NingOS V3 1.0.2403
- Container runtime: containerd 2.4.2
- CNI: Calico v3.33.1
- Sonobuoy version: v0.57.5

## Provision a Kubernetes cluster with H3C CloudOS

1. Prepare the nodes: install the supported OS on each node, configure
   networking/hostnames, and make sure SSH access from the CloudOS management
   node is available. At least three nodes are required (see the
   configuration notes below). The first prepared node (NODE1) hosts the
   rebirth platform, accessible at `https://{NODE1_IP}:9091`.
2. Open the rebirth platform in a browser, select the Kubernetes version,
   add the prepared node IPs one by one, and follow the on-page instructions
   to complete the cluster initialization.
3. Confirm and wait until the cluster status becomes **Running**.
4. Verify the cluster is ready:

```sh
kubectl get nodes    # all nodes should be Ready
kubectl version
```

### Configuration notes for conformance

- No special/tainted configuration is required: the tests were run against a
  cluster created with default settings.
- The cluster must consist of at least three nodes; some conformance
  test cases (e.g. DaemonSet, pod anti-affinity) require scheduling pods on
  different nodes.

## Retrieve cluster credentials

Log in to the CloudOS console, go to the cluster detail page, download the
admin kubeconfig, and set it up on the client machine:

```sh
export KUBECONFIG=<path-to-kubeconfig>
kubectl get nodes   # sanity check
```

## Run the conformance tests

The tests were run with the official
[sonobuoy](https://github.com/vmware-tanzu/sonobuoy) CLI.
Install sonobuoy from the release binary:

```sh
VERSION=0.57.5
OS=linux
ARCH=amd64
wget "https://github.com/vmware-tanzu/sonobuoy/releases/download/v${VERSION}/sonobuoy_${VERSION}_${OS}_${ARCH}.tar.gz"
tar -xzf "sonobuoy_${VERSION}_${OS}_${ARCH}.tar.gz" -C /usr/local/bin sonobuoy
chmod +x /usr/local/bin/sonobuoy
```

Run the certified-conformance suite (a full run typically takes 1.5–2 hours):

```sh
sonobuoy run --mode=certified-conformance
```

Check progress:

```sh
sonobuoy status
sonobuoy logs -f
```

Once `sonobuoy status` shows the run as `completed`, retrieve the results:

```sh
sonobuoy retrieve .
mkdir ./results && tar xzf *.tar.gz -C ./results
```

The files required for this submission are located at
`plugins/e2e/results/global/{e2e.log,junit_01.xml}`.

To clean up all resources created by sonobuoy:

```sh
sonobuoy delete
```
