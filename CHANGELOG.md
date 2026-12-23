# Changelog

All notable changes to this extension are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-23

### Changed

- Adapted to DeepSeek's 2026-12-23 docs revision: `query` and `ori_question` are now limited to
  **10,000** Unicode characters, up from 128. `MAX_QUERY_CHARS` and `MAX_ORI_QUESTION_CHARS` follow
  it, error messages and the tool parameter descriptions use the constants, and the trimming logic is
  unchanged — it simply triggers far later. Verified live: a 238-character query is accepted
  untrimmed. `DOCS_SNAPSHOT` moves to 2026-12-23.
- Re-verified against pi **1.11.0** (was 1.8.0). The only breaking change in the span is 1.10.0
  (`codemode`'s `reachesTools` returns no tools for tools registered late); both tools here register
  synchronously in the factory. `PI_API_SNAPSHOT` moves to 2026-12-23.

## [0.1.10] - 2026-12-07

### Changed

- Re-verified against pi **1.8.0** (was 1.6.1). Its breaking changes — install-telemetry removal
  (1.7.0), `getShellConfig()` `commandTransport`, `SessionManager.open()` session-dir semantics and
  the OpenRouter image API rename (1.8.0) — touch no surface this package uses. `PI_API_SNAPSHOT`
  moves to 2026-12-07.
- Re-checked DeepSeek's Search & Fetch documentation (`DOCS_SNAPSHOT` → 2026-12-07). The API contract is
  unchanged; the billing prose now separates server-side tool searches (not billed, model tokens only)
  from direct client calls to these APIs (billed at $0.75 per 1,000), which is our path. No runtime
  change.

## [0.1.9] - 2026-11-16

### Changed

- Re-verified against pi **1.6.1** (was 1.5.2). `PI_API_SNAPSHOT`, the register row and the README
  requirement move to it. The 1.6.x breaking changes (`render()` returning `readonly string[]`,
  `after_provider_response` firing for HTTP errors and retried attempts, the `blockedKind` dialog
  option) do not touch any surface this package uses. No runtime change.

## [0.1.8] - 2026-11-16

### Changed

- Re-validated DeepSeek's Search & Fetch documentation (`DOCS_SNAPSHOT` → 2026-11-12). Request and
  response schemas, operators, limits, error taxonomy, price and QPS are unchanged. The one docs change
  is the billing note: the temporary free window is gone, and Search/Fetch calls triggered through
  DeepSeek Harness, Claude Code or Codex are now billed per successful request like direct calls.
- The same revision added **server-side web tools** (`deepseek_web_search`, `deepseek_read_url`, with
  image search) in DeepSeek's Messages, Responses and Chat Completions APIs. This package wraps the
  direct Search & Fetch APIs and does not use them; the README and the pi API register now state that
  boundary.

### Fixed

- The pi API register's Node-floor note and the docs test name still named 1.5.1 after the 0.1.7
  re-verification; both now refer to the tested release generically so a future bump cannot leave them
  behind.

## [0.1.7] - 2026-11-12

### Changed

- Re-verified against pi **1.5.2** (was 1.5.1). `PI_API_SNAPSHOT`, the register row and the README
  requirement move to it; 1.5.2's breaking changes (grep context lines, empty `tools` arrays,
  markdown-transformer options) do not touch any surface this package uses. No runtime change.

## [0.1.6] - 2026-11-06

### Added

- `docs/pi-api-alignment.md`: a tested-version table recording the pi release (`1.5.1`) and Node
  version this package is verified against, pinned by `PI_API_SNAPSHOT` and a docs test so the claim
  cannot drift from the code.

### Changed

- `engines.node` raised to `>=22.19`, matching pi 1.5.1's own floor. The README now states the pi
  version it was tested with.

## [0.1.5] - 2026-11-06

### Fixed

- Over-length queries no longer lose their filters. Trimming keeps `allowed_domains`, `blocked_domains`,
  `lang` and `recency` and removes trailing words instead; a filter set that leaves no room for search
  text fails before the request rather than sending the query with those filters stripped.

## [0.1.4] - 2026-10-30

### Added

- Test coverage for previously unpinned behaviour: the API request is sent with `redirect: "error"` so
  a redirect is not followed (register item 15), upstream error text is sliced to 400 characters
  (register item 22), Fetch output truncation and the `max_chars` upper clamp, the `retry-after` delay
  and its 5 second cap, and rejection of domain filters that would rewrite the query structure.

### Changed

- Documentation overhaul. The README is now strictly for users of the extension: what the tools do,
  when to use them, parameters, cost, observable behaviour and troubleshooting. The list of deliberate
  differences from DeepSeek's API moved to `docs/docs-alignment.md`. Contributor, architecture and
  release material moved to `AGENTS.md` (`CONTRIBUTING.md` now points there), including the corrected
  release recipe with annotated tags. This changelog moved to the Keep a Changelog format.
- Package metadata: the npm description and keywords were rewritten, `files` now also ships `docs/`,
  `AGENTS.md` and `CONTRIBUTING.md` so the deviation register and contributor guide travel with the
  package, `author.name` is `DumbMice`, and the `LICENSE` copyright holder changed to `DumbMice` to
  match.

### Fixed

- The contributor release recipe paired `git tag` with `git push --follow-tags`, which pushes only
  annotated tags, so the documented steps would not have published anything. The recipe now creates an
  annotated tag after the version bump.

## [0.1.3] - 2026-10-30

### Changed

- README kept user-facing: development and release instructions moved to `CONTRIBUTING.md`, with a
  single pointer left behind.

## [0.1.2] - 2026-10-30

### Changed

- README documents the release path: trusted publishing through GitHub OIDC, no `NPM_TOKEN`,
  automatic provenance, the tag/version guard, and the option to disallow token publishing.

## [0.1.1] - 2026-10-30

### Changed

- Documentation only: install command moved up, sample output reflowed, README badges added (a
  downloads badge is deferred until the package has statistics).

## [0.1.0] - 2026-10-30

Published at $0.00075 per billable request for both Search and Fetch; failures, timeouts and empty
results are not billed. Validated against the DeepSeek API documentation as of 2026-10-30.

### Added

- `deepseek_search` and `deepseek_fetch`, over `POST /v1/tools/search` and `POST /v1/tools/fetch`.
- Search parameters: `count` (1–50), `ori_question`, `need_content`, `localization`,
  `allowed_domains`, `blocked_domains`, `lang`, `recency`. Fetch parameters: `url`, `max_chars`.
- Result metadata: publication date, authority tier, rerank score and site name, with `site_icon`,
  mapped results and run metadata in `details`.
- Client-side trimming of over-length queries, reporting every removal.
- Retries for `408`, `429`, any `5xx`, network failures and timeouts, three attempts, with
  `retry-after` honoured up to 5 seconds.
- `deepseek_fetch` rejects local and private targets and never unescapes inside code.


[Unreleased]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.10...v0.2.0
[0.1.10]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/DumbMice/pi-deepseek-websearch/compare/v0.1.1...v0.1.2
[0.1.1]: https://www.npmjs.com/package/@dumbmice/pi-deepseek-websearch/v/0.1.1
[0.1.0]: https://www.npmjs.com/package/@dumbmice/pi-deepseek-websearch/v/0.1.0
