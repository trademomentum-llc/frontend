# Frontend Agent Guide

## Purpose

This repository contains the client-facing React, TypeScript, Tailwind CSS, and Vite frontend. Keep changes small, reproducible, and grounded in repository files and current tool output.

## Dependency and security work

- Treat `package.json` and `package-lock.json` together as the dependency source of truth; use npm and preserve lockfile version 3.
- Verify live advisory and audit data before changing dependencies. Do not infer vulnerability status from package age or version alone.
- Prefer the smallest upstream-supported release within existing semver ranges. Avoid unrelated upgrades, broad regeneration, and overrides when a compatible direct toolchain update resolves the finding.
- Run `npm ci` after lockfile edits, then run the full `npm audit`. A clean install and zero medium-or-higher findings are required for dependency remediation.
- Do not claim a remote Dependabot alert is resolved until the fix has landed remotely and GitHub has updated the alert.

## Validation

Run the relevant checks for each change:

```sh
npm ci
npm audit
npx tsc --noEmit
npm run build
npm run lint
```

There is currently no automated test script. Use test-driven development for any production behavior change: add a meaningful failing test first, then make it pass without changing the test to accommodate the implementation. Dependency-only changes require the install, audit, typecheck, and build checks above.

## Documentation and scope

Keep `AGENTS.md`, `REQUIREMENTS.md`, `DESIGN.md`, `TECHNICAL.md`, `CHANGELOG.md`, and `TODO.md` synchronized with the work as it occurs. Preserve existing application behavior and record pre-existing failures separately rather than hiding or expanding scope to fix them.
