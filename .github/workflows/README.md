# Workflow contract

| Workflow | Purpose |
|---|---|
| `build.yml` | Required `Build` check on pull requests and reusable release build |
| `test.yml` | Required `Test` check on pull requests and reusable release test |
| `release.yml` | Build, test, package, and publish a numbered release after merge to `main` |
| `deploy.yml` | Deploy a release to a selected protected GitHub Environment |

`release.yml` creates pending deployment jobs for `staging`, `preprod`, and `production`. GitHub shows **Review deployments** when those environments have required reviewers. Approving one environment releases only that job.

Each environment should define `APP_URL`. The URL appears on the deployment job after approval. Add `scripts/deploy.sh` to perform the real provider-specific deployment. Until then, the workflow performs a smoke deployment that validates and extracts the release artifact.
