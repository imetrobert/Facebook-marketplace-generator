# Last red run in imetrobert/Facebook-marketplace-generator

Written automatically when a workflow fails (shared robot: aiwithrobert-root scripts/red_log.py).
Free Claude: match the error lines below in https://raw.githubusercontent.com/imetrobert/aiwithrobert-root/main/docs/WORKFLOW-ERRORS.md (common errors) and docs/errors/<this repo, lower case>.md there, then answer
with ONE change file or the button to press. If the run below is older than the email Robert got, ask him to paste the lines.

- Workflow: Deploy to GitHub Pages (pages.yml)
- When: 2026-12-04T14:25:48Z  (written 2026-12-04 14:26 UTC)
- Commit: SQL files: explicit Data API grants
- Run page: https://github.com/imetrobert/Facebook-marketplace-generator/actions/runs/47353841886

## Job "deploy" failed at step: Run actions/deploy-pages@v5
Errors reported by GitHub:
```
Error: No artifacts named "github-pages" were found for this workflow run. Ensure artifacts are uploaded with actions/upload-artifact@v4 or later.
Error: No artifacts named "github-pages" were found for this workflow run. Ensure artifacts are uploaded with actions/upload-artifact@v4 or later.
    at getArtifactMetadata (/home/runner/work/_actions/actions/deploy-pages/v5/src/internal/api-client.js:85:1)
    at processTicksAndRejections (node:internal/process/task_queues:104:5)
    at Deployment.create (/home/runner/work/_actions/actions/deploy-pages/v5/src/internal/deployment.js:74:1)
    at main (/home/runner/work/_actions/actions/deploy-p
Fetching artifact metadata failed. Is githubstatus.com reporting issues with API requests, Pages, or Actions? Please re-run the deployment at a later time.
```
Output before the error:
```
```

