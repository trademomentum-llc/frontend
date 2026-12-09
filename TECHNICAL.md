# Technical Notes

## Remediation identity

- Repository: `trademomentum-llc/frontend`
- Base: `main` at `c14fcdcdfe4ad861b34b2c5d310077bf2b4ea17a`
- Local branch: `local/dependency-remediation-20261130`
- Dependabot alert: 58
- Advisory: `GHSA-g3hv-75wg-m249` / `CVE-2026-118764`
- Manifest: `package-lock.json`
- Dependency scope: development

## Environment

Local verification used Node 24.22.1, npm 11.12.1, and Git 2.54.0. The repository CI workflow uses Node 22 and npm. The resolved `minimatch` 11.0.9 engine requirement (`20 || >=22`) is compatible with CI.

## Commands and observed results

| Command | Before | After |
| --- | --- | --- |
| `npm ci` | Exit 0; 7 moderate vulnerabilities | Exit 0; 0 vulnerabilities |
| `npm audit --json` | Exit 1; 7 moderate, 0 high, 0 critical | Exit 0; all severity counts 0 |
| `npm audit fix` | Not applicable | Exit 0; 1 package added, 15 changed, 0 vulnerabilities |
| `npm ls typescript-eslint @typescript-eslint/typescript-estree minimatch --all` | `typescript-eslint` 8.62.1; nested `minimatch` 10.2.5 | `typescript-eslint` 8.74.0; nested `minimatch` 11.0.9 |
| `npx tsc --noEmit` | Exit 0 | Exit 0 |
| `npm run build` | Exit 0 | Exit 0 |
| `npm run lint` | Exit 1; 11 pre-existing errors | Exit 1; same 11 errors |

`package.json` has no test script. No production source changed, so there was no production behavior implementation requiring TDD.

## Change inventory

- `package-lock.json`: npm-generated, scoped toolchain resolution update; 90 insertions and 76 deletions before documentation changes.
- `.gitignore`: repository-local `!AGENTS.md` and `!REQUIREMENTS.md` exceptions for machine global ignores.
- Root project documentation: added and synchronized for this remediation.

## Residual technical observations

- ESLint still reports 11 existing errors in application source; typecheck and build pass, and the lint failure predates this remediation.
- Vite reports that the main JavaScript chunk exceeds 500 kB after minification. This is a performance warning, not a dependency audit finding.
- npm reports a machine-level unknown `allow-scripts` configuration warning and a Recharts 2 deprecation warning. Neither is a current medium-or-higher vulnerability.
- Remote Dependabot state cannot change from this uncommitted local working tree.
