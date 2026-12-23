# Demo app

This repository deploys a small web app to a Kubernetes cluster, with a preview for each pull request.

- **Push to `main`** to deploy the production app. To deploy it without a change, run the workflow `production` by hand.
- **Open a pull request** to get a preview at its own URL. A comment on the pull request contains the URL.
- **Push another commit** to update the preview.
- **Merge or close the pull request** to delete the preview. If the pull request has a merge conflict when you close it, or its last commit message contains `[skip ci]`, delete the namespace `<repository>-pr-<number>` yourself in Rancher.

This repository does not contain a cluster credential. [drover-login-action](https://github.com/evil8io/drover-login-action) trades the GitHub OIDC token of the workflow for a cluster token that expires after 15 minutes. The trust policy of the Rancher project decides which workflows get one.

## Try it

Change `ui.color` or `ui.message` in `chart/values.yaml` and open a pull request.

The app is [podinfo](https://github.com/stefanprodan/podinfo), and it is only a starting point. Replace it with anything you like.

## Layout

| Path | Content |
| --- | --- |
| `chart/` | The Helm chart of the app |
| `.github/workflows/preview.yml` | Deploys and deletes the previews |
| `.github/workflows/production.yml` | Deploys `main` |
| `.github/workflows/deploy.yml` | The deploy steps that both workflows use |
