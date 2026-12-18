# MSAP.ai Conformance Test (Kubernetes v1.36)

This document describes how to install an MSAP.ai cluster and reproduce the
Kubernetes conformance results submitted in this directory.

- Product: MSAP.ai (OPENMARU, Inc.)
- Kubernetes version: v1.36.5 (RKE2 based, `v1.36.5+rke2r1`)
- Cluster: 3 control-plane/etcd nodes, 3 worker nodes
- Test tool: Sonobuoy v0.57.6

---

## 1. Install the MSAP.ai cluster

MSAP.ai is installed with Ansible from a bastion machine.
Product documentation: https://docs.openmaru.io/docs/msap-user-guide/msap-console-user-guide/

```bash
## Install required packages on the bastion machine
./bastion-setup.sh

## Install Ansible Galaxy modules
./run-ansible-galaxy-install.sh

## Edit the Ansible inventory (control-plane and worker nodes)
vi inventory/inventory.ini

## Install Docker and prepare the basic environment
./run-playbook.sh bastion-prepare.yaml

## Install system utilities
./run-playbook.sh openmaru-cop-system-setup.yaml

## Install the time synchronization server
./run-playbook.sh bastion-chronyd.yaml

## Install the DNS server
./run-playbook.sh bastion-dns.yaml
./run-playbook.sh openmaru-cop-system-dns.yaml

## Install HAProxy (API server load balancer)
./run-playbook.sh bastion-haproxy.yaml

## Install NFS
./run-playbook.sh bastion-nfs.yaml

## Install the MSAP.ai Kubernetes cluster
./kubernetes-setup.sh
```

Verify the cluster:

```bash
$ kubectl get nodes
NAME      STATUS   ROLES                AGE   VERSION
master1   Ready    control-plane,etcd   51m   v1.36.5+rke2r1
master2   Ready    control-plane,etcd   48m   v1.36.5+rke2r1
master3   Ready    control-plane,etcd   48m   v1.36.5+rke2r1
worker1   Ready    worker               50m   v1.36.5+rke2r1
worker2   Ready    worker               49m   v1.36.5+rke2r1
worker3   Ready    worker               49m   v1.36.5+rke2r1
```

---

## 2. Install Sonobuoy

```bash
wget https://github.com/vmware-tanzu/sonobuoy/releases/download/v0.57.6/sonobuoy_0.57.6_linux_amd64.tar.gz
tar -xvzf sonobuoy_0.57.6_linux_amd64.tar.gz
sudo mv sonobuoy /usr/local/bin/
sonobuoy version --kubeconfig ~/.kube/config
```

---

## 3. Run the certified conformance test

```bash
sonobuoy run --mode=certified-conformance
```

Check the status until the e2e plugin shows `complete`:

```bash
sonobuoy status
```

---

## 4. Retrieve and check the results

```bash
outfile=$(sonobuoy retrieve)
mkdir ./results
tar xzf $outfile -C ./results
sonobuoy results $outfile
```

The submitted files are taken from:

- `./results/plugins/e2e/results/global/e2e.log`
- `./results/plugins/e2e/results/global/junit_01.xml`

---

## 5. Clean up

```bash
sonobuoy delete --wait
```
