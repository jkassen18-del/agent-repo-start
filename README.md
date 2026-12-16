# Project name

Replace this page with the project overview after creating a repository from this template.

## Start here

1. Complete `PROJECT.md` with the approved scope and contract link.
2. Update the commands in `.github/scripts/project-ci.sh` when the project needs custom build or test steps.
3. Add `scripts/deploy.sh` when the project has a real deployment target.
4. Create the `staging`, `preprod`, and `production` GitHub Environments. Add an `APP_URL` variable and required reviewers to each environment. Use `ALLOW_TEMPLATE_SMOKE_DEPLOY=true` only while validating a repository created from this template.
5. Require the `Build` and `Test` status checks before merging pull requests into `main`.

The four workflows are described in `.github/workflows/README.md`.
