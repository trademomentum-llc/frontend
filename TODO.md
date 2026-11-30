# TODO

## Dependency remediation handoff

- [ ] Submit the reviewed lockfile and documentation diff through the repository's normal pull-request process; no remote mutation was performed in this local task.
- [ ] After an approved fix lands on `main`, confirm that GitHub automatically closes Dependabot alert 58 and rerun the full audit on the updated default branch.
- [ ] Avoid merging existing PRs 11 or 12 as adequate fixes without repair: PR 11 has invalid JSON, and PR 12 has an invalid lockfile.

## Separate pre-existing maintenance

- [ ] Triage the 11 existing ESLint errors in a dedicated application-quality change with appropriate tests.
- [ ] Evaluate Vite code splitting for the JavaScript chunk larger than 500 kB.
- [ ] Plan the Recharts 2 to 3 migration separately; do not combine that broad upgrade with this security patch.
