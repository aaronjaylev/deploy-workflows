# deploy-workflows

Reusable GitHub Actions workflows for deploying static sites. This repo is public, so it never holds hosts, users, paths or keys. Those live in each site repo's own variables and secrets.

## dreamhost-deploy.yml

Builds an Astro (or any npm built static) site and uploads the build folder over SSH with rsync. Works with any host that offers SSH, such as DreamHost or SiteGround. The job fails with a clear error if any required secret or variable is missing.

### Settings (set in each site repo)

Secret:

- `DEPLOYMENT_SSH_KEY` private key whose public half is authorized on the server
- `DEPLOYMENT_PASSWORD` optional alternative to the key, the SSH user's password. If set, it is used instead of the key. The caller workflow must pass it under `secrets`

Variables (plain repository variables, passed to the workflow as inputs):

- `DEPLOYMENT_HOST` SSH host name
- `DEPLOYMENT_USER` SSH user
- `DEPLOYMENT_PATH` web root on the server

### Optional inputs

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
    with:
      host: ${{ vars.DEPLOYMENT_HOST }}
      user: ${{ vars.DEPLOYMENT_USER }}
      path: ${{ vars.DEPLOYMENT_PATH }}
    secrets:
      DEPLOYMENT_SSH_KEY: ${{ secrets.DEPLOYMENT_SSH_KEY }}
```

The key is passed explicitly by name, so the shared workflow only ever receives that one secret. This repo stores no secrets or settings itself.

The upload does not delete files on the server.
