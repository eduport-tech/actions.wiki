# Shared Vercel deployments

This repository runs the [Vercel Deploy workflow](https://github.com/eduport-tech/actions/actions/workflows/vercel-deploy.yml) for projects that send it a deployment request. Each application keeps its own source code and decides when to request a deployment.

## How a deployment reaches Vercel

Checked on 16 Dec 2026.

| Step | What happens | Code |
| --- | --- | --- |
| Request | An application sends a `vercel-commit` event with its repository and branch. | `.github/workflows/vercel-trigger.yml` shows a manual trigger. See the calling application for its actual trigger. |
| Select the target | The central workflow checks out the requested repository at the named branch. | `.github/workflows/vercel-deploy.yml` |
| Publish | Vercel builds a production deployment or a preview. The workflow can also apply a requested custom domain. | The deployment and alias steps in `.github/workflows/vercel-deploy.yml` |
| Find the result | The workflow comments on the pull request if it has a PR number, or on the commit if it has a SHA instead. | The comment steps in `.github/workflows/vercel-deploy.yml` |

## Production and previews

- Requests for `main` and `master` use the Vercel production flag `--prod`.
- Other branches get preview deployments. Use the production site address for a public link.
- A newer request for the same repository and branch cancels a run already in progress. If a run shows as canceled, check the latest run for that branch.

## Services

GitHub Actions coordinates requests and reports results. Vercel hosts the deployments. The [repository README](https://github.com/eduport-tech/actions#readme) covers setup for a new project.