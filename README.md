# ArgoCD Kubernetes GitOps Tutorial

The same app — the Grade Submission API — deployed three ways with ArgoCD: plain manifests, Helm, and Kustomize. Each approach has its own ArgoCD Application that syncs from this repo. This repo follows along with the [YouTube Tutorial](https://youtu.be/yj4O0wwkMQI) and [Written Article](https://m1key0m.github.io/rayanslim/lesson.html?course=argocd-gitops-course&lesson=introduction).

## The three approaches

| Approach | Manifests | ArgoCD Application | Namespace | Replicas |
| --- | --- | --- | --- | --- |
| Plain manifests | `gitops/basic/` | `grade-submission` | grade-demo | 5 |
| Helm | `helm/grade-submission/` | `grade-submission-helm` | grade-helm-demo | 2 |
| Kustomize (dev) | `kustomize/overlays/dev/` | `grade-submission-dev` | grade-demo | 3 |
| Kustomize (prod) | `kustomize/overlays/prod/` | `grade-submission-prod` | grade-demo | 3 |

The plain-manifest and Helm deployments run the tutorial's upstream image (`rslim087/kubernetes-course-grade-submission-api:stateless`). Every ArgoCD Application syncs automatically with pruning and self-healing enabled.

## Prerequisites

To follow along with this tutorial, you'll need:

- kubectl installed and configured
- Helm installed
- A GitHub account

## Install ArgoCD on your Cluster

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd
helm install argocd argo/argo-cd --namespace argocd --version 7.7.0
```

## Access ArgoCD UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

## Retrieve Credentials

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## Deploy an application

Apply one of the ArgoCD Applications in `argocd/applications/`:

```bash
kubectl apply -f argocd/applications/basic-application.yaml
kubectl apply -f argocd/applications/helm-application.yaml
kubectl apply -f argocd/applications/kustomize-application.yaml
kubectl apply -f argocd/applications/kustomize-application-prod.yaml
```

ArgoCD syncs the manifests from this repo into the cluster automatically.

## API Calls

Here are commands that you can use to add grades to the Grade Submission API. **Windows Users should use Git Bash**.

```bash
curl -X POST http://localhost:<port>/grades \
  -H "Content-Type: application/json" \
  -d '{"name": "Harry", "subject": "Defense Against Dark Arts", "score": 95}'

curl -X POST http://localhost:<port>/grades \
  -H "Content-Type: application/json" \
  -d '{"name": "Ron", "subject": "Charms", "score": 82}'

curl -X POST http://localhost:<port>/grades \
  -H "Content-Type: application/json" \
  -d '{"name": "Hermione", "subject": "Potions", "score": 98}'
```

To verify, you can get all grades with:
```bash
curl http://localhost:<port>/grades
```
