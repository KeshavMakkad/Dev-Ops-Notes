# ReplicaSet — Deep Technical Notes (Short)

## 1. What is a ReplicaSet?
A ReplicaSet (RS) is a **Kubernetes controller** that ensures a specified number of **Pod replicas**
are always running.

Core idea:
- Desired state: `spec.replicas`
- Current state: Pods matching selector
- If mismatch → reconcile

ReplicaSet **creates, deletes, and replaces Pods**, but never runs containers itself.

---

## 2. ReplicaSet YAML (Minimal Example)

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:latest
```

- `selector` decides which Pods belong to RS
- `template` is used to create Pods
- Selector must match template labels

---

## 3. Control Plane Flow (High Level)

1. `kubectl apply` → API Server
2. API Server validates & stores RS in etcd
3. ReplicaSet controller notices new RS
4. Controller creates missing Pods
5. Scheduler assigns Pods to nodes
6. Kubelet runs Pods on nodes
7. RS keeps reconciling forever

---

## 4. API Server & etcd (ReplicaSet Creation)

API endpoint:

```
POST /apis/apps/v1/replicasets
```

etcd entry created:

```
/registry/replicasets/<ns>/nginx-rs
```

Stored data:

- `spec.replicas = 3`
- label selector
- Pod template

At this point:

- No Pods exist yet

---

## 5. ReplicaSet Controller Logic

Runs inside `kube-controller-manager`.

Loop:

1. List Pods matching selector
2. Compare count with `spec.replicas`
3. If fewer → create Pods
4. If more → delete Pods

On creation:

```
POST /api/v1/namespaces/<ns>/pods
```

Each Pod:

    Uses RS template

    Has ownerReferences → ReplicaSet

## 6. Pods in etcd (After Creation)

Example keys:

```
/registry/pods/default/web-abc12
/registry/pods/default/web-def34
/registry/pods/default/web-ghi56
```

Initial state:

- `status.phase = Pending`
- `spec.nodeName = ""`
- `ownerReferences = nginx-rs`

---

---

## 7. Scheduler Role

Scheduler watches for:

- Pods with empty `spec.nodeName`

For each Pod:

- Filters nodes
- Scores nodes
- Picks best node
- Writes binding

Result:

- `spec.nodeName = nodeX`
- Stored back in etcd

---

## 8. Kubelet Role (Data Plane)

Kubelet on assigned node:

- Pulls image
- Creates container (via CRI)
- Starts container
- Updates Pod status

Status update:

- `status.phase = Running`
- Written to etcd via API Server

---

## 9. Continuous Reconciliation Loop

ReplicaSet controller never stops watching.

Normal case:

- Desired = 3
- Current = 3
- Action = none

Mismatch → action immediately.

---

## 10. Failure Scenarios & RS Behavior
Pod Crashes

    Kubelet updates Pod status

    RS sees fewer running Pods

    RS creates a replacement Pod

Node Dies

    Node marked NotReady

    Pods become Unknown

    RS deletes them

    RS creates new Pods on healthy nodes

Pod Manually Deleted

    RS detects count drop

    RS creates a new Pod

11. Deleting the ReplicaSet

Command:

```bash
kubectl delete rs nginx-rs
```

Flow:

- RS marked for deletion
- RS controller deletes owned Pods
- Pod entries removed from etcd
- RS entry removed from etcd

---

## 12. etcd View (Simplified)

/registry
├── replicasets
│   └── default/nginx-rs
│       ├── spec.replicas: 3
│       └── selector: app=web
│
├── pods
│   └── default
│       ├── web-abc12 (Running)
│       ├── web-def34 (Running)
│       └── web-ghi56 (Running)
│
└── nodes
    ├── node1
    ├── node2
    └── node3

13. Component Responsibilities (Quick)

- `kubectl`: sends RS spec
- API Server: validates, persists
- `etcd`: stores desired + actual state
- ReplicaSet Controller: reconciles Pod count
- Scheduler: assigns nodes
- Kubelet: runs Pods
- Container Runtime: runs containers

---

## 14. Key Takeaways

- ReplicaSet manages count, not rollout
- It works via label selectors
- Pods are owned via `ownerReferences`
- RS is purely a controller
- RS never talks to nodes directly
- Self-healing is automatic