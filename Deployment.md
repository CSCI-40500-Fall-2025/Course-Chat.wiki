## Link to Deployments Section created due to GitHub deployments:

[Deployments](https://github.com/CSCI-40500-Fall-2025/Course-Chat/deployments)

## Permalink to deployment yml:

[YML Deployment](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/5f325d02d38382ee8ebed04b4b1d3a8b6d9f54a9/.github/workflows/cd.yml)

Deployment only commences when CI passes, and CI only commences when there has been a push or pull request to main. It only runs when CI.yml has finished loading shown here:

```yml
on:
  workflow_run:
    workflows: [CI]
    types: [completed]
```

Then checks if it was a success in frontend and backend deploy:

```yml
if: ${{ github.event.workflow_run.conclusion == 'success' }}
```

Finally ONLY when frontend and backend finish it creates the deployment to be added to the deployments section of Github.

```yml
  create-deployment:
    needs: [backend-deploy, frontend-deploy]
    runs-on: ubuntu-latest
    permissions:
      deployments: write
    steps:
      - uses: actions/checkout@v4
      - uses: chrnorm/deployment-action@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          environment: production
          environment-url: https://course-chat-frontend.onrender.com
          description: Render deployment
      - name: Update deployment status (success)
        if: success()
        uses: chrnorm/deployment-status@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          environment-url: https://course-chat-frontend.onrender.com
          state: success
          deployment-id: ${{ steps.deployment.outputs.deployment_id }}

      - name: Update deployment status (failure)
        if: failure()
        uses: chrnorm/deployment-status@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          environment-url: https://course-chat-frontend.onrender.com
          state: failure
          deployment-id: ${{ steps.deployment.outputs.deployment_id }}
```

## Live Link:
(Might be laggy, since backend spins down after inactivity, which can delay requests by 50 seconds or more.)

[Course Chat](https://course-chat-frontend.onrender.com)



