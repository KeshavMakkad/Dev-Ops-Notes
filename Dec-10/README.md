# Kubernetes Networking Model — Super Short Notes

## 1. Kubernetes Basics
- **API Server**: single entry point, REST API, backed by etcd
- **Controllers**: watch desired vs actual state, reconcile
- **Pods**: smallest unit, share IP + network namespace
- **Nodes**: workers running kubelet, kube-proxy, container runtime

---

## 2. Kubernetes Networking Rules (Very Important)
Kubernetes enforces:
- Pod ↔ Pod communication **without NAT**
- Node ↔ Pod communication **without NAT**
- Pod IP is same inside & outside the Pod

Kubernetes must handle:
- Container → Container
- Pod → Pod
- Pod → Service
- Internet → Service

---

## 3. Container-to-Container (Inside Pod)
- Containers share **same network namespace**
- Same IP, same ports, same loopback
- Communicate via `localhost`

---

## 4. Pod-to-Pod Networking

### Same Node
- Pod gets a **veth pair**
- Pod eth0 ↔ veth ↔ Linux bridge
- Bridge uses ARP to forward traffic

### Different Nodes
- Each node has a **Pod CIDR**
- Traffic routed via node network (no NAT)
- Destination node routes packet to Pod veth

CNI decides routing method:
- AWS VPC CNI → real VPC IPs
- Calico / Flannel → overlay or BGP

---

## 5. Pod-to-Service (ClusterIP)
Pods change IPs → Service gives stability.

Service provides:
- Stable virtual IP
- Load balancing
- DNS name

### Traffic Routing
- **iptables**: DNAT to backend Pod
- **IPVS**: kernel load balancer (faster, scalable)

---

## 6. DNS (CoreDNS)
- Every Service gets DNS:

service.namespace.svc.cluster.local

- CoreDNS runs as Pods inside cluster

---

## 7. Pod → Internet (Egress)
Problem:
- Internet doesn’t know Pod IPs

Solution:
- SNAT Pod IP → Node IP
- Internet replies to Node
- Node routes back to Pod

---

## 8. Internet → Pods (Ingress)

### Option 1: LoadBalancer Service (L4)
- Cloud LB created (AWS/GCP/Azure)
- Traffic → NodePort → Service → Pods
- TCP/UDP only

### Option 2: Ingress Controller (L7)
Examples:
- NGINX
- ALB Ingress
- Traefik
- Istio Gateway

Supports:
- Host-based routing
- Path-based routing
- TLS termination

Ingress → Service → Pods

---

## 9. One-Page Mental Model

| Layer | What Happens |
|-----|-------------|
| Container → Container | Same namespace, localhost |
| Pod → Pod (same node) | veth → bridge |
| Pod → Pod (cross node) | Routed via Pod CIDR |
| Pod → Service | iptables / IPVS DNAT |
| DNS | CoreDNS |
| Egress | SNAT Pod → Node |
| Ingress | LB or Ingress Controller |