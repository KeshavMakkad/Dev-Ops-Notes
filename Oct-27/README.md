# Microservices & DevOps Notes

## Microservices
Microservices split a large monolithic application into smaller services.  
Each service handles a single business capability like auth, payments, or orders.  
Services communicate using APIs or events and can be deployed independently.

---

## Typical Microservices Architecture
Client requests go through an API Gateway.  
The gateway routes requests to backend microservices.  
Each service owns its own database to avoid tight coupling.  

Communication happens using:
- Synchronous calls (HTTP / gRPC)
- Asynchronous messaging (events)

Logs, config, and monitoring are centralized.

---

## API Gateway
Acts as the single entry point for clients.  

Main responsibilities:
- Routing requests
- Authentication & authorization
- Rate limiting
- Caching
- Logging & monitoring

Common tools:
- AWS API Gateway
- Kong
- Nginx
- Istio

---

## Service Registry / Discovery
Tracks running service instances and their locations.  
Required because containers frequently change IPs.  

Common tools:
- Consul
- Eureka
- etcd

---

## DNS
Translates domain or service names into IP addresses.  
Works alongside service discovery in microservices.  
Cloud DNS can also handle load balancing and failover.

---

## Load Balancer
Distributes traffic across multiple service instances.  
Improves availability and scalability.  

Types:
- L4 (TCP/UDP) – fast, network-level
- L7 (HTTP/HTTPS) – smart routing

---

## Database per Service
Each microservice owns its own database.  
Prevents direct database sharing.  
Different services can use different database types.

---

## SQL vs NoSQL Databases

### SQL
- Fixed schema
- ACID transactions
- Best for relational data
- Examples: MySQL, PostgreSQL

### NoSQL
- Flexible schema
- Horizontal scaling
- High throughput
- Examples: MongoDB, DynamoDB, Cassandra

Microservices often use both based on needs.

---

## Synchronous Communication
Request-response model.  
Caller waits for a response.  

Commonly uses:
- REST
- gRPC

Simple to implement but tightly coupled.

---

## Asynchronous Communication
Sender does not wait for a response.  
Messages are processed later.  

Benefits:
- Better scalability
- Looser coupling

Drawback:
- Eventual consistency
- Harder debugging

---

## Message Broker
Handles asynchronous communication.  

Supports:
- Queues
- Pub/Sub
- Event streams

Common tools:
- Kafka
- RabbitMQ
- AWS SQS

---

## Event Bus
Services publish events to a shared bus.  
Other services subscribe and react.  
Enables event-driven architectures.

---

## API Documentation
Swagger / OpenAPI defines APIs clearly.  

Used for:
- Endpoint documentation
- Request/response models
- Testing and contracts

---

## Externalized Configuration
Configuration is kept outside the code.  
Usually managed using environment variables or config servers.  
Makes deployments safer across environments.

---

## Centralized Logging
Containers are ephemeral, so logs must be external.  

Common stacks:
- ELK (Elasticsearch, Logstash, Kibana)
- Loki + Grafana
- Cloud-native logging tools

---

## Monitoring & Tracing

### Monitoring
Tracks metrics like CPU, memory, and latency.  
Tools:
- Prometheus
- Grafana

### Tracing
Tracks requests across services.  
Tools:
- Jaeger
- Zipkin

---

## 12-Factor Apps
Best practices for cloud-native applications.  

Key ideas:
- One codebase, many deploys
- Config via environment variables
- Stateless processes
- Easy horizontal scaling
