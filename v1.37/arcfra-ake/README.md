# Conformance tests for Arcfra Kubernetes Engine

## Install Arcfra Kubernetes Engine

1. First purchase and install `Arcfra Cloud Operating System` and `Arcfra Operation Center`, and prepare the `Arcfra Kubernetes Engine` installation package.
1. Log in to the `Arcfra Operation Center` UI through a browser, and jump to the `Kubernetes Service` page.
1. According to the prompt on the page, upload the `Arcfra Kubernetes Engine` installation package and start the installation.
1. Wait for the `Arcfra Kubernetes Engine` installation to complete.

## Create a Workload Cluster

After installing Arcfra Kubernetes Engine, follow the steps below to create a workload cluster using `v1.37.x` K8s version:

1. Log in to the `Arcfra Operation Center` UI through a browser, and jump to the `Kubernetes Service` page.
1. Click `Workload Cluster`, then click `+ Create`, choose `Create cluster of virtual machines`.
1. In `Basic Information`, select the Kubernetes `v1.37.4` template for Rocky Linux 9.9 (amd64) under `Kubernetes Version` and complete the remaining fields.
1. Finally click `Create` to create the workload cluster.
1. Wait for the workload cluster to become ready.

## Prepare for Conformance Test

After the Workload Cluster is ready, we need to do some preparatory work:

1. Log in to the `Arcfra Operation Center` UI through a browser, and jump to the `Kubernetes Service` page. Find your cluster in `Workload Cluster`.
1. Click `···`, then click `Suspend Reconciliation` to Pause the reconciliation of the Workload Cluster.
1. Click `Settings` `Management Cluster`, `Download Kubeconfig` in turn to Download Management Cluster kubeconfig file.
4. Connect to the Management Cluster and delete `k8tz` Addon. Take the cluster name as `ake-cluster` as an example:
```sh
$ kubectl delete addon ake-cluster-k8tz
```


## Run Conformance Test

1. Fetch Workload Cluster kubeconfig file from `Arcfra Operation Center` UI and save it locally. Configure KUBECONFIG env:
```sh
$ export KUBECONFIG="/path/to/your/workload/cluster/kubeconfig/file"
```

2. Download a [binary release](https://github.com/vmware-tanzu/sonobuoy/releases) of the sonobuoy CLI, or build it yourself by running:
```sh
$ go install github.com/vmware-tanzu/sonobuoy@latest
```

3. Run sonobuoy:
```sh
$ sonobuoy run --mode=certified-conformance
```

4. Check the status:
```sh
$ sonobuoy status
```

5. Once the `sonobuoy status` shows the run as `completed`, copy the output directory from the main Sonobuoy pod to a local directory:
```sh
$ outfile=$(sonobuoy retrieve)
```

6. Extract the contents into `./results` with:
```sh
$ mkdir ./results; tar xzf $outfile -C ./results
```

7. Clean up Kubernetes objects created by Sonobuoy:
```sh
$ sonobuoy delete
```

## Recover the Workload Cluster

Resume the reconciliation of the Workload Cluster on UI.
