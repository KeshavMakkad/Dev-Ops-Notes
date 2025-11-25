# Kubernetes (K8s) – Introduction & Architecture

## What is Kubernetes?
Kubernetes is an open-source **container orchestration platform**.  
It manages containers at scale and automates infrastructure operations.

Kubernetes is responsible for:
- Deploying containers
- Scaling applications
- Self-healing failed components
- Networking containers
- Managing storage
- Rolling updates and rollbacks

Think of Kubernetes as an **OS for your data center**.

---

## Why Kubernetes?
Docker runs containers.  
Kubernetes manages **many containers across many machines**.

Problems Kubernetes solves:
- Container crashes
- Manual scaling
- Load balancing
- Node failures
- Rolling updates
- Infrastructure automation

Kubernetes uses **declarative state**:
You tell it *what you want*, not *how to do it*.

---

## Kubernetes Architecture (High Level)

Kubernetes follows a **master–worker** model.

- **Control Plane** → Brain
- **Worker Nodes** → Muscle

```text
Control Plane  →  Schedules & manages
Worker Nodes   →  Run actual applications
x```

---

## Control Plane Components
kube-apiserver

The front door of Kubernetes.

Responsibilities:

    Handles all kubectl requests

    Validates and authenticates requests

    Exposes REST APIs

    Stores data in etcd

Notes:

    Stateless

    Can run multiple replicas

etcd

The source of truth for the cluster.

Stores:

- Desired state
- Cluster configuration
- Pod definitions
- Secrets (encrypted)
- Node status

If etcd is lost, the cluster is lost.
Backups are critical.

---

### kube-scheduler

Decides where pods run.

Checks:

- CPU and memory availability
- Node health
- Taints and tolerations
- Affinity rules
- Pod priority

Chooses the best node for each pod.

---

### kube-controller-manager

Runs control loops to match desired state with actual state.

Key controllers:

    Node controller

    Deployment controller

    ReplicaSet controller

    Job controller

    Volume controller

Logic:

desired ≠ actual → take action

cloud-controller-manager

Used in cloud environments only.

Integrates Kubernetes with cloud providers.

Manages:

    Load balancers

    Cloud routing

    Cloud disks

    Node lifecycle

Examples:

    AWS ELB

    Azure Load Balancer

    GCP networking

Worker Node Components

### kubelet

The node agent.

Responsibilities:

- Talks to API server
- Starts and stops containers
- Monitors pod health
- Pulls images
- Mounts volumes

kubelet ensures pods run as defined.

---

### kube-proxy

Handles cluster networking.

Responsibilities:

- Service-to-pod routing
- Load balancing traffic
- Maintains iptables / ipvs rules

Ensures Services work even when pods change.

---

### Container Runtime

Runs the containers.

Common runtimes:

    containerd

    CRI-O

    Docker (runtime deprecated)

Responsibilities:

    Pull images

    Create containers

    Manage namespaces and cgroups

Additional Kubernetes Components
CNI (Networking)

Handles pod networking.

Responsibilities:

    Assign IPs to pods

    Setup routes

    Enable pod-to-pod communication

Popular CNIs:

    Calico

    Flannel

    Cilium

    Weave

    AWS VPC CNI

CSI (Storage)

Handles persistent storage.

Responsibilities:

    Provision volumes dynamically

    Attach and mount storage

Examples:

    AWS EBS

    Azure Disk

    GCP Persistent Disk

    NFS

    Ceph

Kubernetes Request Flow (Example)

Command:

kubectl apply -f deployment.yaml

Flow:

    kubectl → API Server

    API server stores desired state in etcd

    Scheduler selects a node

    kubelet creates containers

    CNI sets up networking

    kube-proxy updates service routing

    Controllers ensure correct replicas

Everything is automated.
Key Takeaways

- Kubernetes orchestrates containers
- Control plane manages state
- Worker nodes run workloads
- etcd is critical
- kubelet runs pods
- kube-proxy handles networking
- Declarative, self-healing system
- Designed for scale and reliability