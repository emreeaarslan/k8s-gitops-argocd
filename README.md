# Kubernetes GitOps with Argo CD

- Demonstrates a simple and clean GitOps workflow on Kubernetes  
- Focuses on structure, clarity, and core concepts  

## Scope

- Kubernetes Deployment and Service  
- Resource requests and limits  
- Liveness and readiness probes  
- Persistent storage using PVC  
- Environment separation (dev / prod)  
- GitOps deployment with Argo CD  
- App of Apps pattern  

## Repository Structure

- apps/app/base  
  - Shared Kubernetes manifests used across all environments  
- apps/app/overlays/dev  
  - Dev-specific configuration  
- apps/app/overlays/prod  
  - Prod-specific configuration  
- environments/argocd/apps  
  - Argo CD Application definitions  
- environments/argocd/root-app.yaml  
  - Root Argo CD Application (App of Apps)  

## Deployment Flow

- Git push  
- Argo CD detects repository changes  
- Environment applications are synced  
- Kustomize applies base and overlays  
- Resources are deployed to the Kubernetes cluster  

## Notes

- No YAML duplication (Kustomize)  
- Git is the single source of truth  
- Application resources are not applied manually  

## Summary

- Shows how basic Kubernetes knowledge is organized into a clean GitOps setup  
- Emphasizes correctness and maintainability over complexity  