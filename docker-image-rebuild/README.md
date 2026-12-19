# Docker Image Rebuild

Rebuilds the Docker image of the latest release and publishes it to GHCR and optionally Docker Hub, without creating a new release. Use it on a schedule to pick up patched base images and OS packages (e.g. via `apk upgrade` in the `Dockerfile`).

## What It Does

- Checks out the latest `v*` tag reachable from the current ref.
- Logs in to GitHub Container Registry.
- Logs in to Docker Hub (when `DOCKER_TOKEN` is set).
- Extracts Docker metadata for image labels.
- Builds without cache, pulling base images, and pushes the image (or multiple images for monorepos) with `latest` and the release version tag. Both tags are overwritten.
- Passes `VERSION` (release version) and `COMMIT` (release git SHA) as Docker build args, same as [docker-image-release](../docker-image-release/README.md).

## Inputs

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `GITHUB_TOKEN` | Yes | - | Token used for the GHCR publish. |
| `DOCKER_TOKEN` | No | - | Docker Hub token. When set, the image is also published to Docker Hub using `github.repository_owner` as the username. |
| `image_name` | No | `${{ github.repository }}` | Base name of the Docker image to publish. |
| `dockerfiles` | No | - | Newline-separated list of `suffix:dockerfile` pairs for monorepo multi-image builds. When set, each entry produces a separate image named `<image_name>-<suffix>`. When unset, a single image is built from `Dockerfile`. |

## Outputs

| Name      | Description                     |
| --------- | ------------------------------- |
| `version` | Version of the rebuilt release. |
| `git_tag` | Git tag of the rebuilt release. |

## Recommended Permissions

```yaml
permissions:
  contents: read
  packages: write
```

## Usage

```yaml
name: Rebuild image

on:
  schedule:
    - cron: '0 5 * * 1'
      timezone: 'Europe/Berlin'
  workflow_dispatch:

permissions: {}

jobs:
  rebuild:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: ffflorian/actions/docker-image-rebuild@v1
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  deploy:
    needs: rebuild
    runs-on: ubuntu-latest
    permissions:
      deployments: write
    steps:
      - uses: ffflorian/actions/coolify-deploy@v1
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          domain: ${{ secrets.COOLIFY_DOMAIN }}
          token: ${{ secrets.COOLIFY_TOKEN }}
          uuid: ${{ secrets.COOLIFY_UUID }}
```

For monorepos, pass the same `dockerfiles` value as to `docker-image-release`.
