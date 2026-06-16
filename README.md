# Kubernetes Cluster Upgrade (v1.35.5 → v1.36.2) Using kubeadm

## Environment

| Node Name | Role          |
| --------- | ------------- |
| kmaster   | Control Plane |
| kworker1  | Worker Node   |
| kworker2  | Worker Node   |

---

# Step 1: Verify Current Cluster Version

Run on the master node:

```bash
kubectl get nodes
```

Example Output:

```bash
NAME       STATUS   ROLES           VERSION
kmaster    Ready    control-plane   v1.35.5
kworker1   Ready    <none>          v1.35.5
kworker2   Ready    <none>          v1.35.5
```

This confirms the current Kubernetes version running in the cluster.

---

# Step 2: Upgrade the Control Plane (Master Node)

## Update Kubernetes Repository

Edit:

```bash
sudo vi /etc/apt/sources.list.d/kubernetes.list
```

Change:

```text
https://pkgs.k8s.io/core:/stable:/v1.35/deb/
```

To:

```text
https://pkgs.k8s.io/core:/stable:/v1.36/deb/
```

Update package information:

```bash
sudo apt update
```

---

## Upgrade kubeadm

Remove package hold:

```bash
sudo apt-mark unhold kubeadm
```

Install the new version:

```bash
sudo apt-get install -y kubeadm=1.36.2-2.1
```

Hold the package again:

```bash
sudo apt-mark hold kubeadm
```

Verify:

```bash
kubeadm version
```

---

## Create Upgrade Plan

```bash
sudo kubeadm upgrade plan
```

This command checks cluster health and shows available upgrade versions.

---

## Upgrade Control Plane Components

```bash
sudo kubeadm upgrade apply v1.36.2
```

This upgrades:

* API Server
* Controller Manager
* Scheduler
* Cluster Configuration
* CoreDNS (if required)
* kube-proxy (if required)

---

## Upgrade kubectl and kubelet

```bash
sudo apt-mark unhold kubectl kubelet

sudo apt-get install -y \
kubectl=1.36.2-2.1 \
kubelet=1.36.2-2.1

sudo apt-mark hold kubectl kubelet
```

Restart kubelet:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Verify:

```bash
kubectl version --client
kubelet --version
```

---

# Step 3: Upgrade Worker Node 1

## Drain Worker Node

Run from master:

```bash
kubectl drain kworker1 \
--ignore-daemonsets \
--delete-emptydir-data
```

Purpose:

* Evicts workloads from the node.
* Prevents new workloads from being scheduled.
* Minimizes application downtime.

---

## Update Repository on Worker

Edit:

```bash
sudo vi /etc/apt/sources.list.d/kubernetes.list
```

Update repository from v1.35 to v1.36.

Refresh packages:

```bash
sudo apt update
```

---

## Upgrade kubeadm

```bash
sudo apt-mark unhold kubeadm

sudo apt-get install -y kubeadm=1.36.2-2.1

sudo apt-mark hold kubeadm
```

Verify:

```bash
kubeadm version
```

---

## Upgrade Node Configuration

```bash
sudo kubeadm upgrade node
```

This updates node-specific Kubernetes configuration.

---

## Upgrade kubelet

```bash
sudo apt-mark unhold kubelet

sudo apt-get install -y kubelet=1.36.2-2.1

sudo apt-mark hold kubelet
```

Restart kubelet:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Verify:

```bash
kubelet --version
```

---

## Re-enable Scheduling

Run from master:

```bash
kubectl uncordon kworker1
```

The node becomes available for scheduling workloads again.

---

# Step 4: Upgrade Worker Node 2

Repeat the same procedure used for Worker Node 1:

1. Drain node
2. Update repository
3. Upgrade kubeadm
4. Run kubeadm upgrade node
5. Upgrade kubelet
6. Restart kubelet
7. Uncordon node

---

# Step 5: Verify Cluster Upgrade

Check node versions:

```bash
kubectl get nodes
```

Expected Output:

```bash
NAME       STATUS   ROLES           VERSION
kmaster    Ready    control-plane   v1.36.2
kworker1   Ready    <none>          v1.36.2
kworker2   Ready    <none>          v1.36.2
```

Check cluster workloads:

```bash
kubectl get pods -A
```

Verify cluster information:

```bash
kubectl cluster-info
```

---

# Upgrade Flow Summary

```text
Master Node
│
├── Update Repository
├── Upgrade kubeadm
├── kubeadm upgrade plan
├── kubeadm upgrade apply
├── Upgrade kubectl
└── Upgrade kubelet

Worker Node
│
├── Drain Node
├── Update Repository
├── Upgrade kubeadm
├── kubeadm upgrade node
├── Upgrade kubelet
└── Uncordon Node
```
