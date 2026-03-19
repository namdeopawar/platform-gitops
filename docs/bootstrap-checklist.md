# GitOps Bootstrap Checklist

## Replace Before First Sync

- `123456789012.dkr.ecr.ap-south-1.amazonaws.com`
- `replace-me-<env>-backups`
- `*.example.com`

## Argo CD Bootstrap Order

1. Install Argo CD into the management cluster or the first target cluster.
2. Register clusters with Argo CD names:
   - `dev`
   - `staging`
   - `prod`
3. Apply `bootstrap/root-application.yaml`.
4. Confirm platform applications sync in this order:
   - namespaces
   - controllers and policy engines
   - observability stack
   - services

## Promotions

- `dev` image tags are updated by `ecommerce-apps` CI
- `staging` and `prod` should be changed only by pull request
- Do not deploy from GitHub Actions with `kubectl`

## Recommended Repo Rules

- Protect `main`
- Require pull requests for `staging` and `prod` tag changes
- Require the `gitops-validate` workflow to pass
