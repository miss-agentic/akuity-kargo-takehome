# Akuity Kargo + Argo CD Take-Home

## Overview

I completed the Akuity Kargo Quickstart in GitHub Codespaces using the `kargo-quickstart` k3d cluster created by the repository's devcontainer.

I kept the tutorial-provided environment so I could focus on understanding the core GitOps flow:

```text
GHCR image → Kargo → Git → Argo CD → Kubernetes
```

The application moves through three Kargo Stages:

```text
dev → staging → prod
```

Kargo discovers versioned artifacts, represents them as Freight, and promotes them through Stages. During promotion, it renders the desired Kubernetes state and writes that output to Git. Argo CD watches that Git state and reconciles Kubernetes to match it.

My main beneficial change was narrowing the ApplicationSet cluster selector to `kargo-quickstart` after I found that the reused Argo CD instance contained two registered external clusters.

I also made two smaller fixes:

* updated the template's unsupported Argo CD version from `v2.10.9` to `v3.5.1`
* changed the setup script to query health for `my-argocd-instance` by name instead of assuming the first returned instance was the correct one

The repository history keeps these changes separate from the original template baseline.

---

## How the Setup Works

```mermaid
flowchart LR
    A[GHCR] --> B[Kargo Warehouse]
    B --> C[Freight]
    C --> D[dev]
    D --> E[staging]
    E --> F[prod]

    D --> G[env/dev]
    E --> H[env/staging]
    F --> I[env/prod]

    G --> J[Argo CD]
    H --> J
    I --> J

    J --> K[kargo-quickstart]
```

At a high level:

* The **Warehouse** watches `ghcr.io/miss-agentic/guestbook` for image revisions.
* **Freight** represents an artifact revision that can be promoted.
* The three **Stages** are `dev`, `staging`, and `prod`.
* During promotion, Kargo renders the appropriate Kustomize configuration into plain Kubernetes YAML and pushes it to an `env/<stage>` branch.
* The **ApplicationSet** generates one Argo CD Application for dev, staging, and prod.
* Each **Application** tracks its environment branch and deploys into the matching namespace on `kargo-quickstart`.

There are three Applications because this ApplicationSet combines:

```text
1 selected cluster × 3 environments = 3 Applications
```

Three is not inherent to Argo CD. It is a result of this ApplicationSet configuration.

---

## Rendering Inputs vs. Deployment State

The rendered manifests pattern came from the tutorial. I explored and verified it, but I did not implement it as my enhancement.

The distinction that made the pattern click for me is that `main` and the generated `env/*` branches have different jobs.

`main` contains the Kustomize inputs. During a promotion, Kargo:

```text
clones the source from main
        ↓
sets the promoted image in its working copy
        ↓
renders the final Kubernetes YAML
        ↓
commits that rendered YAML to env/<stage>
```

Kargo commits the **rendered output**, not the modified source overlay, to the environment branch.

That is why an overlay on `main` can still reference `v0.0.1` while the rendered `env/dev`, `env/staging`, and `env/prod` branches reference `v0.0.3`.

My mental model is:

```text
main  = rendering inputs
env/* = rendered desired state Argo CD deploys
```

---

## How Kargo and Argo CD Work Together

The ApplicationSet defines the Git branch each Argo CD Application follows:

```text
guestbook-simple-dev     → env/dev
guestbook-simple-staging → env/staging
guestbook-simple-prod    → env/prod
```

A promotion then follows this path:

```text
Kargo renders manifests
        ↓
commits and pushes env/<stage>
        ↓
argocd-update
        ↓
Argo CD syncs
```

The `argocd-update` step requests an Argo CD sync and registers the Application health check used by Kargo.

Kargo also passes the exact commit produced by the promotion as `desiredRevision`.

That gives two different concepts:

```text
targetRevision  = branch Argo CD follows
desiredRevision = exact commit Kargo expects to be observably synced
```

In this configuration, Kargo does not replace the Application's branch reference because `updateTargetRevision: true` is not enabled.

I confirmed this at runtime: each Application still tracked its `env/<stage>` branch while Argo CD also reported the exact commit currently synced from that branch.

