# Changelog

## 0.0.7 - 2026-12-23

- Requires `@stackline/ai` 0.0.7. The package code is unchanged.
- Development and example dependencies moved to fixed releases; none of them ship in the package: `vite` 8.3.8 (CVE-2026-112942, CVE-2026-112943, CVE-2026-112944, CVE-2026-112945, CVE-2026-112946, CVE-2026-112947, CVE-2026-140097), `@vitest/mocker` 4.1.12 (CVE-2026-112949, CVE-2026-112950), `body-parser` 2.4.0 (CVE-2026-111181), `proxy-addr` 2.0.8 (CVE-2026-90711), `qs` 6.17.1 (CVE-2026-110816), `source-map-js` 1.2.2 (CVE-2026-93749).
- CI and release builds run on the Node.js 24.24.0 and 22.24.0 security releases.
- `pnpm audit` of the workspace reports 0 vulnerabilities (previously 13).

## 0.0.4 - 2026-09-28

- Standardize npm discovery metadata, documentation, compatibility guidance, and Stackline community links.
- Align internal workspace references with this release while preserving the public API.


- Normalizes configured base paths with a linear scanner, including very long
  leading and trailing slash runs.

## 0.0.3 - 2026-08-20

- Enforces `maxBodyBytes` during stream consumption and returns HTTP `413`.
- Requires an explicit model when `allowedModels` is active.
- Rejects wildcard CORS credentials and preflights outside the configured route.
- Adds no-store and nosniff response headers.
