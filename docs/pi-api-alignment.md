# pi extension API alignment

How this extension's use of pi's extension API relates to the documented contract, and which exact
versions that was established against.

| Component | Tested version | Recorded in |
|---|---|---|
| `@earendil-works/pi-coding-agent` | **1.11.0** | `PI_API_SNAPSHOT` in `src/index.ts` |
| `@earendil-works/pi-schema` (tool validation) | ships with pi 1.11.0 | this file (notes below) |
| Node | 22.23.2 (tested); floor 22.19, the floor pi itself requires | `package.json` `engines`, README *Install* |
| DeepSeek Search & Fetch API | docs snapshot 2026-12-23 | `DOCS_SNAPSHOT`; see `docs/docs-alignment.md` |

Last verified **2026-12-23**. Bump a row here, its constant where one exists, and the README
*Install* line in the same commit as the change that depends on it.

## What this extension actually uses

The contract is followed where it is documented, and nothing here calls pi internals:

- `pi.registerTool()` with a hand-written JSON Schema `parameters` object. pi validates any JSON
  Schema; the `typebox` import in the docs is a convenience, and avoiding it keeps the package
  dependency-free.
- `execute(toolCallId, params, signal, onUpdate, ctx)` — the five-argument form.
- `ctx.modelRegistry.getApiKeyForProvider("deepseek")` for credentials, falling back to
  `DEEPSEEK_API_KEY`.
- The `pi.extensions` manifest entry in `package.json`.

It registers no commands, hooks, renderers or UI, so a release that only changes those surfaces
cannot affect this package.

**Out of scope:** DeepSeek's server-side web tools (`deepseek_web_search`, `deepseek_read_url`) in the
Messages, Responses and Chat Completions APIs. The model drives those searches and answers with
citations; this package calls `/v1/tools/search` and `/v1/tools/fetch` directly. Image search is
web-tools-only today, and DeepSeek says the Search API will gain it later — watch that when it lands.

## Notes on the 1.5.x line

1. **Tool validation moved to `@earendil-works/pi-schema` in 1.5.0.** TypeBox features outside JSON
   Schema no longer apply; plain JSON Schema tools now get the same coercion as TypeBox tools
   (numeric strings to numbers, `"true"` to `true`, a single value to a one-item array, `null` in an
   optional property dropped). This package uses only JSON Schema keywords, so nothing was lost, and
   the coercion is a net improvement: `allowed_domains: "example.com"` now arrives as
   `["example.com"]` instead of being rejected.
2. **1.7.x–1.11.0's breaking changes do not touch this package.** They cover install-telemetry removal
   (1.7.0), `getShellConfig()` `commandTransport`, `SessionManager.open()` session-directory semantics
   and the OpenRouter image API rename (1.8.0), and `codemode`'s `reachesTools` returning no tools for
   late-registered tools (1.10.0 — this package registers both tools synchronously in the factory).
   It registers no shell, session, renderer, component, hook or dialog surfaces.
3. **Earlier breaking changes did not apply either**: `render()` returning `readonly string[]` and the
   `blockedKind` dialog option (1.6.x), `after_provider_response` firing for HTTP errors and retries
   (1.6.x), `GrepOperations.readFile` context lines, empty `"tools": []` arrays and markdown-transformer
   options (1.5.2). pi 1.5.1, 1.5.2, 1.6.1, 1.8.0 and 1.11.0 have been verified.
4. **Package changelogs are read from the package root by 1.5.x and later.** `CHANGELOG.md` uses the required
   `## [x.y.z]` headings, so extension updates surface our notes without a `pi.changelogPath` entry.
5. **DeepSeek's 10,000-character query limit.** The 2026-12-23 docs revision raised `query` and
   `ori_question` from 128 to 10,000 characters. `MAX_QUERY_CHARS` and `MAX_ORI_QUESTION_CHARS` follow
   it; the trimming logic is unchanged and simply triggers far later.
6. **Node floor.** pi declares `>=22.19.0`; this package declares the same floor, because it only
   runs inside pi.
