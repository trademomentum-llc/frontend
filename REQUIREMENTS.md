# Requirements

## Objective

Remediate every current medium-or-higher npm audit finding and Dependabot alert for `trademomentum-llc/frontend` with the smallest safe local dependency change and no unrelated upgrades.

## Functional requirements

1. Preserve all application behavior and public interfaces.
2. Resolve open Dependabot alert 58 (`GHSA-g3hv-75wg-m249`, `CVE-2026-118764`) affecting `minimatch` in `package-lock.json`.
3. Resolve every additional moderate, high, or critical finding reported by the current full `npm audit` against the default branch dependency graph.
4. Keep `main` and remote repository state unchanged during local remediation.
5. Avoid broad updates; limit changes to the vulnerable development-toolchain dependency chain and required project documentation.
6. Preserve a valid, complete npm lockfile that supports reproducible `npm ci` installation.
7. Keep `AGENTS.md` and `REQUIREMENTS.md` visible to Git despite machine-level global ignore rules.

## Acceptance criteria

| Criterion | Local result |
| --- | --- |
| Owned, non-fork repository and live alert verified | Pass |
| Existing PRs assessed for an adequate non-duplicative fix | Pass; PRs 11 and 12 are not viable |
| Vulnerable `minimatch` 10.2.5 replaced by a patched release | Pass; 11.0.9 |
| Full audit contains no medium-or-higher findings | Pass; zero vulnerabilities of any severity |
| Clean install succeeds | Pass; `npm ci` |
| Typecheck and production build succeed | Pass |
| No production source or manifest changes | Pass |
| Required documentation present and tracked by Git | Pass after local ignore exception |

## Boundary

These results describe the local working tree only. The remote alert remains open until a reviewed remote change lands and GitHub re-evaluates it. No commit, push, pull request mutation, alert mutation, or settings change is part of this task.
