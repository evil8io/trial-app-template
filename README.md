# Demo app

With this repository, you deploy a small web app to a Kubernetes cluster. You can test each change in a preview before you merge it. You do not need a cluster credential, because the workflows log in with [drover-login-action](https://github.com/evil8io/drover-login-action).

## Usage

| Action | Result |
| --- | --- |
| Open a pull request | A workflow deploys a preview. The URL is in a comment on the pull request. |
| Push a commit to the pull request | The workflow updates the preview. |
| Merge or close the pull request | The workflow deletes the preview. A merge also deploys the production app. |
| Push to `main` | A workflow deploys the production app. The URL is in the summary of the workflow run. |
| Run the workflow `production` | The workflow deploys the production app without a new commit. |

In a new repository, the production app does not exist yet. Run the workflow `production` to create it.

GitHub does not start the workflow for a pull request with a merge conflict, or with `[skip ci]` in its last commit message. If you close such a pull request, delete the namespace `<repository>-pr-<number>` in Rancher.

## Example

1. Create a branch.
2. Change `ui.color` in `chart/values.yaml`, for example to `"#d32f2f"`.
3. Open a pull request.
4. Open the URL in the comment to see the new color.
5. Merge the pull request to change the production app.

The app is [podinfo](https://github.com/stefanprodan/podinfo). To deploy your own app, replace the chart in `chart/`.
