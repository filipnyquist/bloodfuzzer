# bloodfuzzer — design

Date: 2026-12-25
Status: proposed

## Intent

Build `bloodfuzzer`: a daily-driver URL-path fuzzer written in Blood, living in
`../bloodfuzzer`, modeled on ffuf's core workflow. The goal is to replace ffuf
for everyday content discovery: same flag habits and output compatibility where
it matters, strong concurrency/rate control, and a clean Blood codebase that can
grow into autocalibration and an MCP server later.

Basics first. Autocalibration, recursion, alternative fuzz modes, proxy, and
MCP are explicitly later milestones; the architecture should not paint them
into a corner.

## Goals

- Accept ffuf-style single-dash flags for the core path-fuzzing workflow.
- Run at useful speed with exact global `-rate` limiting and `-t` concurrency.
- Produce correct, script-friendly results: ffuf-compatible `-json` NDJSON,
  plus human output and `-o` report files.
- Be reliable on real targets: timeouts, request errors, Ctrl-C, partial
  results, large wordlists.
- Keep the engine independent of CLI/stdout so a future MCP server and
  autocalibration reuse the same core.

## Non-goals (v1)

- Interactive console, color styling, progress bars.
- vhost/param modes, multiple wordlists, `-mode`, `-request` raw files,
  `-input-cmd`, encoders, `-D`, `-e` extensions.
- Proxy, auth helpers, recursion, regex matchers/filters, time matchers,
  `-k` skip-TLS-verify, autocalibration, MCP.
- Windows-specific behavior beyond what Blood already supports.

## Anti-goals

- Not a shell wrapper around ffuf/curl; HTTP and scheduling are Blood.
- No `unsafe`, no FFI, no new non-Blood tooling scripts.
- No quietly divergent flag semantics. Where ffuf behavior is reproduced
  (counts, JSON keys, matcher combination), match it; where a feature is
  absent, omit its flag from `--help` rather than accepting a no-op.
- No unbounded buffering of wordlists or all request results. Wordlists stream;
  only matched results (and a capped error detail list) are retained for the
  report.

## Constraints

- Blood is pre-alpha; the project is a standalone Blood package with zero
  `unsafe`.
- `pkg/http` is the only real HTTP client available. Its TLS/crypto is
  pre-alpha/unaudited, its dialer is IPv4-only, and it has no obvious
  skip-certificate-verification knob; `allow_http` and `allow_private_ips`
  default to `false` and must be enabled for ordinary pentest targets.
- v1 targets the current public `pkg/http`/`pkg/tls` APIs. If the milestone 0
  spike shows a public API gap blocks a v1 guarantee (cancellation, per-host
  connection cap, timeout behavior), a minimal additive change in the Blood
  repo is allowed: separate focused commit with tests in Blood, and
  bloodfuzzer pins that commit/rev (or a local `.Path` during development).
  Guarantees are not silently relaxed; if a gap is too deep to fix cheaply,
  it is surfaced before milestone 2 rather than worked around.
- This document is the authoritative behavior contract; ffuf's documented
  JSON keys, default matcher, and word/line counts are the compatibility
  reference, not a specific ffuf release or source port.
- No existing MCP server in the Blood tree; `pkg/jsonrpc` plus stdio or
  `pkg/http` is the natural future base.
- Build/test workflow follows the Blood skill (`blood test` inner loop,
  `blood check` + `blood lint` finish gate).

## Approaches considered

1. **ffuf-compatible CLI over a Blood core (chosen).** Single binary accepting
   ffuf's core flags and defaults; internal modules separate CLI/config,
   engine, HTTP transport, matching, and output. Existing habits and scripts
   carry over, and the engine is reusable for MCP/autocalibration.
2. **Clean-slate long-flag CLI.** `--url`, `--wordlist`, `--threads`, etc.
   Nicer help, but loses drop-in daily-driver ergonomics.
3. **Accept both spellings.** Double surface, precedence questions, more tests;
   not worth it for v1.

Engine choice (our call): a bounded worker pool over a streaming wordlist
queue with a shared pacer and `pkg/http` `Client.Reactor` keep-alive client.
`execute_all` batching was rejected because rate pacing, cancellation, streaming
results, and future autocalibration need per-request control.

## v1 CLI

Required: `-u URL` (containing `FUZZ`) and `-w FILE` (optionally
`FILE:KEYWORD`; default keyword `FUZZ`).

| Flag | Meaning | Default |
|---|---|---|
| `-u` | Target URL template; `FUZZ` is replaced | required |
| `-w` | Wordlist path (`FILE` or `FILE:KEYWORD`) | required |
| `-X` | HTTP method | `GET` |
| `-H` | Header `Name: Value`; repeatable | none |
| `-b` | Cookie header value | none |
| `-d` | Request body template | empty |
| `-t` | Worker concurrency | `40` |
| `-rate` | Global requests/sec cap; `0` = unlimited | `0` |
| `-timeout` | Per-request timeout in seconds | `10` |
| `-mc` `-ms` `-mw` `-ml` | Status/size/words/lines matchers | default status matcher |
| `-fc` `-fs` `-fw` `-fl` | Status/size/words/lines filters | none |
| `-mmode` | Matcher combination: `or` / `and` | `or` |
| `-fmode` | Filter combination: `or` / `and` | `or` |
| `-json` | NDJSON result lines on stdout | off |
| `-o` | Report file path | none |
| `-of` | Report format: `json` / `csv` (requires `-o`) | `json` |
| `-s` | Silent: suppress banner and summary | off |
| `-V` | Version | — |

