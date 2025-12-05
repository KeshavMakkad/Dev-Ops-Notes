# Kubernetes Pods — Short Deep-Dive Notes

## 1. Pod (One-liner)
A Pod is the **smallest deployable unit in Kubernetes**: one or more co-scheduled containers that share **network, IPC, and volumes**, created via the API server, stored in etcd, scheduled to a node, and executed by the kubelet.

---

## 2. Control Plane vs Data Plane (Roles)

### Control Plane
- **kube-apiserver**: entry point; authn/authz; admission; REST; persists to etcd
- **etcd**: strongly consistent key-value store; source of truth
- **kube-scheduler**: assigns Pods to nodes
- **kube-controller-manager**: reconciliation loops (ReplicaSet, Deployment, Node, Job, etc.)
- **cloud-controller-manager**: cloud integrations (LBs, routes, disks)

### Data Plane
- **kubelet**: node agent; runs Pods; updates status
- **Container runtime**: pulls images; creates containers
- **kube-proxy**: service routing (iptables/ipvs)
- **CNI**: pod networking
- **CSI**: volume attach & mount

---

## 3. Pod Object Basics (Stored in etcd)

- Pod = one or more containers
- Containers are **co-located** and **co-scheduled**
- Stored as API object:

```
/registry/pods/<namespace>/<podName>
```


Important fields:
- `metadata.uid`, `resourceVersion`, `creationTimestamp`
- `spec`: containers, initContainers, volumes, nodeName, affinity, tolerations
- `status`: phase, conditions, containerStatuses (written by kubelet)

`resourceVersion` enables watches + optimistic concurrency.

---

## 4. Pod Creation Flow (Short Sequence)

1. `kubectl apply` → API Server
2. AuthN / AuthZ
3. Mutating → Validating admission
4. Pod written to etcd
5. Scheduler sees unscheduled Pod
6. Scheduler selects node
7. Binding written (spec.nodeName)
8. Kubelet sees assignment
9. Kubelet creates Pod (CRI + CNI + CSI)
10. Kubelet updates PodStatus
11. Services/endpoints updated
12. Pod becomes Ready

---

## 5. Detailed Responsibilities (Condensed)

### API Server
- Validates request
- Runs admission webhooks
- Writes to etcd
- Emits watch events

### Scheduler
- Filters nodes (resources, taints, affinity)
- Scores nodes
- Writes binding
- Handles priority & preemption

### Kubelet
- Watches assigned Pods
- Creates sandbox (pause container)
- Calls CNI for IP
- Pulls images
- Starts containers
- Updates status continuously

---

## 6. Admission Controllers (Critical)
- **Mutating**: inject sidecars, defaults, secrets
- **Validating**: enforce security & policy
- Object stored in etcd **may differ from user YAML**

Failure here → Pod never created.

---

## 7. etcd Behavior (Important)

- Each change = new revision
- Typical lifecycle:

```
Create Pod → rv=10
Bind node → rv=12
Status update → rv=14
```


- Watches emit ADDED / MODIFIED / DELETED
- Writes use optimistic locking (`resourceVersion`)
- Backups are mandatory in production

---

## 8. Networking & Storage

### Networking
- CNI allocates Pod IP
- kube-proxy maps Service → Pod IPs
- Pod added to endpoints **only after readiness probe passes**

### Storage
- CSI creates volumes
- Attach/detach handled before Pod runs
- Pod may stay `ContainerCreating` until volumes ready

---

## 9. Pod Lifecycle Hooks

- **Init containers**: run sequentially before app containers
- **Readiness probe**: controls traffic
- **Liveness probe**: restarts container
- **PreStop hook**: runs before termination
- **Graceful shutdown**: SIGTERM → wait → SIGKILL

---

## 10. Pod Phases & Conditions

### Phases
- Pending
- Running
- Succeeded
- Failed
- Unknown

### Conditions
- PodScheduled
- Initialized
- Ready
- Unschedulable

Stored in PodStatus in etcd.

---

## 11. Concurrency & Safety
- `resourceVersion` prevents race conditions
- `status` subresource avoids spec/status conflicts
- Leader election via Lease objects
- Admission webhooks block invalid state early

---

## 12. Common Failures & Symptoms

- Auth failure → 401 / 403
- Admission failure → webhook error
- Scheduling failure → Pod Pending
- ImagePullBackOff → bad image / creds
- CNI failure → stuck in ContainerCreating
- Volume issue → attach/mount errors
- CrashLoopBackOff → app or probe issue

---

## 13. Debugging Essentials

```bash
kubectl describe pod <pod>
kubectl get pods -o wide
kubectl get events --sort-by=.lastTimestamp
kubectl logs <pod> -c <container>
kubectl get endpoints <svc>
kubectl get nodes -o wide

14. Best Practices

    Don’t create raw Pods (use Deployments)

    Always set resource requests/limits

    Use readiness + liveness probes

    Use affinity & tolerations wisely

    Use PodDisruptionBudgets

    Avoid privileged Pods unless required