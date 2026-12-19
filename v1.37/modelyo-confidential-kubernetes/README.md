# Modelyo Confidential Kubernetes

Managed Kubernetes on Modelyo Confidential Cloud: k3s clusters whose control plane and worker nodes run as Intel TDX confidential VMs in an attested customer workspace.

Tested: Modelyo Confidential Kubernetes v1.19.1, Kubernetes v1.37.3+k3s1, one control plane node and 2 worker nodes of instance type `c3-standard-4`, in the cluster's default configuration.

## Cluster Setup

You need a Modelyo account (the Portal address and credentials come from Modelyo), the `modelyo` CLI from the Portal's **Downloads** menu, and `kubectl`.
The CLI is documented at https://docs.modelyo.com/reference/cli/cli-overview, and the same steps in the Portal at https://docs.modelyo.com/get-started/quick-start.
Each create command returns once the request is accepted: wait until the resource's `get` shows status `Active` before the next step.

1. Log in and select a project:
   ```
   modelyo auth login <user> --domain <domain>
   modelyo projects select <project>
   ```
2. Create a workspace on release v1.19.1 and attest it. Gateways and clusters can only be created in an attested workspace (https://docs.modelyo.com/guides/workspaces/create-a-workspace):
   ```
   modelyo workspaces create --name ws-cncf --version v1.19.1
   modelyo workspaces get ws-cncf
   modelyo workspaces attest ws-cncf
   ```
3. Create a gateway, then a cluster with one control plane node (https://docs.modelyo.com/guides/kubernetes/clusters):
   ```
   modelyo gateways create --name gw-cncf --workspace ws-cncf
   modelyo kubernetes create --name cl-cncf --workspace ws-cncf --size c3-standard-4
   modelyo kubernetes get cl-cncf --workspace ws-cncf
   ```
4. Add a pool of 2 worker nodes:
   ```
   modelyo kubernetes pools create --name pool-cncf --cluster cl-cncf --workspace ws-cncf --number 2 --size c3-standard-4
   modelyo kubernetes pools get pool-cncf --cluster cl-cncf --workspace ws-cncf
   ```
5. Expose the cluster API through the gateway, download its kubeconfig and wait for every node to be Ready (https://docs.modelyo.com/guides/kubernetes/kubeconfig):
   ```
   modelyo kubernetes expose cl-cncf --workspace ws-cncf --gateway gw-cncf --endpoint cluster
   modelyo kubernetes kubeconfig cl-cncf --workspace ws-cncf --gateway gw-cncf > kubeconfig.yaml
   export KUBECONFIG=$PWD/kubeconfig.yaml
   kubectl get nodes
   ```

## Running Conformance Tests

1. Download sonobuoy v0.57.6 from https://github.com/vmware-tanzu/sonobuoy/releases and start the run:
   ```
   sonobuoy run --mode=certified-conformance
   ```
2. Check its status until it reports that it has completed (the run takes about two hours):
   ```
   sonobuoy status
   ```
3. Retrieve and review the results:
   ```
   outfile=$(sonobuoy retrieve)
   mkdir ./results; tar xzf $outfile -C ./results
   sonobuoy results $outfile
   ```
   `e2e.log` and `junit_01.xml` are in `./results/plugins/e2e/results/global/`.
4. Remove what sonobuoy created:
   ```
   sonobuoy delete --wait
   ```