`-h`/`--help` comes from the CLI layer. Numeric matcher/filter specs accept
comma-separated values and inclusive `a-b` ranges (e.g. `200,300-304`). Invalid
specs fail before any request is sent.

Keyword substitution is literal string replacement of every occurrence of the
keyword in the URL, `-d` body, and `-H` values; values are not percent-encoded
in v1 (`a/b` becomes a nested path, `?`/`#` affect URL structure; encoders are
a later milestone). `-b` sets `Cookie`. If `-d` is present and no
`Content-Type` header was given, set `application/x-www-form-urlencoded`.
URL must start with an `http://` or `https://` scheme (case-insensitive) and have a non-empty host.

Requests carry only the user's `-H` headers, `-b` cookie, the automatic
`Content-Type` above, and headers `pkg/http` itself writes: Host,
Content-Length/Transfer-Encoding, Connection, and its defaults
`User-Agent: blood` and `Accept: */*` unless the user overrides them via
`-H`. No `Accept-Encoding` is sent. `Host`, `Content-Length`, and
`Transfer-Encoding` cannot be set via `-H` (config error). Custom request
control is exactly `-H`, `-b`, `-X`, and `-d`.

## Request and response semantics

- Redirects are not followed by default (3xx status/location are reported).
- No retries in v1.
- Response body is read up to 8 MiB (`pkg/http` default). Body bytes are what
  metrics and output describe.
- Metrics match ffuf's definitions for script compatibility:
  - `length` = response body byte count
  - `words` = count of `' '` bytes + 1
  - `lines` = count of `'\n'` bytes + 1
- Default matcher (only when no matcher flag is given): status in
  `200-299,301,302,307,401,403,405,500`.
- If any matcher flag is given, those matchers replace the default set.
  Matchers combine by `-mmode` (OR default: any matches). Filters combine by
  `-fmode` (OR default: any matches excludes the result).
- Network failures and timeouts are counted as errors, not matched results.
- `-json` result objects use ffuf-compatible keys: `input` (object mapping
  keyword to substitution), `position`, `status`, `length`, `words`, `lines`,
  `content-type`, `redirectlocation`, `url`, `duration` (nanoseconds), `host`.
  `position` is the zero-based index of the input among the wordlist entries
  actually processed (empty lines skipped before assignment). `content-type`
  and `redirectlocation` are empty strings when the response header is absent;
  `host` is the URL's host (port included when non-default). `duration` is the
  per-request wall time in nanoseconds, matching ffuf's Go duration encoding.

## Engine

- Wordlist is streamed in chunks from the file; lines split on `\n`, trailing
  `\r` stripped, empty lines skipped. An empty file or one with no valid
  lines fails clearly (nonzero exit). Malformed UTF-8 lines are skipped and
  reported as a stderr warning even in silent mode.
- A streaming reader feeds bounded batches of wordlist lines (batch size
  `clamp(threads * 4, 64, 4096)`) so memory stays flat on large wordlists.
  Each batch runs through `std.tasks.for_n_bounded` with concurrency
  `min(threads, batch.len(), 64)` — 64 is the `std.tasks` combinator cap;
  `-t` above 64 is clamped with a stderr warning; workers acquire a rate slot,
  build and send the request, evaluate metrics/matchers/filters, and return
  outcomes.
- Rate gate: one shared pacer across workers. With `-rate N > 0`, requests are
  spaced at least `1/N` seconds apart (smooth pacing, burst 1) using a small
  mutex-guarded slot pacer (equivalent to a burst-1 token bucket); `-rate 0`
  skips it. The spacing math is pure and unit-tested; the live layer sleeps
  with the cancellable task sleep.
- Cancellation: SIGINT/SIGTERM triggers a shared cancel token; workers stop
  pulling new jobs, in-flight requests are cancelled where `pkg/http` supports
  it, partial results are flushed, and the `-o` report is written if requested.
  Exit `130` on SIGINT, `143` on SIGTERM.
- HTTP transport wrapped behind a small internal interface
  (`send(request) -> response | error`) so the engine can be tested with a
  scripted fake and the backend can evolve independently.
- `pkg/http` `Client.Reactor` configuration: `allow_http: true`,
  `allow_private_ips: true`, per-host connection cap at least `threads`,
  idle pooling enabled. Per-request timeout maps `-timeout` to the request's
  total/phase timeouts. Request-scope cancellation is wired to the cancel
  token.
- Result ordering: work runs in bounded batches (`for_n_bounded` over a
  streaming wordlist chunk); live output is emitted in batch/input order rather
  than completion order, and report results are sorted by `position`.

## Output

