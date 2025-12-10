# Kubernetes Services — Short Detailed Notes

## Why Services Exist
Pods are **ephemeral**:
- Pod IPs change on restart
- Pods scale up/down
- Pods can be recreated anytime

You **cannot rely on Pod IPs**.  
Services provide a **stable endpoint**.

---

## What is a Kubernetes Service?
A Service is an abstraction that provides:
- Stable virtual IP (ClusterIP)
- Stable DNS name
- Load balancing across Pods
- Traffic routing via kube-proxy
- Access inside or outside the cluster

Service = stable entry point to dynamic Pods.

---

## How a Service Works (Internals)
1. Service is created with a label selector
2. Matching Pods are discovered
3. kube-proxy programs rules using:
   - iptables
   - or IPVS
4. Service gets a ClusterIP
5. Traffic to ClusterIP is forwarded to Pods

Pods can change, Service stays the same.

---

## Types of Kubernetes Services

| Type | Purpose | Accessible From |
|-----|--------|----------------|
| ClusterIP | Internal access | Inside cluster |
| NodePort | Expose via node IP | Outside cluster |
| LoadBalancer | Cloud LB exposure | Internet / VPC |

---

## ClusterIP Service (Default)
Used for **internal communication only**.

Use cases:
- Microservice-to-microservice calls
- Internal backends
- Databases
- Frontend → backend traffic

### ClusterIP Example
```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8080

Access inside cluster:

curl http://backend-svc
curl http://backend-svc.default.svc.cluster.local

NodePort Service

Exposes service on every node IP using a static port.

- Port range: 30000–32767
- Any node IP works

Traffic flow:

```
Client → NodeIP:NodePort → Service → Pod
```

### NodePort Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-nodeport
spec:
  type: NodePort
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 32080
```

Access:

```
http://<NodeIP>:32080
```

---

### NodePort Limitations

- Exposed on all nodes
- High port numbers
- No advanced routing
- Not ideal for production internet traffic

---

## LoadBalancer Service (Cloud)

Creates a cloud provider load balancer.

Supported on:

- AWS
- GCP
- Azure
- DigitalOcean

Traffic flow:

```
Internet → Cloud LB → NodePort → Service → Pod
```

Internally still uses NodePort.

---

### LoadBalancer Example

apiVersion: v1
kind: Service
metadata:
  name: backend-lb
spec:
  type: LoadBalancer
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8080

Check:

kubectl get svc backend-lb

Access:

http://<EXTERNAL-IP>

Headless Services (Selectorless)

Disable ClusterIP:

```yaml
clusterIP: None
```

Used for:

- StatefulSets
- Databases
- DNS-based discovery
- Direct Pod access

No load balancing, DNS returns Pod IPs.

---

## Multi-Port Services

A Service can expose multiple ports.

```yaml
ports:
- name: http
  port: 80
  targetPort: 8080
- name: https
  port: 443
  targetPort: 8443
```

---

## Service DNS Format

Every Service gets DNS:

```
<service>.<namespace>.svc.cluster.local
```

Example:

```
redis.master.svc.cluster.local
```

---

## ExternalName Service

Maps a Service to an external DNS name.

Use case:

- External databases
- External APIs

Example:

```yaml
apiVersion: v1
kind: Service
spec:
  type: ExternalName
  externalName: database.company.com
```

No selector, no Pods involved.

---

## Which Service Type to Use?
Requirement	Service Type
Internal microservices	ClusterIP
Local / bare-metal access	NodePort
Production public access	LoadBalancer
Stateful apps / DBs	Headless
External DB	ExternalName
Key Takeaways

- Pods are unstable, Services are stable
- Services use labels to find Pods
- `kube-proxy` handles routing
- ClusterIP is default
- LoadBalancer is cloud-native
- Headless skips load balancing