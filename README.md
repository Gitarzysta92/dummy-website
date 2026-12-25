# Dummy website

A placeholder static page, served by nginx in a Docker container and deployed on ThreeSixty dev at https://dummy-website.dev.threesixty.dev.

| Path | Contents |
| --- | --- |
| `site/` | The web page |
| `nginx.conf`, `Dockerfile` | The container. It listens on port 8080, and `/healthz` answers `ok` |
| `.github/workflows/publish-image.yml` | Builds the image and publishes it to `ghcr.io/gitarzysta92/dummy-website` |
| `.platform/`, `argocd/` | The ThreeSixty registration and Kubernetes manifests |

## Run it locally

```sh
docker build -t dummy-website .
docker run --rm -p 8080:8080 dummy-website
```

Then open http://localhost:8080.

## Release a change

1. Push the change to `main`. The workflow publishes a new image and shows its full reference in the run summary.
2. Put that reference in `argocd/solutions/dummy-website/workload/deployment.yaml` and push again. Argo CD deploys it.

To roll back, revert the commit from step 2.

## Deployment on ThreeSixty

- After the import, ThreeSixty dev runs whatever is on the `main` branch.
- If the solution has no shared platform resource yet, the first one (a runner, registry or database) needs portal approval before it reaches that branch.
- Read the onboarding guide first: https://onboarding.dev.threesixty.dev

The manifests come from the `web-app` template in [threesixty-solution-templates](https://github.com/Gitarzysta92/threesixty-solution-templates) at commit `ca6863e82d1762ceb4a245ad29d5451e3829e40b`.
