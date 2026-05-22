# Dependabot uv-updater: grouped security-update name-matching check

Minimal reproduction probe for Dependabot's `uv` ecosystem support —
testing whether the same grouped security-update name-casing bug
observed in the `pip` ecosystem (Poetry-managed project) also affects
uv-managed Python projects.

The advisory used is **GHSA-2h4p-vjrc-8xpq / CVE-2026-44307** — Mako
path traversal, affects `Mako <= 1.3.11`, patched in `1.3.12`. The
GHSA record stores the package name as `"Mako"` (capital M). uv's
lockfile normalizes per PEP 503 and stores the package as `mako`
(lowercase).

## What this repo contains

- `pyproject.toml` — pins `mako==1.3.11` as a direct dependency.
- `uv.lock` — uv-generated lockfile with `name = "mako"` and
  `version = "1.3.11"`.
- `.github/dependabot.yml` — `package-ecosystem: "uv"` with daily
  scheduling and a `groups: applies-to: security-updates` block whose
  pattern matches every dependency. `open-pull-requests-limit: 0`
  disables regular version-update PRs but does **not** affect security
  updates.

## What we're testing

Given a vulnerable lockfile entry and a grouped security-updates
configuration, does Dependabot's `uv` ecosystem:

- **(a)** open a security PR bumping `mako` to `1.3.12` (i.e. it
  normalizes names correctly), or
- **(b)** silently mark the group as having no matching dependencies
  (i.e. the same case-sensitive matching bug observed in the `pip`
  grouped path)?

## Reproduction

1. Fork or recreate this repo on a GitHub account with Dependabot
   alerts enabled.
2. Confirm an alert is created for `mako 1.3.11` referencing
   GHSA-2h4p-vjrc-8xpq.
3. Wait for the first daily Dependabot security run.
4. Check `gh pr list` and the job log under *Insights → Dependency
   graph → Dependabot* (or `https://github.com/<owner>/<repo>/network/updates`).
   Look for either the `Starting grouped update job` →
   `Updating mako ...` happy path, or the
   `Skipping update group ... as it does not match any allowed
   dependencies` warning that indicates the bug is present here too.

## Why this matters

If the bug reproduces on `uv`, it likely lives in a code path that's
shared across Python ecosystems in dependabot-core (the grouped-update
filter that resolves advisory names against the snapshot). If `uv`
behaves correctly, the bug is specific to the pip ecosystem's grouped
implementation. Either result narrows the search for a fix.
