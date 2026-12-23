# Changelog

## 0.0.8 - 2026-12-23

- `pg` now resolves to `@stackline/pg` 1.0.7 and `@types/pg` to `@stackline/types-pg` 1.0.5, their December security releases (previously 1.0.0 for both).
- Requires `@stackline/ai` 0.0.7.
- Development and example dependencies moved to fixed releases; none of them ship in the package: `vite` 8.3.8 (CVE-2026-112942, CVE-2026-112943, CVE-2026-112944, CVE-2026-112945, CVE-2026-112946, CVE-2026-112947, CVE-2026-140097), `@vitest/mocker` 4.1.12 (CVE-2026-112949, CVE-2026-112950), `body-parser` 2.4.0 (CVE-2026-111181), `proxy-addr` 2.0.8 (CVE-2026-90711), `qs` 6.17.1 (CVE-2026-110816), `source-map-js` 1.2.2 (CVE-2026-93749).
- CI and release builds run on the Node.js 24.24.0 and 22.24.0 security releases.
- `pnpm audit` of the workspace reports 0 vulnerabilities (previously 13).

## 0.0.5 - 2026-09-28

- Standardize npm discovery metadata, documentation, compatibility guidance, and Stackline community links.
- Align internal workspace references with this release while preserving the public API.

## 0.0.4 - 2026-08-30

- Preserves the complete `0.0.3` runtime and TypeScript API.
- Resolves `pg` through `@stackline/pg@1.0.0` and `@types/pg` through
  `@stackline/types-pg@1.0.0` using transparent npm aliases.
- Removes the archived `xtend` dependency chain from fresh consumer installs.
- Adds warning, dependency-tree, full-audit, runtime, and TypeScript consumer
  release gates.

## 0.0.3 - 2026-08-20

- Updates `pg` to `8.23.0` and `@types/pg` to `8.23.1`.
- Publishes `@types/pg` as a dependency because the public declarations reference its types.
- Preserves the query, mapping, and retriever contracts from `0.0.2`.
