# Manual Kubernetes Cluster Setup with kubeadm (AWS EC2)

> Building a real 2-node Kubernetes cluster from scratch on AWS EC2 — no Minikube, no managed EKS. Every component installed and configured manually to understand what's actually happening under the hood.

---

## Why This Project

Minikube and managed Kubernetes (EKS/GKE) hide all the setup complexity behind one command. This project rebuilds a cluster manually to understand:

- What a container runtime actually does
- Why Kubernetes needs specific Linux kernel settings
- How master and worker nodes actually discover and trust each other
- What `kubeadm init` does internally
- How pod networking (CNI) really works
- How to debug real cluster failures (not just follow a tutorial)

---

## Architecture

```
AWS EC2 (same VPC, same Security Group)
│
├── k8s-master   (t3.small, Ubuntu 24.04)
│   ├── Private IP: 10.0.8.159
│   ├── kube-apiserver
│   ├── kube-scheduler
│   ├── kube-controller-manager
│   ├── etcd
│   └── kubelet
│
└── k8s-worker1  (t3.small, Ubuntu 24.04)
    ├── Private IP: 10.0.5.122
    ├── kubelet
    ├── kube-proxy
    └── (runs application pods)
```

---

## Prerequisites

- 2x AWS EC2 instances (Ubuntu 24.04 LTS, `t3.small` minimum)
- Both instances in the same VPC and Security Group
- Security group allows:
  - SSH (22) from your IP
  - All traffic between instances in the same security group
  - Port 6443 (API server) between instances
  - NodePort range 30000-32767 open

---

## Step 1 — Rename Hosts

On master:
```bash
sudo hostnamectl set-hostname k8s-master
```

On worker:
```bash
sudo hostnamectl set-hostname k8s-worker1
```

Refresh shell on both:
```bash
exec bash
```

**Why:** Clear node identification in `kubectl get nodes` output instead of random IP-based hostnames.

---

## Step 2 — Disable Swap (Run on BOTH nodes)

```bash
sudo swapoff -a
```

Check `/etc/fstab` for any swap entries and comment them out manually if present:

```bash
sudo nano /etc/fstab
```

Verify:
```bash
free -h
```

**Why:** Kubernetes scheduler calculates pod resource allocation based on real available memory. Swap can mask true memory pressure and cause `kubeadm init` to fail pre-flight checks entirely.

---

## Step 3 — Load Required Kernel Modules (Run on BOTH nodes)

```bash
sudo nano /etc/modules-load.d/k8s.conf
```

Add:
```
overlay
br_netfilter
```

Load them immediately:
```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Verify:
```bash
lsmod | grep overlay
lsmod | grep br_netfilter
```

**Why:**
- `overlay` — required for container filesystem layering (how container images stack layers)
- `br_netfilter` — required so the bridge network traffic between pods is visible to iptables; without it, pod-to-pod networking across nodes silently fails

---

## Step 4 — Configure Sysctl Networking Params (Run on BOTH nodes)

```bash
sudo nano /etc/sysctl.d/k8s.conf
```

Add:
```
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
```

Apply:
```bash
sudo sysctl --system
```

**Why:**
- First two lines let iptables actually filter/route bridge network traffic (Kubernetes Services rely entirely on iptables rules written by kube-proxy)
- `ip_forward = 1` allows the node to forward packets between network interfaces — required since every node routes traffic for pods it isn't even running

---

## Step 5 — Install and Configure containerd (Run on BOTH nodes)

```bash
sudo apt update
sudo apt install -y containerd
```

Generate default config:
```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
```

Edit the config:
```bash
sudo nano /etc/containerd/config.toml
```

Find and change:
```
SystemdCgroup = false
```
to:
```
SystemdCgroup = true
```

Restart and enable:
```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd
```

**Why:** containerd is the actual container runtime — it pulls images and runs containers. Kubernetes (kubelet) only *decides* what should run; containerd is what *executes* it. `SystemdCgroup = true` is required because kubelet manages resource limits via systemd, and a mismatch here causes kubelet to fail or behave unpredictably.

---

## Step 6 — Install kubeadm, kubelet, kubectl (Run on BOTH nodes)

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

`apt-mark hold` prevents accidental version upgrades that could silently break the cluster.

Verify on both nodes:
```bash
kubeadm version
kubelet --version
kubectl version --client
```

Both nodes confirmed on **Kubernetes v1.30.14**.

---

## Step 7 — Initialize the Control Plane (MASTER ONLY)

Get master's private IP:
```bash
hostname -I
```

Initialize:
```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=10.0.8.159
```

**Flag explanations:**
- `--pod-network-cidr=10.244.0.0/16` — reserves an IP range specifically for pod-to-pod networking, matching what the Flannel CNI plugin expects
- `--apiserver-advertise-address` — explicitly tells the API server which IP other nodes should use to reach it (important on multi-NIC machines like EC2)

**What kubeadm init does internally:**
1. Runs pre-flight checks (swap, ports, containerd status)
2. Generates TLS certificates for secure cluster communication
3. Creates kubeconfig files for API server access
4. Starts control plane components as static pods: `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `etcd`
5. Starts kubelet on the master itself
6. Generates a join token for worker nodes

