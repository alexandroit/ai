# Changelog

All notable changes to the Stackline AI package family are documented here.

## 2026-12-23

- `@stackline/ai-rag-postgres` 0.0.8: `pg` and `@types/pg` resolve to the December security releases `@stackline/pg` 1.0.7 and `@stackline/types-pg` 1.0.5 (previously 1.0.0).
- `@stackline/ai-ui` 0.0.9: `@stackline/multiselect` 1.1.8 (previously 1.1.3).
- `@stackline/ai`, `@stackline/ai-server`, `@stackline/ai-ollama` and `@stackline/ai-memory-sqlite` 0.0.7, and the unscoped `ai-memory-sqlite`, `ai-ollama` and `ai-rag-postgres` 0.0.5 entry points, move with them; their code is unchanged.
- Development and example dependencies moved to fixed releases; none of them ship in the packages: `vite` 8.3.8 (CVE-2026-112942, CVE-2026-112943, CVE-2026-112944, CVE-2026-112945, CVE-2026-112946, CVE-2026-112947, CVE-2026-140097), `@vitest/mocker` 4.1.12 (CVE-2026-112949, CVE-2026-112950), `body-parser` 2.4.0 (CVE-2026-111181), `proxy-addr` 2.0.8 (CVE-2026-90711), `qs` 6.17.1 (CVE-2026-110816), `source-map-js` 1.2.2 (CVE-2026-93749).
- CI and release builds run on the Node.js 24.24.0 and 22.24.0 security releases.
- `pnpm audit` of the workspace reports 0 vulnerabilities (previously 13).

## 2026-09-28

- Updates only the Express example's qs lock resolution from 6.15.2 to 6.16.0, fixing GHSA-x5fp-wj9c-mxmx and GHSA-4mjr-xmp4-gh2g; qs is not shipped in the library packages.

- Publishes the existing server/provider/UI security hardening in the next scoped patches.
- Adds the three existing unscoped adapter entry points to the same source-controlled release pipeline.
- Standardizes package discovery metadata, documentation, compatibility tables, and community links.
- Pins release packaging to official Node.js 24.20.0, npm 11.19.0, and pnpm 11.22.0; registry checks fail closed unless the requested version returns E404.

- Replaces path-normalization regular expressions with linear scanners in the
  HTTP server and Ollama provider.
- Reworks safe HTML rendering as a single-pass allowlist parser that suppresses
  dangerous nested blocks and escapes malformed markup.
- Adds regression coverage for long slash runs and malformed nested HTML.

## 2026-08-20

### @stackline/ai 0.0.3

- Preserved the provider, RAG, memory, and server contracts from `0.0.2`.
- Made emitted ESM declarations compatible with Node16 and NodeNext module resolution.
- Added reproducible release validation and complete package documentation files.

### @stackline/ai-server 0.0.3

- Enforced request limits while streaming the body and return HTTP `413` for oversized payloads.
- Required an explicit model whenever `allowedModels` is configured.
- Rejected invalid wildcard CORS credential configurations and out-of-scope preflight routes.
- Added `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` to JSON responses.

### @stackline/ai-ollama 0.0.3

- Preserved the `0.0.2` provider API and aligned the package with the `0.0.3` core release.

### @stackline/ai-memory-sqlite 0.0.3

- Updated `sql.js` within its compatible `1.x` line.

### @stackline/ai-rag-postgres 0.0.3

- Updated `pg` and its TypeScript declarations within the compatible `8.x` line.
- Published `@types/pg` as a runtime dependency because it is referenced by the public declarations.

### @stackline/ai-ui 0.0.5

- Updated the model picker to `@stackline/multiselect@1.1.3`.
- Preserved the custom-element API, language packs, storage format, and rendering behavior from `0.0.4`.

### Tooling

- Updated pnpm, Vitest, Vite, and safe transitive build dependencies.
- Added pinned GitHub Actions, package artifact checks, installed-consumer tests
  across Node 18 through 24 and TypeScript 5.9 through 6.0, and zero-vulnerability
  audits.
