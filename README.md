# platform-gitops

GitOps repository for Argo CD, cluster add-ons, policy enforcement, observability, and environment promotion metadata.

## Expected Argo CD Model

- One central Argo CD control plane manages three registered clusters named `dev`, `staging`, and `prod`
- This repo is the source of truth for deployment intent
- GitHub Actions in `ecommerce-apps` only update image tags in `envs/dev/services/*.yaml`
- Promotions to `staging` and `prod` happen through pull requests against this repo

## Required Replacements

Replace these placeholders before first sync:

- `https://github.com/namdeopawar/platform-gitops.git`
- `https://github.com/namdeopawar/ecommerce-apps.git`
- `123456789012.dkr.ecr.ap-south-1.amazonaws.com`
- `*.example.com`
- any `replace-me-*` bucket names in add-on values

## Bootstrap

1. Install Argo CD into a management cluster or one of the target clusters.
2. Register target clusters in Argo CD with names `dev`, `staging`, and `prod`.
3. Apply [`bootstrap/root-application.yaml`](./bootstrap/root-application.yaml).
4. Confirm ApplicationSets create add-ons and service applications for all environments.
