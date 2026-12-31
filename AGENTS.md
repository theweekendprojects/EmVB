# AGENTS.md — EmVB

Notes for agents and maintainers. The README is for users.

## Repo automation (GitHub)

- **Dependabot** (`.github/dependabot.yml`): weekly grouped update PRs for packages and GitHub Actions, plus security
  alerts and security-fix PRs (repo settings). A security fix for a deep transitive package often fails with
  `update_not_possible` when its parent pins it; that is expected, not a broken setup.
- **Auto-merge** (`.github/workflows/dependabot-auto-merge.yml`): patch updates, and minor updates of dev
  dependencies, merge by themselves once the required checks on `main` pass. Majors, runtime/peer minors and
  Actions minors wait for a human. Branch protection on `main` lists the required checks; if a CI job is renamed
  (or a matrix value changes), update that list or auto-merge waits forever.
- **CodeQL** (GitHub default setup, no file) and **zizmor** (`.github/workflows/zizmor.yml`, workflow security):
  findings land in the Security tab and on PRs. Neither blocks a merge.
