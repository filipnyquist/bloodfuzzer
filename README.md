<p align="center">
  <img src="assets/logo.svg" width="112" height="112" alt="bloodfuzzer logo">
</p>

<h1 align="center">bloodfuzzer</h1>

<p align="center">
  A fast URL-path fuzzer written in <a href="https://github.com/anomalyco/blood">Blood</a>,
  modeled on ffuf's core workflow.
</p>

<p align="center">
  <a href="https://github.com/filipnyquist/bloodfuzzer/actions/workflows/ci.yml">
    <img src="https://github.com/filipnyquist/bloodfuzzer/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
  <img src="https://img.shields.io/badge/written%20in-Blood-ff2e55?style=flat-square" alt="Written in Blood">
  <img src="https://img.shields.io/badge/version-0.1.0-ff7a45?style=flat-square" alt="Version 0.1.0">
  <img src="https://img.shields.io/badge/status-pre--alpha-8b93a7?style=flat-square" alt="Pre-alpha">
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="bloodfuzzer terminal output with autocalibration">
</p>

> **Pre-alpha:** Blood's TLS and cryptography (`pkg/tls`, `pkg/http`) are unaudited. Do not treat
> this as production security tooling yet.

## Highlights

- **ffuf-style CLI** for content discovery: path templating with `FUZZ`, wordlists, headers,
  cookies, bodies, custom methods, and extension-free single-dash flags.
- **Autocalibration** (`-ac`): probes nonexistent paths before fuzzing, learns soft-404 baselines,
  and filters the noise automatically.
- **Recursion** (`-recursion`): follows discovered directories with a configurable depth and
  `default` (directory redirect) or `greedy` (every match) strategy.
- **Raw request files** (`-request`): replay a saved HTTP request, keeping its method, headers,
  body, and Host while fuzzing the keyword anywhere in the request.
- **Real rate control** (`-rate`) and bounded concurrency (`-t`) across all workers.
- **Matchers and filters** on status, response size, word count, line count, body regex, and
  response duration with ffuf range/operator syntax and `or`/`and` set operators.
- **Machine-friendly output**: pure NDJSON (`-json`), atomic JSON/CSV reports (`-o`/`-of`), and
  ffuf-compatible result keys.
- **Graceful interrupts**: Ctrl-C/SIGTERM cancel in-flight work, flush partial results, and still
  write the report.
- **MCP server** (`bloodfuzzer mcp`): stdio JSON-RPC server exposing a `fuzz` tool for agents, with
  the same validated config, autocalibration, engine, and result schema as the CLI.
- **Pure Blood** implementation with zero `unsafe` and no FFI.

## Build