**Output included a join command** (token valid 24 hours):
```bash
kubeadm join 10.0.8.159:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

---

## Step 8 — Configure kubectl Access (MASTER ONLY)

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**Why:** `admin.conf` contains the certificates and API server address generated during init. Copying it to `~/.kube/config` is what gives `kubectl` permission and connection details to talk to the cluster.

Verify:
```bash
kubectl get nodes
```

Result at this stage: `k8s-master` shows `NotReady` — expected, because no pod network plugin is installed yet.

---

## Step 9 — Install Flannel CNI Plugin (MASTER ONLY)

**What Flannel does:** Creates a virtual overlay network so every pod gets a real IP address and pods can communicate across different nodes, even though they're on physically separate machines.

First attempt (failed):
```bash
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
```

**Issue hit:** Flannel pod stuck in `Init:RunContainerError`:
```
exec: "/opt/bin/install-conf": stat /opt/bin/install-conf: no such file or directory
```

This was caused by pulling from the unstable `master` branch manifest URL.

**Fix — use a pinned stable release instead:**
```bash
kubectl delete -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

Verify:
```bash
kubectl get pods -n kube-flannel
kubectl get nodes
```

Result: Flannel pod `Running`, master node status changed to `Ready`.

---

## Step 10 — Join the Worker Node (WORKER ONLY)

Run the exact join command generated during `kubeadm init`:

```bash
sudo kubeadm join 10.0.8.159:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

> Note: this must be run on the **worker**, not the master. Running it on a node that already has a control plane initialized produces preflight errors (`port already in use`, `file already exists`, etc).

Worker output confirmed:
```
This node has joined the cluster
```

A `kubectl get nodes` error on the worker itself is expected — kubectl is not configured there. Verification happens from the master.

---

## Step 11 — Verify Full Cluster (MASTER)

```bash
kubectl get nodes
```

**Result:**
```
NAME          STATUS   ROLES           AGE     VERSION
k8s-master    Ready    control-plane   3h18m   v1.30.14
k8s-worker1   Ready    <none>          37s     v1.30.14
```

**2-node Kubernetes cluster fully operational.**

---

## Why the Join Token Expires in 24 Hours

The join token acts as a temporary credential allowing any machine that has it to join the cluster as a trusted node. A short expiry limits the security risk if the token is ever leaked or exposed in logs.

In production, this manual token-passing step is automated:
- **Managed Kubernetes (EKS/GKE)** — cloud provider handles node joining entirely; no manual tokens
- **Infrastructure as Code (Terraform)** — generates a fresh token and passes it to new nodes automatically at creation time
- **Manual regeneration** — `kubeadm token create --print-join-command` generates a new token anytime it's needed

---

## Key Concepts Reinforced

| Concept | What It Means |
|---------|---------------|
| **containerd** | The actual runtime that pulls images and runs containers; Kubernetes only orchestrates, containerd executes |
| **CNI plugin (Flannel)** | Creates the virtual network so pods get IPs and can reach each other across nodes |
| **kubeadm init** | Bootstraps the control plane: generates certs, starts API server/etcd/scheduler/controller-manager, produces the join token |
| **kubeadm join** | Securely registers a new node into an existing cluster using the token and CA cert hash |
| **iptables** | Linux's packet filtering/routing system; kube-proxy writes rules into it to route Service traffic to the correct pod |
| **SystemdCgroup** | Must match between containerd and kubelet, or resource limit management breaks |
| **NotReady status** | Means kubelet is running but the node isn't fully functional — almost always means CNI/pod networking isn't installed yet |

---

## Issues Encountered & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| Node stuck `NotReady` after init | No CNI plugin installed yet | Expected — install Flannel |
| Flannel `Init:RunContainerError` | Pulled unstable `master` branch manifest | Used pinned `releases/latest` manifest instead |
| `kubeadm join` preflight errors | Ran join command on master (already initialized) instead of worker | Re-ran on actual worker node |
| `kubectl get nodes` connection refused on worker | kubectl not configured on worker — expected | Run kubectl commands from master only |

---

## Cost Management

```bash
# Stop instances when not actively working (saves compute cost)
aws ec2 stop-instances --instance-ids <master-id> <worker-id>

# Resume later
aws ec2 start-instances --instance-ids <master-id> <worker-id>
```

**Note:** Private IPs typically remain stable across stop/start within the same VPC, so the cluster configuration (which references the private IP) continues to work. Public IPs change on every restart unless an Elastic IP is attached — only relevant for SSH access, not internal cluster communication.

Estimated cost: ~$15-20/month for 2x `t3.small` instances running continuously; near-zero when stopped (only EBS storage cost remains, ~$2/month).

---

## What's Next

- [ ] Untaint master node to allow scheduling pods there (useful with only 1 worker)
- [ ] Install ArgoCD on this cluster
- [ ] Deploy portfolio application via GitOps pipeline
- [ ] Add a 2nd worker node for better pod distribution
- [ ] Explore MetalLB for LoadBalancer support on bare-metal/EC2 setup

---

*Built by Sharath Chandra C | Cloud & Infrastructure Engineer*
*Cluster built manually on AWS EC2 using kubeadm — June 2026*
