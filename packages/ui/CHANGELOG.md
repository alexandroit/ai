# Changelog

## 0.0.9 - 2026-12-23

- `@stackline/multiselect` moves to 1.1.8, its December security release (previously 1.1.3).
- Development and example dependencies moved to fixed releases; none of them ship in the package: `vite` 8.3.8 (CVE-2026-112942, CVE-2026-112943, CVE-2026-112944, CVE-2026-112945, CVE-2026-112946, CVE-2026-112947, CVE-2026-140097), `@vitest/mocker` 4.1.12 (CVE-2026-112949, CVE-2026-112950), `body-parser` 2.4.0 (CVE-2026-111181), `proxy-addr` 2.0.8 (CVE-2026-90711), `qs` 6.17.1 (CVE-2026-110816), `source-map-js` 1.2.2 (CVE-2026-93749).
- CI and release builds run on the Node.js 24.24.0 and 22.24.0 security releases.
- `pnpm audit` of the workspace reports 0 vulnerabilities (previously 13).

## 0.0.6 - 2026-09-28

- Standardize npm discovery metadata, documentation, compatibility guidance, and Stackline community links.
- Align internal workspace references with this release while preserving the public API.


- Hardens safe HTML rendering against nested dangerous tags, malformed markup,
  and sanitization collisions while preserving the public custom-element API.

## 0.0.5 - 2026-08-20

- Updates the model picker to `@stackline/multiselect@1.1.3`.
- Preserves the custom-element API, language packs, storage format, and rendering behavior from `0.0.4`.
