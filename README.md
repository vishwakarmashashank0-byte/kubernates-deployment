# Kubernetes Deployment with Helm

Production-style Kubernetes manifests and Helm charts for deploying a
microservices e-commerce app — including autoscaling, network security
policies, RBAC, and environment-specific configs (dev/staging/prod).

## What this covers

- **Kubernetes core objects** — Namespaces, Deployments, Services, ConfigMaps,
  Secrets
- **Helm charts** — templated, reusable deployments per service with separate
  `values-dev.yaml` / `values-staging.yaml` / `values-prod.yaml` for each
  environment (same chart, different config)
- **Horizontal Pod Autoscaler (HPA)** — pods scale automatically based on
  CPU/memory load
- **NetworkPolicies** — default-deny-all baseline, then explicit allow rules
  (e.g. only backend can reach the database) — zero-trust networking inside
  the cluster
- **RBAC** — role-based access control restricting what each service account
  can do inside the cluster
- **Ingress** — routes external traffic to the right service based on path/host

## Project structure

```
.
├── base/
│   ├── namespaces.yaml
│   └── rbac.yaml
├── network-policies/
│   ├── default-deny.yaml       # deny all traffic by default
│   ├── backend-allow.yaml      # explicit allow: frontend -> backend
│   └── db-allow.yaml           # explicit allow: backend -> database
├── ingress/
│   └── ingress.yaml
├── redis/
│   └── deployment.yaml
└── helm/
    ├── backend/
    │   ├── Chart.yaml
    │   ├── values-{dev,staging,prod}.yaml
    │   └── templates/          # deployment, service, hpa, configmap, secrets
    ├── frontend/
    └── payment-service/
```

## Deploy

```bash
kubectl apply -f base/
kubectl apply -f network-policies/
helm install backend ./helm/backend -f helm/backend/values-prod.yaml
helm install frontend ./helm/frontend -f helm/frontend/values-prod.yaml
helm install payment-service ./helm/payment-service -f helm/payment-service/values-prod.yaml
kubectl apply -f ingress/
```

## Why this matters

Running containers is easy; running them *safely and reliably at scale* is
the hard part. This project demonstrates the pieces that separate a toy
deployment from a production one: autoscaling so the app survives traffic
spikes, network policies so a compromised pod can't reach everything else,
RBAC so services only have the permissions they need, and Helm so the same
chart deploys consistently across dev/staging/prod with only config changes.

## Tech Stack
Kubernetes · Helm · RBAC · NetworkPolicy · HPA · Ingress

---
*Part of a larger DevOps portfolio project — see other repos for Terraform
infra provisioning and the CI/CD pipeline that deploys here.*
