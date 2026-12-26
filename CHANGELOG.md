# Changelog

## Unreleased — 2026-11-30

### Security

- Remediated Dependabot alert 58 (`GHSA-g3hv-75wg-m249`, `CVE-2026-118764`) locally by updating the locked `typescript-eslint` development toolchain from 8.62.1 to 8.74.0 and its nested `minimatch` from 10.2.5 to 11.0.9.
- Cleared all seven moderate entries in the full npm audit; final audit reports zero vulnerabilities.
- Made no application source or direct dependency-manifest changes.

### Documentation

- Added root agent, requirements, design, technical, changelog, and task-tracking documents.
- Added repository-local Git ignore exceptions so `AGENTS.md` and `REQUIREMENTS.md` remain trackable despite machine global ignores.

### Verification

- `npm ci`: passed.
- `npm audit --json`: passed with zero findings.
- `npx tsc --noEmit`: passed.
- `npm run build`: passed.
- `npm run lint`: unchanged pre-existing failure with 11 errors; not addressed in this scoped security change.
