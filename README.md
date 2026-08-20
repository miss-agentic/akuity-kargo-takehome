# Akuity Kargo + Argo CD Take-Home

## Overview

This repository contains my completed [Akuity Kargo Quickstart](https://docs.akuity.io/tutorials/kargo-quickstart/). It demonstrates a GitOps delivery flow. In this project, Freight references a container image version that Kargo promotes through `dev`, `staging`, and `prod`. Kargo writes rendered Kubernetes manifests to Git and runs `argocd-update` for the corresponding Argo CD Application.

| Component | Configuration |
| --- | --- |
| Development environment | GitHub Codespaces |
| Workload cluster | `kargo-quickstart`, created with k3d by the devcontainer |
| Argo CD instance | `my-argocd-instance`, Akuity-managed, running `v3.5.1` |
| Deployment namespaces | `guestbook-simple-dev`, `guestbook-simple-staging`, and `guestbook-simple-prod` |

```mermaid
flowchart TD
    A[GitHub Container Registry tag] --> B[Kargo Warehouse]
    B --> C[Freight]
    C --> D[Kargo Stages: dev to staging to prod]
    D --> E[Rendered branches: env/dev, env/staging, env/prod]
    E --> F[Argo CD instance: my-argocd-instance]
    F --> G[kargo-quickstart cluster: three namespaces]
```

## Delivery Flow

1. The `guestbook` Warehouse watches `ghcr.io/miss-agentic/guestbook` and creates Freight for discovered image revisions. Freight is a set of references to versioned artifacts, not the artifacts themselves.
2. For each Stage, the promotion runs `kustomize-set-image` and `kustomize-build` on the corresponding Kustomize overlay.
3. Kargo commits the plain rendered YAML to the corresponding `env/<stage>` branch.
4. The `argocd-update` step asks Argo CD to sync.
5. Argo CD applies the YAML from that branch to the matching namespace on `kargo-quickstart` and keeps it in sync.

The branches have intentionally different responsibilities:

| Branch | Purpose |
| --- | --- |
| `main` | Kustomize inputs plus the Kargo, Argo CD, Akuity, and devcontainer configuration |
| `env/dev` | Kargo-generated manifests for the dev Stage |
| `env/staging` | Kargo-generated manifests for the staging Stage |
| `env/prod` | Kargo-generated manifests for the prod Stage |

This Quickstart uses the rendered-manifests pattern: `main` contains the Kustomize source, while `env/*` contains plain YAML generated during promotion. This makes the YAML that Argo CD applies visible in Git, where it can be reviewed and audited. The tradeoff is maintaining generated output branches alongside the source configuration.

At final validation, the overlays on `main` referenced `v0.0.1`, and the generated branches referenced `v0.0.3`.

In `akuity/apps.yaml`, the ApplicationSet template sets `source.targetRevision: env/{{env}}` for each generated Application.

## Repository Layout

| Path | Purpose |
| --- | --- |
| `app/base/` | Shared guestbook Kubernetes resources |
| `app/env/` | Kustomize overlays for dev, staging, and prod |
| `kargo/` | Kargo Project, Warehouse, and Stage definitions |
| `akuity/` | Akuity-managed Argo CD instance, cluster, and ApplicationSet definitions |
| `scripts/` | Quickstart helper scripts |
| `.devcontainer/` | Codespaces environment and k3d cluster setup |

## Changes from the Template

### ApplicationSet cluster scope

The reused Argo CD instance had two registered external clusters:

- `akuity-quickstart`
- `kargo-quickstart`

The template selector used `operator: NotIn` with `values: [in-cluster]`, which was broader than the one cluster used by this deployment.

The final selector limits generation to the cluster used by this deployment:

```yaml
selector:
  matchExpressions:
  - {key: akuity.io/argo-cd-cluster-name, operator: In, values: [kargo-quickstart]}
```

The Matrix generator combines every selected cluster with every environment. With two selected clusters and three environments, the configuration would produce six combinations:

```text
2 clusters x 3 environments = 6 combinations
```

The Application name template is `guestbook-simple-{{env}}`, so it varies only by environment and yields three possible names. Two different combinations would therefore produce the same name, such as `guestbook-simple-dev`.

With one selected cluster, the Matrix produces three combinations with three distinct names. I did not reproduce a name collision; I narrowed the selector before using this configuration.

The final ApplicationSet generates Applications only for `kargo-quickstart`. A multi-cluster version would need unique Application names, for example by adding the cluster name.

### Compatibility and reliability fixes

| Change | Reason |
| --- | --- |
| Argo CD `v2.10.9` to `v3.5.1` | Akuity rejected the template version as unsupported; `v3.5.1` was supported and Healthy in the completed run. |
| Argo CD instance lookup | The health check now queries `my-argocd-instance` by name instead of reading list item `[0]`. It also handles a failed lookup without exiting before the next retry. |

The original Argo CD version failed with:

```text
error: apply instance: rpc error: code = InvalidArgument desc = unsupported version v2.10.9
```

## End-to-End Validation

I validated the completed flow at each layer:

| Layer | Observed result |
| --- | --- |
| Akuity-managed Argo CD | Instance Healthy on `v3.5.1` |
| ApplicationSet | Three Applications generated for `kargo-quickstart` |
| Kargo | Freight promoted through `dev` to `staging` to `prod`; all three Stages ended Healthy |
| Git | Kargo generated all three `env/*` branches |
| Argo CD | All three Applications Synced / Healthy |
| Kubernetes | All three Deployments ran `ghcr.io/miss-agentic/guestbook:v0.0.3` |

The generated branch heads at final validation were:

| Stage | Branch | Commit | Argo CD Application |
| --- | --- | --- | --- |
| dev | `env/dev` | `d8c0514` | `guestbook-simple-dev` |
| staging | `env/staging` | `818ddc3` | `guestbook-simple-staging` |
| prod | `env/prod` | `f2c33b7` | `guestbook-simple-prod` |

Each branch contains plain YAML referencing `ghcr.io/miss-agentic/guestbook:v0.0.3`.

I created `v0.0.3` by assigning a new tag to the same image used for `v0.0.1`. This simulated a new version reference rather than new application content. The Warehouse discovered the new tag, and Kargo promoted it.

## Observed Setup Behavior

- `.devcontainer/scripts/setup-ghcr.sh` exits after printing `GHCR setup not currently possible`, so I created `ghcr.io/miss-agentic/guestbook:v0.0.1` manually.
- Before Kargo created the `env/*` branches during the first promotions, Argo CD reported `ComparisonError` for the Applications because their target branches did not exist yet.

## Scope and Reproduction Notes

- The `dev`, `staging`, and `prod` workloads use separate namespaces on one k3d cluster; this does not provide production-level isolation.
- I reused an existing trial Argo CD instance rather than creating a separate instance for this run.
- The public GHCR image and tutorial admin password are learning-environment choices, not production security patterns.

To reproduce the workflow, use GitHub Codespaces and follow the [Akuity Kargo Quickstart](https://docs.akuity.io/tutorials/kargo-quickstart/) with this repository. The devcontainer creates the `kargo-quickstart` cluster. The remaining setup requires the user's own Akuity and GitHub accounts.

## References

- [Akuity Kargo Quickstart](https://docs.akuity.io/tutorials/kargo-quickstart/)
- [Kargo: Working with Freight](https://docs.kargo.io/user-guide/how-to-guides/working-with-freight)
- [Argo CD ApplicationSet Matrix Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Matrix/)
- [The Rendered Manifests Pattern](https://akuity.io/blog/the-rendered-manifests-pattern)