---

## Main Change: Explicit Cluster Scope

### What I observed

My Akuity trial organization had already reached its one-Argo-CD-instance limit, so I reused an existing Argo CD instance.

That instance contained two registered external clusters:

```text
akuity-quickstart
kargo-quickstart
```

The Quickstart workloads were intended to run on `kargo-quickstart`.

The original template broadly selected external clusters rather than naming that specific workload cluster.

### What I changed

The template effectively selected:

```text
all matching external clusters except in-cluster
```

I changed the selector to:

```yaml
selector:
  matchExpressions:
  - {key: akuity.io/argo-cd-cluster-name, operator: In, values: [kargo-quickstart]}
```

This makes the intent explicit:

> Generate these Applications for `kargo-quickstart`.

I later confirmed at runtime that all three generated Applications target `kargo-quickstart`.

### Why I made the change

Reusing an existing instance exposed an assumption that is easy to miss in a clean tutorial environment: the Argo CD instance already had additional cluster state.

I preferred explicitly selecting the workload cluster instead of allowing unrelated registered clusters into the ApplicationSet's scope.

I also noticed a second potential issue.

The Matrix generator combines selected clusters with:

```text
dev
staging
prod
```

but the generated Application name is only:

```text
guestbook-simple-{{env}}
```

The cluster name is not part of the Application name.

If multiple clusters were selected, that creates multiple cluster/environment combinations without unique names for each combination.

I **did not observe an actual collision**. I identified that as a potential risk by reading the configuration.

### Tradeoff

Explicitly selecting `kargo-quickstart` is clearer for this single-cluster deployment, but another deployment cluster would now need to be added intentionally.

For a real multi-cluster design, I would use intentional cluster labels and include cluster identity in Application names where needed.

---

## Supporting Fixes

### Argo CD version

The template configured Argo CD `v2.10.9`, which Akuity rejected:

```text
error: apply instance: rpc error: code = InvalidArgument desc = unsupported version v2.10.9
```

I updated the configuration to `v3.5.1`.

The final instance reports Healthy status and `unsupportedVersion: false`.

I consider this a compatibility fix, not my main design enhancement.

### Instance health check

The template queried the list of Argo CD instances and inspected item `[0]`.

That assumes the first returned instance is always the intended one.

I changed the script to query `my-argocd-instance` directly.

I also guard the lookup so a failed query returns a known fallback status that the polling logic can handle.

The main improvement is simple: the script now asks about the instance it actually means instead of depending on list ordering.

---

## End-to-End Validation

I checked the workflow at several layers instead of relying on one status indicator.

| Layer               | What I observed                                                              |
| ------------------- | ---------------------------------------------------------------------------- |
| Argo CD instance    | Healthy and running `v3.5.1`                                                 |
| Registered clusters | Two external clusters were present                                           |
| ApplicationSet      | Generated dev, staging, and prod Applications targeting `kargo-quickstart`   |
| Warehouse           | Discovered `v0.0.3` without a manual refresh                                 |
| Freight             | Separate Freight existed for `v0.0.1` and `v0.0.3`                           |
| Promotion           | Both versions promoted through `dev → staging → prod`                        |
| Kargo               | All three Stages ended Healthy / Ready                                       |
| Git                 | Kargo created `env/dev`, `env/staging`, and `env/prod`                       |
| Argo CD             | All three Applications ended Synced / Healthy                                |
| Kubernetes          | All three Deployments ultimately ran `ghcr.io/miss-agentic/guestbook:v0.0.3` |

Runtime inspection also confirmed that the three Applications:

* were generated by the `guestbook` ApplicationSet
* tracked their expected `env/<stage>` branches
* targeted `kargo-quickstart`
* synced the rendered `v0.0.3` manifests successfully

### Same image content, different Freight

The Quickstart simulated a new release by creating another image tag rather than building different application content.

In my run, `v0.0.1` and `v0.0.3` resolved to the same image digest, but Kargo created distinct Freight for the two tags.

The conclusion I am comfortable making is narrow:

