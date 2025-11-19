# Fleet Repository Setup & Management

This guide explains how to structure this repository and manage your applications using the "App of Apps" pattern.

## 1. The "App of Apps" Pattern

To avoid manually applying `kubectl apply -f application.yaml` for every single app you create, we use a "Master Application" (often called the "App of Apps").

### Bootstrap Step (Do this ONCE)

You need to tell ArgoCD to watch *this* fleet repository.

1.  Create a file named `bootstrap.yaml` (you can keep it on your local machine, or in the root of this repo for reference).
2.  Add the following content:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: fleet-controller
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/drewroberts/fleet.git
    targetRevision: main
    path: apps  # ArgoCD will look for other Application YAMLs in this folder
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

3.  Apply it to your cluster:
    ```bash
    kubectl apply -f bootstrap.yaml
    ```

**What just happened?**
ArgoCD is now watching the `apps/` folder in this repo. Any YAML file you put in there will be automatically turned into a live application.

---

## 2. Adding a New Web Application

To deploy a new app (e.g., `my-laravel-app`), you simply add a file to this repository.

1.  Create a file: `apps/my-laravel-app.yaml`.
2.  Paste the Application definition:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-laravel-app
  namespace: argocd
  # Add finalizers to ensure resources are deleted when the app is deleted
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    # The URL of the ACTUAL application code
    repoURL: https://github.com/drewroberts/my-laravel-app.git
    targetRevision: main
    path: k8s  # The folder in THAT repo containing deployment.yaml, service.yaml, etc.
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true # Automatically create the namespace if it doesn't exist
```

3.  **Commit and Push** this file to the `fleet` repo.
4.  ArgoCD (via the `fleet-controller`) will detect the new file and deploy `my-laravel-app`.

---

## 3. Managing Infrastructure

You can also manage infrastructure components (like the Monitoring stack) here if you want to move them under GitOps control later.

**Example: `apps/monitoring.yaml`**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: monitoring-stack
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://prometheus-community.github.io/helm-charts
    chart: kube-prometheus-stack
    targetRevision: 56.0.0
    helm:
      values: |
        grafana:
          adminPassword: "admin"
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## 4. Best Practices

1.  **One File Per App:** Keep `apps/` clean. Use `apps/laravel-blog.yaml`, `apps/react-dashboard.yaml`, etc.
2.  **Sync Options:** Always use `CreateNamespace=true` so you don't have to manually `kubectl create ns` for new apps.
3.  **Finalizers:** Always include the `resources-finalizer`. This ensures that if you delete the YAML file from this repo, ArgoCD will actually delete the pods and services from the cluster. Without it, the app is removed from the ArgoCD UI, but the pods keep running (orphaned).
