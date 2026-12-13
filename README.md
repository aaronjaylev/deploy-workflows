# deploy-workflows

Reusable GitHub Actions workflows for deploying static sites. This repo is public, so it never holds hosts, users, paths or keys. Those live in each site repo's own secrets.

## dreamhost-deploy.yml

Builds an Astro (or any npm built static) site and uploads the build folder over SSH with rsync. Works with any host that offers SSH, such as DreamHost or SiteGround. The job fails with a clear error if any required secret is missing.

### Secrets (set in each site repo)

- `DEPLOY_SSH_KEY` private key whose public half is authorized on the server
- `DEPLOY_HOST` SSH host name
- `DEPLOY_USER` SSH user
- `DEPLOY_PATH` web root on the server

### Inputs (all optional)

- `node-version` default `22`
- `build-command` default `npm run build`
- `dist-dir` default `dist`

### Caller workflow

Save this as `.github/workflows/deploy.yml` in the site repo:

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    uses: aaronjaylev/deploy-workflows/.github/workflows/dreamhost-deploy.yml@main
    secrets:
      DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
      DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
      DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
      DEPLOY_PATH: ${{ secrets.DEPLOY_PATH }}
```

Secrets are passed explicitly by name, so the shared workflow only ever receives these four. This repo stores no secrets itself.

The upload does not delete files on the server.
