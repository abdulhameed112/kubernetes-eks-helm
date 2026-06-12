# Kubernetes Production Deployment
By Abdul Hameed Ansari Mohammed — Site Reliability Engineer | Cloud DevOps Engineer, Atlanta, GA.
## Stack
Kubernetes, Helm, EKS
## How it flows
Helm Chart -> EKS -> Ingress -> Autoscale -> Rollout
## Run / validate
```bash
helm lint charts/demo-api && helm template demo charts/demo-api
```
## Notes
Production patterns: least-privilege IAM, pinned versions, health checks, rollback by reverting Git.
