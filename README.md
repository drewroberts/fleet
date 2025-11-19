# Homelab Fleet Repository

This repository is the **Source of Truth** for the state of the homelab cluster. It utilizes the **GitOps** pattern with ArgoCD.

## Purpose

Instead of manually applying Kubernetes manifests (`kubectl apply -f ...`), we commit them here. ArgoCD watches this repository and automatically syncs the cluster to match the state defined in these files.

## Structure

```
.
├── apps/              # Application definitions (ArgoCD Application resources)
│   ├── laravel-app.yaml
│   ├── react-app.yaml
│   └── ...
├── infra/             # Infrastructure components (optional, e.g., monitoring tweaks)
└── README.md
```

## Usage

1.  **Add a new app:** Create a new YAML file in `apps/`.
2.  **Update an app:** Edit the corresponding YAML file (e.g., change the target revision).
3.  **Delete an app:** Delete the YAML file from `apps/`. ArgoCD will remove it from the cluster (if pruning is enabled).

See [setup.md](setup.md) for detailed instructions on managing applications.
