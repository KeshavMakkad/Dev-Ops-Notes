# Docker Networking — Short Notes (Complete Overview)

## Basics of Networking

### IP Address
A unique routable address used to identify a device on a network.  
Applications use IPs to communicate over the network.

---

### Network Interface Card (NIC)
Hardware that connects a system to a network.

Responsibilities:
- Converts data to electrical signals
- Adds MAC addresses to frames
- Sends and receives Ethernet frames

Everything (VMs, containers, browsers) ultimately uses the NIC.

---

### Ethernet Cable
Physical medium for network communication.

Common types:
- Cat5e → 1 Gbps
- Cat6 → 10 Gbps (short distance)
- Cat6a → 10 Gbps (longer distance)

Carries electrical signals representing bits.

---

### Network Switch
A Layer-2 device for local networks.

What it does:
- Forwards frames using MAC addresses
- Maintains MAC address table
- Reduces collisions

Switches send traffic only to the correct port.

---

### ARP (Address Resolution Protocol)
Maps IP address → MAC address.

Why needed:
- Apps use IPs
- NICs understand MACs

Process:
- Broadcast ARP request
- Target replies with MAC
- Entry stored in ARP cache

---

### Gateway
A router used to send traffic outside the local subnet.

If destination IP is outside subnet:
- Packet is sent to default gateway
- Gateway routes it further

---

### NAT (SNAT & DNAT)

#### SNAT / MASQUERADE
Changes source IP of outgoing packets.

Use case:
- Private IP → Internet access

#### DNAT
Changes destination IP of incoming packets.

Use case:
- Port forwarding
- Load balancing

---

### Subnetting
Splitting a large network into smaller networks.

Why:
- Better security
- Reduced broadcasts
- Efficient IP usage

CIDR examples:
- /24 → 256 IPs
- /26 → 64 IPs

---

## Docker Networking Fundamentals

Docker networking is built on Linux primitives:
- Network namespaces
- veth pairs
- Linux bridges
- iptables / NAT
- Overlay networks

---

## Network Namespace
Each container runs inside its own network namespace.

Provides:
- Its own network interface
- Its own routing table
- Its own firewall rules

Containers believe they have their own network stack.

---

## veth Pairs
A virtual Ethernet cable with two ends.

- One end inside container (eth0)
- Other end on Docker bridge

Used to connect containers to networks.

---

## Docker Bridge Network (docker0)
Default Docker network created on install.

Features:
- Acts like a virtual switch
- Containers get private IPs
- Containers can talk internally
- NAT allows internet access

Subnet example:
- 172.17.0.0/16

---

## Docker Network Types

### Bridge
Default for local containers.

- Container-to-container communication
- Internal DNS on custom bridges

---

### Host
Container shares host network stack.

- No isolation
- Best performance
- No port mapping needed

---

### None
No networking at all.

- Full isolation
- Used for secure or batch jobs

---

### Overlay
Used for multi-host container communication.

- Works with Docker Swarm
- Uses VXLAN tunneling

---

### Macvlan
Containers get real MAC addresses.

- Appear as real machines on LAN
- Useful for legacy or broadcast-based apps

---

## Custom Bridge vs Default Bridge

Default bridge:
- No DNS by container name
- Requires IPs or links

Custom bridge:
- Built-in DNS
- Better isolation
- Recommended for multi-container apps

---

## Container Internet Access (NAT)
Docker configures iptables automatically.

Flow:
Container → docker0 → host NIC → Internet

Docker uses SNAT (MASQUERADE) for outbound traffic.

---

## Port Mapping (-p)
Maps host port to container port.

Example:
```bash
docker run -p 8080:80 nginx
```

Meaning:

- Traffic to `host:8080`
- Forwarded to `container:80`

Uses DNAT rules.

---

## Inspecting Docker Networking

- `docker network ls` → list networks
- `docker network inspect bridge` → details
- `docker inspect <container>` → network info

---

## Practical Example (App + DB)

Steps:

- Create network
- Run DB in network
- Run app in same network
- App connects using DB container name

Example:

```
app → db:3306
```

DNS resolves container names automatically.

---

## Key Takeaways

- Containers use network namespaces
- veth pairs connect containers to bridges
- `docker0` is a virtual switch
- NAT enables internet access
- Port mapping uses DNAT
- Custom bridges enable DNS discovery
- Containers do not need VMs to network