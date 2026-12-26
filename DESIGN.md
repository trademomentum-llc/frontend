# Design

## Problem decomposition

The single live Dependabot alert and all seven moderate npm audit entries share one root dependency path:

```text
typescript-eslint 8.62.1 (direct development dependency)
  -> @typescript-eslint/typescript-estree 8.62.1
    -> minimatch 10.2.5 (vulnerable: >=7.0.0 <11.0.1)
```

The other six audit entries are dependent packages whose inherited severity disappears when this chain is fixed. They are not independent vulnerabilities requiring separate upgrades.

## Selected remediation

Use npm's non-forced `npm audit fix` resolution. It updates the existing semver-compatible `typescript-eslint` toolchain from 8.62.1 to 8.74.0 in `package-lock.json`. The upstream `@typescript-eslint/typescript-estree` 8.74.0 package explicitly supports `minimatch` `^11.0.1`; npm resolves 11.0.9.

The declared dependency range in `package.json` remains `^8.46.4`, so no manifest edit or new override is needed. The lockfile update also resolves the toolchain's required transitive dependencies, including `brace-expansion`, `semver`, `ignore`, and `@isaacs/nonrecursive-glob-match`.

## Alternatives rejected

- **Global `minimatch` override:** would force a major version on an older consumer instead of using the consumer version designed for it.
- **Adding `minimatch` as a direct development dependency:** would not express the actual ownership of the dependency and would add unnecessary manifest surface.
- **Existing PR 11:** contains malformed JSON and fails clean installation.
- **Existing PR 12:** reduces the lockfile to an invalid one-line state and fails clean installation.
- **Broad `npm update`:** would change unrelated runtime and development packages without security justification.

## Compatibility and validation

The updated toolchain retains support for the repository's TypeScript 5.9 and ESLint 9 versions. Its Node engine range supports the Node 22 CI environment. Clean installation, full audit, typecheck, and production build are the verification gates. No production behavior changes, so no behavior test or red-green implementation cycle is applicable.

Pre-existing lint errors and the large-bundle warning are explicitly outside this dependency-only change.