- Default human mode: result lines on stdout in ffuf-like form
  (`<input>  [Status: ..., Size: ..., Words: ..., Lines: ..., Duration: ...]`);
  banner/config and final summary (requests, matches, errors, elapsed,
  req/s) on stderr so stdout stays pipe-clean. `-s` suppresses stderr banner
  and summary.
- `-json`: stdout is pure NDJSON (one result object per matched response);
  diagnostics and summary go to stderr. No banner.
- `-o FILE` report: written atomically at the end (and on graceful signal).
  Only matched results are retained in memory for the report; filtered
  responses are discarded as they stream through. Error details are capped at
  1,000 entries (exact counts remain in `stats`; `errors_truncated: true` when
  the cap was hit). JSON report:
  `{ "schema_version": 1, "tool": "bloodfuzzer", "version": "...",
  "config": { ... }, "stats": { requests, matches, filtered, errors,
  elapsed_ms, errors_truncated }, "results": [ ... ],
  "errors": [ { input, url, message } ] }`.
  CSV report columns: `input,url,status,length,words,lines,content-type,
  redirectlocation,duration`.
- Errors: counted; verbose detail not in v1. A startup/config error exits
  nonzero with a clear message; a completed run exits `0` even with zero
  matches.

## Code shape

```
main.blood        entry, host/services provisioning, signal wiring, exit codes
cli.blood         ffuf-style option parsing, validation, help/version
config.blood      normalized Config, Matcher/Filter specs, keyword template
wordlist.blood    streaming line reader, input expansion
engine.blood      worker pool, rate pacer, cancellation, event stream
transport.blood   pkg/http client wrapper, send + error mapping
metrics.blood     size/words/lines calculation
match.blood       range parser, matcher/filter evaluation
output.blood      human/NDJSON/CSV/JSON report formatting
```

MCP/autocalibration forward-compatibility: `engine.run(config, sink)` reports
events (`Result`, `Error`, `Finished`) through a sink abstraction; CLI output
is one sink. A future `mcp` subcommand wraps the same engine over JSON-RPC
stdio, and autocalibration plugs in as an evaluator stage before matching.

ffuf flags are single-dash multi-character tokens (`-rate`).
`std.cli` supports exact-token aliases; if a spelling cannot be expressed
directly, normalize ffuf-style tokens in `cli.blood` before `std.cli` parsing
while keeping help/error text in ffuf spellings.

## Testing strategy

- Unit: range/matcher/filter parser and evaluation (defaults, ranges, AND/OR,
  invalid specs, ffuf word/line count edge cases).
- Unit: keyword substitution in URL/body/headers; header/cookie/body building.
- Unit: streaming wordlist over long lines, CRLF, empty lines, missing file,
  large files bounded memory.
- Unit: output schemas (NDJSON keys, report JSON `schema_version: 1`, CSV
  escaping, silent/JSON stream purity).
- Engine with fake transport + deterministic tasks: every input processed
  exactly once, matching/filtering, error counting, cancellation stops
  promptly, rate pacer spacing with injected clock, no unbounded queues.
- Live HTTP: local test server (or `http.Client.Stub`) verifying method,
  headers, body, path substitution, redirect non-follow, timeout mapping.
- CLI: each flag/default/validation error and help/version.
- Golden tests are derived from this document's stated schemas and
  compatibility rules; no ffuf source is ported or pinned as an oracle.
- Finish gate: `blood check`, `blood lint`, release build; manual smoke
  against a real HTTPS target (and a local HTTP target) to validate `pkg/http`
  TLS behavior in practice.

## Milestones

0. **Bootstrap + feasibility spike.** Create Blood package at `../bloodfuzzer`
   with `http`/`tls`/`ratelimit` deps and grants; verify `pkg/http` reactor
   against a local HTTP server and a real HTTPS endpoint. Note any TLS gaps.
1. **Core logic with fake transport.** CLI/config, templates, wordlist,
   metrics/matchers/filters, human + NDJSON output, unit-tested end to end.
2. **Live engine.** Worker pool, pacer, `pkg/http` backend, cancellation,
   report files, CSV, signals.
3. **Hardening.** Full tests, real-target checks, README with flag reference
   and examples, lint/check/build.

## Later milestones (not v1)

Autocalibration (`-ac` and friends), TLS skip-verify (`-k`) and IPv6 if needed,
recursion, vhost/param modes, raw requests, proxy/auth, regex/time
matchers/filters, multiple wordlists, MCP server wrapping the engine.

## Open risks

- `pkg/http` TLS may fail against some real HTTPS targets; no skip-verify.
  Mitigation: milestone 0 spike; keep transport isolated; contribute minimal
  `pkg/tls`/`pkg/http` fixes or file Blood issues if blocked.
- `Client.Reactor` connection/timeout/cancellation behavior under load must be
  verified in the spike; if the reactor is unsuitable, `ClientFetch` is the
  fallback but loses keep-alive.
- Signal/cancellation wiring across `std.sys.Signals`, task scope, and
  `pkg/http` needs early verification in milestone 2.
- `std.cli` rendering of single-dash multi-character ffuf flags needs a quick
  check; fallback is thin argv normalization.
