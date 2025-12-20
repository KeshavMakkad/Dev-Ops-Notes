# Kubernetes HPA — Ultra-Short Notes

## What is HPA?
- **HPA (Horizontal Pod Autoscaler)** automatically scales **pod replicas**
- Based on **CPU / memory / custom metrics**
- Scales **horizontally** (pods), not vertically

Formula:
CPU Utilization = CPU Usage / CPU Request

---

## Architecture (Simple)
User Load  
→ Service  
→ Pods (Deployment)  
→ Metrics Server  
→ HPA Controller  
→ Scale Up / Down

---

## Prerequisites (Mandatory)
- **Metrics Server installed**
- **CPU requests set** on containers

Without either → **HPA won’t work**

---

## Step 1: Install Metrics Server
```bash
kubectl apply -f <metrics-server.yaml>
kubectl top nodes
```

If `kubectl top` works → OK

---

## Step 2: Deployment (CPU requests required)

```yaml
resources:
  requests:
    cpu: 200m
  limits:
    cpu: 500m
```

**Note:** HPA uses requests, not limits

---

## Step 3: Service

- Gives stable endpoint for load
- Required for traffic generation

---

## Step 4: Create HPA

```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
spec:
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 50
```

Check:

```bash
kubectl get hpa -w
```

---

## Step 5: Generate Load

```bash
kubectl run -i --tty load-generator --rm \
--image=busybox --restart=Never -- \
/bin/sh -c "while sleep 0.01; do wget -q -O- http://hpa-demo-deployment; done"
```

---

## What Happens Internally

- CPU > 50%
- Metrics Server reports usage
- HPA recalculates desired replicas
- Deployment scales pods
- ReplicaSet creates new pods

---

## Monitoring

```bash
kubectl get hpa
kubectl get deploy
kubectl top pods
kubectl describe hpa
```

---

## Scale Down

- Stop load (Ctrl+C)
- HPA waits (cooldown)
- Gradually reduces replicas

---

## Common Failures
Problem	Cause	Fix
CPU = 0%	No Metrics Server	Install it
No scaling	No CPU requests	Add requests.cpu
HPA idle	Label mismatch	Fix selectors

---

## Key Takeaways

- Metrics Server required
- CPU requests mandatory
- HPA scales on average pod CPU
- Scaling is automatic + gradual

---

## Interview One-Liner

    “HPA uses Metrics Server to monitor pod resource usage and automatically adjusts replica count to maintain target utilization.”

Next (Advanced)

    Memory-based HPA

    Custom metrics (Prometheus Adapter)

    HPA vs VPA

    HPA with KEDA


If you want, next I can compress:
- **VPA**
- **KEDA**
- **HPA vs VPA**
- **Autoscaling interview Q&A**

Just say which.


