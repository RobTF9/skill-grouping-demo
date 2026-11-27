---
name: ci-status
description: Report the status of the CI run for a branch. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error. Say which jobs passed, which jobs failed, which jobs did not start, and which step of each failed job has the error.
---

# CI status

Find the latest CI run for the branch, then report its status and the failed jobs.

## Get the run

```bash
curl -s -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/acme/app/actions/runs?branch=$BRANCH&per_page=1"
```

Report the status, the duration and the name of each failed job.
