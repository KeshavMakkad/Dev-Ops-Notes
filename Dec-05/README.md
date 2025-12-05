# Kubernetes Workloads — Pod, ReplicaSet, Deployment

## Pod (Basic Workload Unit)
A Pod is the **smallest deployable unit** in Kubernetes.

Key points:
- Runs one or more containers (usually one)
- Containers share network and storage
- Pod gets a single IP address
- Pod is **not self-healing**
- Pods are **ephemeral**

If:
- Pod crashes → it’s gone
- Node dies → its Pods disappear
- Standalone Pods are NOT recreated automatically

That’s why higher-level controllers exist.

### Pod YAML Example
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-pod
spec:
  containers:
  - name: app
    image: nginx
```

---

## ReplicaSet (Keeps Pod Count Constant)

A ReplicaSet (RS) ensures:

    “I always want X Pods running.”

Responsibilities:

- Creates Pods if count is low
- Deletes Pods if count is high
- Replaces failed Pods

Limitations:

- No rolling updates
- No rollback support
- No advanced rollout strategies

ReplicaSets are usually not created directly.
### ReplicaSet YAML Example

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: simple-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
      - name: app
        image: nginx
```

---

## Deployment (The Master Controller)

A Deployment is the recommended way to run stateless apps.

It manages ReplicaSets for you.

Responsibilities:

- Creates and owns ReplicaSets
- Handles rolling updates
- Supports rollback
- Pause and resume deployments
- Self-healing via ReplicaSets
- Declarative application updates

Deployment = production-grade controller.
### Basic Deployment Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: app
        image: nginx:1.27
        ports:
        - containerPort: 80
```

What this ensures:

- 3 Pods always exist
- Image updates create new ReplicaSets
- Old ReplicaSets are kept for rollback

---

## Deployment Workflow (Internal)
Step 1 — API Server

    YAML hits kube-apiserver

    Validates schema, RBAC, admission

    Stored in etcd as Deployment object

Step 2 — Deployment Controller

    Runs in kube-controller-manager

    Checks existing ReplicaSets

    Creates a new ReplicaSet if template changes

Step 3 — ReplicaSet Controller

    Ensures correct number of Pods

    Recreates Pods on failure

Step 4 — Scheduler

    Assigns Pods to nodes

    Uses CPU, memory, affinity, taints

Step 5 — Kubelet

    Pulls image

    Creates Pod sandbox

    Starts containers

Deployment Rollout Strategies
RollingUpdate (Default)

    Gradual replacement

    Zero or low downtime

    Controlled by:

        maxUnavailable

        maxSurge

Recreate

    Deletes all old Pods first

    Then creates new Pods

    Used when two versions can’t run together

How Data Is Stored in etcd (Important)

Everything is stored in etcd as key-value data.

### Deployment

```
/registry/deployments/<ns>/<name>
```

Stores:

- Deployment spec
- Replica count
- Update strategy
- Pod template
- Revision number

    Status (availableReplicas, updatedReplicas)

ReplicaSet

/registry/replicasets/<ns>/<rs-name>

Stores:

    Desired replicas

    Template hash

    OwnerReference → Deployment

Pods

/registry/pods/<ns>/<pod-name>

Stores:

    Pod spec

    nodeName

    Pod status

    Restart counts

Rollouts & Rollbacks (Internals)

- Every update creates a new ReplicaSet
- Each RS has a revision number:

```
deployment.kubernetes.io/revision: "3"
```

Rollback:

- Deployment points to older ReplicaSet
- Old RS scaled up, new RS scaled down

---

## Self-Healing (Core Kubernetes Idea)

Controllers constantly compare:

- Desired state (from etcd)
- Actual state (from kubelets)

Mismatch → automatic fix.

Example:

- Desired replicas = 3
- Actual replicas = 2
- New Pod created immediately

---

## Updating a Deployment

kubectl set image deployment/webapp app=nginx:1.28

What happens:

    New template hash

    New ReplicaSet

    Old RS scaled down

    New Pods created gradually

Check:

kubectl rollout status deployment/webapp
kubectl rollout history deployment/webapp
kubectl rollout undo deployment/webapp

Pause & Resume Rollout

kubectl rollout pause deployment/webapp
kubectl rollout resume deployment/webapp

Useful for:

    Canary testing

    Debugging production rollouts

Scaling a Deployment

kubectl scale deployment webapp --replicas=10

Effect:

    Deployment spec updated

    ReplicaSet creates extra Pods

Deleting a Deployment

```bash
kubectl delete deployment webapp
```

Triggers:

- ReplicaSet deletion
- Pod deletion
- All objects removed from etcd