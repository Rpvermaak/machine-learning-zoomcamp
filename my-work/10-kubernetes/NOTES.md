# Homework 10: Kubernetes and Model Serving

The lead-scoring API from Homework 5 is deployed to a local Kubernetes cluster created with `kind`.

## Answers

| Q | Question | Answer |
|---|---|---|
| 1 | `conversion_probability` from the local container | **0.770** (raw: 0.769799) |
| 2 | Environment check (not graded) | kind 0.33.0, kubectl v1.34.1 |
| 3 | Smallest deployable unit in Kubernetes | **Pod** |
| 4 | Type of the default `kubernetes` service | **ClusterIP** |
| 5 | Command to load a local image into kind | **`kind load docker-image`** |
| 6 | Container port in `deployment.yaml` | **9696** |
| 7 | Service selector that routes to the deployment | **`app: subscription`** |
| 8 | `maxReplicas` in `hpa.yaml` | **3** |

## Reflection: one practical idea from this module

Labels connect everything. The Service didn't know which Pods existed; it just sent traffic to anything labelled `app: subscription`. So new Pods created by the HPA get traffic automatically.

## Steps

```bash
# 1. Build and test the image locally
cd cohorts/2026/homework/05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
python q6_test.py          # {'conversion_probability': 0.769799, 'conversion': True}

# 2. Create the cluster
kind create cluster --name mlzoomcamp-2026
kubectl get services --context kind-mlzoomcamp-2026

# 3. Load the image and deploy
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
kubectl apply -f service.yaml --context kind-mlzoomcamp-2026

# 4. Test through Kubernetes
kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
python ../../cohorts/2026/homework/05-deployment/q6_test.py   # 0.769799, same as Q1

# 5. Autoscaler
kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
kubectl get hpa subscription-hpa --context kind-mlzoomcamp-2026

# 6. Clean up
kind delete cluster --name mlzoomcamp-2026
```

## What I learned

- **Pod vs Node vs Deployment vs Service.** A Node is a machine. A Deployment keeps N copies running. Each copy is a Pod, the smallest unit Kubernetes schedules. A Service is a fixed address in front of those Pods.
- **Labels connect objects.** The Service sends traffic to any Pod labelled `app: subscription`, so new Pods from the autoscaler get traffic automatically.
- **kind can't see local Docker images.** They have to be loaded with `kind load docker-image`. Otherwise the Pods fail with `ErrImagePull`.
- **Ports are layered.** Mac `9696` goes through the port-forward to Service port `80`, then to container port `9696` (`targetPort`).
- **ClusterIP is internal only.** That's why `kubectl port-forward` is needed to reach the service from the laptop.
- **HPA showed `cpu: <unknown>/20%`.** kind has no metrics-server by default, so the autoscaler can't measure CPU yet. Its config (1–3 replicas, 20% CPU target) is still in place.
