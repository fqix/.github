# fqix/.github

Shared GitHub Actions workflows for the fqix repositories.

| Workflow | What it does |
|---|---|
| [lgtm.yml](.github/workflows/lgtm.yml) | Prow-style `/lgtm` and `/approve` comments: label, approve as github-actions, wait for the checks and merge (a merge commit) with `MERGE_TOKEN`. The header of the file shows the caller to copy. |

Callers reference `@main`, so a change here reaches every repository at once:
try it on one repository's pull request before relying on it everywhere.
