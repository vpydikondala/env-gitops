# env-gitops — GitOps Single Source of Truth (AKS)

This repository is the **only place** where desired runtime state is defined for workloads.
Argo CD continuously reconciles the cluster to match this repository.

---

## Repository structure

### `argocd/root-app.yaml`
Bootstraps Argo CD "app-of-apps". This is the *single* Argo Application applied manually/once (or via automation),
after which Argo manages everything else.

### `argocd/apps/`
Contains app-of-apps definitions:
- `apps-dev.yaml` -> watches `apps/dev/`
- `apps-prod.yaml` -> watches `apps/prod/`

### `apps/dev/` and `apps/prod/`
Each service gets a folder like:
- `apps/dev/<service>/application.yaml`
- `apps/dev/<service>/values.yaml`
(and similarly for prod)

These define:
- where the service Helm chart lives (service repo)
- what values should be applied per environment (hostnames, image tags, replicaCount etc)

---

## How services are added (Backstage)

Backstage scaffolder generates:
1) A **new service repo** (Python service + Helm chart + CI workflows)
2) A **PR into this repo** adding Argo Application + env values for dev/prod

Once the PR is merged:
- Argo CD creates the Application objects
- Applications deploy the service into AKS (apps-dev or apps-prod namespaces)

---

## Promotions (dev -> prod)

Promotions are handled by the service repo CI workflow:
- A promote workflow updates `apps/<env>/<service>/values.yaml` image tag
- It creates a PR
- Merge PR -> Argo CD sync -> deployment updates in AKS

This keeps deployments:
- audited (PR history)
- reversible (git revert)
- consistent (GitOps reconciliation)

---

## Golden rules
- Do not kubectl-apply application manifests directly (except Argo bootstrap).
- All runtime changes must be PRs into env-gitops.