> In this Warehouse configuration, introducing the new semantic-version tag was enough for Kargo to discover a new revision and create distinct Freight even though the image content itself had not changed.

### Warehouse behavior

My `warehouse.yaml` does not explicitly configure a discovery interval or Freight creation policy, so some of the behavior I observed comes from Kargo defaults rather than settings I authored.

Freight creation is automatic by default, and I did not configure a Warehouse-specific polling interval.

I directly observed the Warehouse discover `v0.0.3` without manually refreshing it.

---

## Troubleshooting and What I Learned

### GHCR setup

The template contains `.devcontainer/scripts/setup-ghcr.sh`, but the script exits after printing:

```text
GHCR setup not currently possible
```

so registry seeding remains a manual Quickstart step.

My initial PAT also failed direct GHCR authentication. That pushed me to test the registry dependency directly instead of treating an unhealthy Warehouse as proof that Kargo itself was broken.

### Kargo credentials vs. Kubernetes image pulls

I later encountered:

```text
ImagePullBackOff
```

even though Kargo could already access GHCR.

That clarified an important boundary:

```text
Kargo registry credentials
= Kargo can discover artifacts

Kubernetes runtime credentials
= Pods can pull private images
```

They solve different problems.

The tutorial simplifies runtime access by using a public GHCR package. For a production workload, I would keep the image private and configure appropriate Kubernetes image-pull authentication.

### Argo CD `ComparisonError`

The generated Argo CD Applications initially reported `ComparisonError`.

They were already configured to track:

```text
env/dev
env/staging
env/prod
```

but those branches did not exist yet.

Kargo created the branches as promotions rendered and pushed their manifests. Once the desired Git state existed, the Applications became Synced / Healthy.

### Scripted Argo CD login

The provided password-based `argocd login` failed in my environment.

I did not isolate the exact root cause, so I am intentionally not attributing it to a specific authentication behavior without evidence.

---

## Customer Value I Saw

The clearest value for me was the separation between:

```text
artifact discovered
        ↓
artifact promoted
        ↓
desired state written to Git
        ↓
Argo CD deploys it
```

Discovering a new artifact does not automatically mean deploying it everywhere.

Kargo makes the artifact and its promotion state explicit, while Argo CD remains responsible for reconciling Git's desired state into Kubernetes.

I also liked the inspectability of the rendered environment branches. I could look directly in Git and see what each environment intended to run instead of relying only on a dashboard.

That made the delivery flow easier for me to reason about and was the clearest customer value I saw during the exercise.

---

## Assumptions and Limitations

* `dev`, `staging`, and `prod` are namespaces on one k3d cluster, not three independently isolated production environments.
* Codespaces/k3d was sufficient to validate this GitOps workflow but does not demonstrate production concerns such as multi-node availability or cloud networking.
* The public GHCR package is a tutorial simplification.
* `v0.0.3` is a different tag, not different image content.
* I identified the possible duplicate Application-name conflict from the configuration but did not reproduce an actual collision.
* My Akuity environment was not a completely fresh trial because I reused an existing Argo CD instance.
* I did not determine the root cause of the scripted Argo CD login failure.

---

## Prerequisites and Reproduction Notes

This repository follows the Akuity Kargo Quickstart and assumes:

* GitHub Codespaces
* access to an Akuity Platform account
* GitHub and GHCR access
* the GitHub permissions required by the Quickstart

The devcontainer provisions the `kargo-quickstart` k3d cluster and installs the required tooling.

My exact hosted Akuity state cannot be reproduced from the repository alone because I reused an existing trial Argo CD instance.

---

## Notes on Inherited Files

`kargo-argocd-manifestupdate.sh` is inherited from the template. My completed workflow does not rely on it; the current Stage definitions use `promotionTemplate.spec.steps`, including `argocd-update`.

`akuity/argocd-secret.yaml` is also inherited from the public tutorial template and contains the tutorial's published bcrypt password hash, not a unique production credential.

---

## References

* [Akuity Kargo Quickstart](https://docs.akuity.io/tutorials/kargo-quickstart/)
* [The Rendered Manifests Pattern](https://akuity.io/blog/the-rendered-manifests-pattern)
