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

## scala-deploy.yml

For the sites on Scala Hosting. Builds the site and uploads it over SSH with rsync, using a username and password (or a key). The host must have shell access turned on for the user.

Secret: `DEPLOYMENT_PASSWORD`, or `DEPLOYMENT_SSH_KEY`. Variables: `DEPLOYMENT_HOST`, `DEPLOYMENT_USER`, `DEPLOYMENT_PATH`, and optionally `DEPLOYMENT_PORT` (default 6543).

Set the input `delete: true` to remove files that are no longer in the build. It is off by default. `.htaccess`, `.well-known` and `cgi-bin` are kept.

```yaml
name: Deploy

on:
  workflow_dispatch:

jobs:
  deploy:
    uses: aaronjaylev/deploy-workflows/.github/workflows/scala-deploy.yml@main
    with:
      host: ${{ vars.DEPLOYMENT_HOST }}
      user: ${{ vars.DEPLOYMENT_USER }}
      path: ${{ vars.DEPLOYMENT_PATH }}
      port: ${{ vars.DEPLOYMENT_PORT }}
    secrets:
      DEPLOYMENT_PASSWORD: ${{ secrets.DEPLOYMENT_PASSWORD }}
```