Requires [Blood](https://github.com/anomalyco/blood) 0.0.22+ and Clang 16+.

```sh
blood pkg lock
blood check
blood lint src
blood test
blood build bloodfuzzer.main -o bloodfuzzer
```

CI runs the same gates on Linux via [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Quick start

```sh
bloodfuzzer -u https://target/FUZZ -w wordlist.txt -t 40 -rate 50 -mc 200,204,301-302
```

Try it against your own target with autocalibration enabled:

```sh
bloodfuzzer -u https://target/FUZZ -w wordlist.txt -ac -rate 40
```

`FUZZ` is replaced literally in the URL, `-d` body, and `-H` header values. `-w FILE:KEYWORD`
changes the keyword (for example `-w paths.txt:WORD`). Empty wordlist lines are skipped; malformed
UTF-8 lines are skipped with a stderr warning. An empty or all-malformed wordlist fails clearly.

Wordlist expansion flags:
- `-e .php,.bak` — for the default `FUZZ` keyword, try each word bare and with each extension
  appended (`admin`, `admin.php`, `admin.bak`). Extensions without a leading dot are normalized.
- `-D` — DirSearch compatibility: replace `%EXT%` (case-insensitive) with each `-e` extension on
  lines that contain it; lines without the placeholder are used as-is.
- `-ic` — ignore comment lines starting with `#` and strip inline ` # ...` comments.

### Recipes

```sh
# Follow a different method and request body
bloodfuzzer -u https://api.example/FUZZ -w names.txt -X POST -H 'Content-Type: application/json' -d '{"name":"FUZZ"}'

# Use a cookie and add a custom header
bloodfuzzer -u https://example/FUZZ -w paths.txt -b 'session=abc123' -H 'X-Scope: audit'

# Hide 403 responses and everything with a 4242-byte body
bloodfuzzer -u https://example/FUZZ -w paths.txt -fc 403 -fs 4242

# Match bodies containing "admin" and durations under 500ms
bloodfuzzer -u https://example/FUZZ -w paths.txt -mr 'admin' -mt '<500'

# Hide responses mentioning "not found" or taking over 2 seconds
bloodfuzzer -u https://example/FUZZ -w paths.txt -fr 'not found' -ft '>2000'

# Write JSON and CSV reports while printing NDJSON to stdout
bloodfuzzer -u https://example/FUZZ -w paths.txt -json -o results.json
bloodfuzzer -u https://example/FUZZ -w paths.txt -s -o results.csv -of csv

# Custom calibration probes instead of the built-in set
bloodfuzzer -u https://example/FUZZ -w paths.txt -acc nope-one -acc nope-two
```

## Autocalibration

`-ac` sends probe requests for paths that almost certainly do not exist before the real run,
learns the target's soft-404 baseline, and applies it as an automatic filter.

Built-in probes are four distinct 24-character values: two random hex strings, a dotfile, and a
trailing-slash directory path. `-acc STR` (repeatable) supplies your own probe values instead and
implies `-ac`; at least two non-empty probes are required.

- Probes go through the same `-X/-H/-b/-d`, TLS, timeout, and `-rate` policy as fuzzing. They do
  not count toward wordlist stats or `-o` results.
- Only probes that succeed and pass your matchers and filters are considered.
- If one exact `(size, words, lines)` signature repeats (unique mode with at least two probes), its
  size becomes the baseline filter. Otherwise the first metric shared by all eligible probes is
  used in order: size, then words, then lines. With fewer than two eligible probes or no stable
  metric, no baseline filter is added.
- The calibrated baseline is evaluated before your own filters and never changes
  `-mc/-fc/-mmode/-fmode`.
- A stderr line reports the result unless `-s` is set, for example:

  ```text
  calibration: filtered size=1368 (4/4 probes)
  calibration: insufficient matching probes (0/4 probes)
  calibration: no stable baseline (3/3 probes)
  ```

- Calibration is a single shared baseline for the run (per-host calibration is a later milestone).
  Probe transport errors are ignored; Ctrl-C during probing cancels promptly and still flushes the
  report.

## Recursion

`-recursion` scans directories discovered by earlier passes. The target URL must end with the
keyword, and the keyword may appear only once at the end:

```sh
bloodfuzzer -u https://target/FUZZ -w wordlist.txt -recursion
bloodfuzzer -u https://target/FUZZ -w wordlist.txt -recursion -recursion-depth 2
bloodfuzzer -u https://target/FUZZ -w wordlist.txt -recursion -recursion-strategy greedy
```

- **default** strategy: recurse only when a match redirects (`301/302/303/307/308`) to the same path
  with a trailing slash (for example `/admin` → `/admin/`).
- **greedy** strategy: recurse into every match by appending `/` and fuzzing again.
- `-recursion-depth N` caps the number of recursion levels (`0` means unlimited).
- Discovered directory prefixes are deduplicated; each nested pass uses the same wordlist,
  transport, rate limit, matchers/filters, autocalibration baseline, and `-o` report.
- `position` in results stays a zero-based global request index across recursion passes.

## Raw request files

`-request FILE` loads a raw HTTP/1.x request and fuzzes its keyword anywhere in the request line,
headers, or body. `-u` is not required (and cannot be combined with `-request`):

```sh
bloodfuzzer -w wordlist.txt -request saved-request.txt
bloodfuzzer -w wordlist.txt -request saved-request.txt -request-proto http
```

```http
POST /api/FUZZ HTTP/1.1
Host: api.example.com
Authorization: Bearer token
Content-Type: application/json

{"name":"FUZZ"}
```

- The request method comes from the request line; `-X` is ignored in request-file mode.
- The `Host` header builds the URL (dropped from sent headers because the HTTP client manages
  `Host`); `Content-Length` and `Transfer-Encoding` are dropped and computed from the body.
- `-request-proto` chooses `http` or `https` (default `https`) when the target is origin-form;
  an absolute request target keeps its own scheme.
- Extra `-H`, `-b`, and `-d` flags still apply (`-d` replaces the request body). The keyword must
  appear somewhere in the request URL, headers, or body.
- Recursion works when the request URL ends with the keyword.

## MCP server

`bloodfuzzer mcp` runs an MCP stdio server (newline-delimited JSON-RPC 2.0, protocol version
`2026-07-28`; `server/discover` reports compatible versions). stdout carries only protocol
messages, so it can be wired straight into an MCP client:

```sh
bloodfuzzer mcp
```

Supported methods: `initialize`, `server/discover`, `ping`, `notifications/*`, `tools/list`, and
`tools/call`. The single `fuzz` tool accepts the same knobs as the CLI:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fuzz",
    "arguments": {
      "url": "https://target/FUZZ",
      "wordlist": "wordlist.txt",
      "mc": "200,301,403",
      "autocalibrate": true,
      "limit": 100
    }
  }
}
```

`fuzz` arguments: `url` and `wordlist` (required), plus `method`, `headers`, `cookie`, `data`,
`request`/`request_proto`, `extensions`, `dirsearch_compat`, `ignore_comments`, `threads`, `rate`, `timeout`, `mc/ms/mw/ml/mr/mt`, `fc/fs/fw/fl/fr/ft`, `mmode/fmode`,
`autocalibrate`, `acc`, `recursion`, `recursion_depth`, `recursion_strategy`, and `limit` (1–1000,
default 100). The tool runs synchronously and returns a JSON text payload with
`schema_version: 1`, exact `stats`, the `calibration` status line, up to `limit` matched `results`
(with `results_truncated`), and up to 20 error details (with `errors_truncated`). Config or fatal
wordlist failures return a tool result with `isError: true`.

## Flags

| Flag | Meaning | Default |
|---|---|---|
| `-u URL` | Target URL template containing the keyword | required |
| `-w FILE[:KEYWORD]` | Wordlist path and optional keyword | required |
| `-e EXTENSIONS` | Comma-separated extensions appended to `FUZZ` (bare word is also tried) | none |
| `-D` | DirSearch compatibility: replace `%EXT%` with each `-e` extension | off |
| `-ic` | Ignore wordlist `#` comment lines and inline ` #` comments | off |
| `-request FILE` | Raw HTTP request file; mutually exclusive with `-u` | none |
| `-request-proto http\|https` | Protocol for `-request` origin-form targets | `https` |
| `-X METHOD` | HTTP method (`GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `PATCH`, `OPTIONS`, `CONNECT`, `TRACE`, `QUERY`) | `GET` |
| `-H 'Name: Value'` | Request header; repeatable | none |
| `-b COOKIE` | `Cookie` header value | none |
| `-d DATA` | Request body template; defaults to `application/x-www-form-urlencoded` when no `Content-Type` header is set | empty |
| `-t N` | Concurrent workers (max 64; larger values are clamped with a stderr warning) | `40` |
| `-rate N` | Global request-start cap per second (`0` = unlimited) | `0` |
| `-timeout SECONDS` | Per-request timeout | `10` |
| `-mc SPEC` | Match status codes/ranges | `200-299,301,302,307,401,403,405,500` |
| `-ms SPEC` | Match response body sizes | none |
| `-mw SPEC` | Match word counts | none |
| `-ml SPEC` | Match line counts | none |
| `-mr REGEX` | Match response body by regex | none |
| `-mt OP N` | Match response duration in ms (`>N`, `<N`, `>=N`, `<=N`) | none |
| `-fc SPEC` | Filter status codes/ranges | none |
| `-fs SPEC` | Filter response body sizes | none |
| `-fw SPEC` | Filter word counts | none |
| `-fl SPEC` | Filter line counts | none |
| `-fr REGEX` | Filter response body by regex | none |
| `-ft OP N` | Filter response duration in ms (`>N`, `<N`, `>=N`, `<=N`) | none |
| `-mmode or\|and` | How matcher dimensions combine | `or` |
| `-fmode or\|and` | How filter dimensions combine | `or` |
| `-json` | Emit one JSON object per matched response on stdout | off |
| `-o FILE` | Write a report file atomically at the end (and on Ctrl-C) | none |
| `-of json\|csv` | Report format (requires `-o`) | `json` |
| `-ac` | Autocalibrate filters from probe requests before fuzzing | off |
| `-acc STR` | Custom calibration probe value; repeatable, implies `-ac`, replaces built-ins (needs at least 2) | built-in probes |
| `-recursion` | Recurse into discovered directories (URL must end with the keyword, used once) | off |
| `-recursion-depth N` | Maximum recursion depth (`0` = unlimited) | `0` |
| `-recursion-strategy default\|greedy` | Recurse on same-path directory redirects, or on every match | `default` |
| `-s` | Silent: no banner or summary on stderr | off |
| `-V` | Print version | — |
| `-h`, `--help` | Print help | — |

`SPEC` accepts comma-separated values and inclusive ranges, e.g. `200,300-304,401-403`. Any
matcher flag replaces the default status matcher. Matchers combine with OR by default; filters
combine with OR by default (a response matching a filter is hidden). Duration predicates measure
total request duration in milliseconds (buffered response, not time-to-first-byte). Regexes use
`pkg/regex`'s linear-time engine with runtime budgets; invalid regexes or duration specs fail
during config validation.

## Request semantics

- Redirects are not followed. A 3xx response reports its status and `redirectlocation`.
- No retries.
- Response bodies are read up to 8 MiB (`pkg/http` default); larger bodies surface as errors.
- `pkg/http` adds its default `User-Agent: blood` and `Accept: */*` headers unless you override
  them with `-H`. No `Accept-Encoding` is sent. `Host`, `Content-Length`, and `Transfer-Encoding`
  are managed by the client and rejected in `-H`.
- Metrics follow ffuf: `length` is the body byte length, `words` is the count of space bytes plus
  one, and `lines` is the count of newline bytes plus one.
- The keyword is replaced literally (not percent-encoded); `a/b`, `?`, `#`, and `%` affect the URL
  as written.

## Output

Human mode writes result lines to stdout and the banner/summary to stderr:

```text
admin  [Status: 200, Size: 33, Words: 5, Lines: 1, Duration: 1ms]
```

`-json` keeps stdout pure NDJSON with ffuf-compatible keys:

```json
{"input":{"FUZZ":"admin"},"position":0,"status":200,"length":33,"words":5,"lines":1,"content-type":"text/html","redirectlocation":"","url":"http://target/admin","duration":12345678,"host":"target"}
```

`position` is the zero-based index among processed (non-empty) wordlist lines; `duration` is in
nanoseconds. Errors are counted and their details are written to the `-o` report (capped at 1,000
entries, with `errors_truncated: true` when the cap is hit).

`-o` JSON reports use `schema_version: 1`:

```json
{
  "schema_version": 1,
  "tool": "bloodfuzzer",
  "version": "0.1.0",
  "config": { "url_template": "...", "wordlist": "...", "keyword": "FUZZ", "method": "GET", "threads": 40, "rate": 0, "timeout_ms": 10000 },
  "stats": { "requests": 3, "matches": 2, "filtered": 1, "errors": 0, "elapsed_ms": 11, "errors_truncated": false },
  "results": [ /* matched results only */ ],
  "errors": [ { "input": "...", "url": "...", "message": "..." } ]
}
```

CSV reports have columns `input,url,status,length,words,lines,content-type,redirectlocation,duration`
(`duration` in nanoseconds).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Completed run (even with zero matches) |
| `1` | Fatal run/report error (e.g. unreadable wordlist or report write failure) |
| `2` | Bad flags or configuration |
| `130` | Interrupted by SIGINT; partial results and `-o` report are still written |
| `143` | Terminated by SIGTERM; partial results and `-o` report are still written |

## Project layout

```text
src/main.blood        entry, host/services provisioning, calibration wiring, signal handling
src/args.blood        ffuf-style CLI surface
src/config.blood      validation and normalized run configuration
src/scan.blood        shared calibration + fuzz execution for CLI and MCP
src/engine.blood      bounded batch engine, pacing, events, stats
src/calibrate.blood   autocalibration probes and analysis
src/mcp.blood         MCP stdio JSON-RPC server and fuzz tool
src/rules.blood       matchers, filters, baseline filter service
src/transport.blood   pkg/http client transport layer
src/wordlist.blood    streaming wordlist batches, extensions, DirSearch, comments
src/output.blood      human/NDJSON/JSON/CSV output and reporter
src/signal.blood      SIGINT/SIGTERM watcher
assets/               logo and terminal screenshot
docs/superpowers/     design specs and implementation plans
```

## Limitations and roadmap

Current v1 limits: worker concurrency caps at 64 (`std.tasks` combinator limit), literal
substitution only (no encoders), no vhost/param modes, no proxy/auth helpers, no
multiple-wordlist modes, no per-host calibration (`-ach`) or custom strategy files.
MCP is stdio-only and synchronous (no async jobs, progress notifications, or HTTP transport).
`pkg/http` dials IPv4 only and has no skip-TLS-verify option in this version. Autocalibration
(`-ac`/`-acc`), recursion (`-recursion`), regex/time matchers/filters, raw request files
(`-request`), and the MCP server are available now; multiple wordlists and vhost/param modes are
the next roadmap candidates.

## Credits

Built with [Blood](https://github.com/anomalyco/blood). CLI ergonomics and result field layout are
inspired by [ffuf](https://github.com/ffuf/ffuf).
