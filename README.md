# bloodfuzzer

A fast URL-path fuzzer written in Blood, modeled on ffuf's core workflow.

> **Pre-alpha:** Blood's TLS and cryptography (`pkg/tls`, `pkg/http`) are unaudited. Do not treat
> this as production security tooling yet.

## Build

Requires a Blood toolchain and Clang 16+ (see the Blood docs for platform support).

```sh
blood test
blood check
blood lint src
blood build bloodfuzzer.main -o bloodfuzzer
```

## Usage

```sh
bloodfuzzer -u https://target/FUZZ -w wordlist.txt -t 40 -rate 50 -mc 200,204,301-302
```

`FUZZ` is replaced literally in the URL, `-d` body, and `-H` header values. `-w FILE:KEYWORD`
changes the keyword. Empty wordlist lines are skipped; malformed UTF-8 lines are skipped with a stderr warning. An
empty or all-malformed wordlist fails clearly. Use `-w` with a custom keyword, for example `-w paths.txt:WORD`.

### Flags

| Flag | Meaning | Default |
|---|---|---|
| `-u URL` | Target URL template containing the keyword | required |
| `-w FILE[:KEYWORD]` | Wordlist path and optional keyword | required |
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
| `-fc SPEC` | Filter status codes/ranges | none |
| `-fs SPEC` | Filter response body sizes | none |
| `-fw SPEC` | Filter word counts | none |
| `-fl SPEC` | Filter line counts | none |
| `-mmode or\|and` | How matcher dimensions combine | `or` |
| `-fmode or\|and` | How filter dimensions combine | `or` |
| `-json` | Emit one JSON object per matched response on stdout | off |
| `-o FILE` | Write a report file atomically at the end (and on Ctrl-C) | none |
| `-of json\|csv` | Report format (requires `-o`) | `json` |
| `-ac` | Autocalibrate filters from probe requests before fuzzing | off |
| `-acc STR` | Custom calibration probe value; repeatable, implies `-ac`, replaces built-ins (needs at least 2) | built-in probes |
| `-s` | Silent: no banner or summary on stderr | off |
| `-V` | Print version | — |
| `-h`, `--help` | Print help | — |

`SPEC` accepts comma-separated values and inclusive ranges, e.g. `200,300-304,401-403`.
Any matcher flag replaces the default status matcher. Matchers combine with OR by default;
filters combine with OR by default (a response matching a filter is hidden).

### Autocalibration

`-ac` sends probe requests for paths that almost certainly do not exist before the real run,
learns the target's soft-404 baseline, and applies it as an automatic filter:

```sh
bloodfuzzer -u https://target/FUZZ -w wordlist.txt -ac
bloodfuzzer -u https://target/FUZZ -w wordlist.txt -acc nope-1 -acc nope-2
```

Built-in probes are four distinct 24-character values: two random hex strings, a dotfile, and a
trailing-slash directory path. `-acc` supplies your own probe values instead.

- Probes go through the same `-X/-H/-b/-d`, TLS, timeout, and `-rate` policy as fuzzing. They do
  not count toward the wordlist stats or the `-o` results.
- Only probes that succeed and pass your matchers and filters are considered.
- If one exact `(size, words, lines)` signature repeats (unique mode with at least two probes),
  its size becomes the baseline filter. Otherwise the first metric common to all eligible probes
  is used in order: size, then words, then lines. With fewer than two eligible probes or no
  stable metric, no baseline filter is added.
- The calibrated filter is evaluated before your own filters and never changes `-mc/-fc/-mmode/-fmode`.
- A stderr line reports the result unless `-s` is set, e.g. `calibration: filtered size=4242 (3/4 probes)`.
- Calibration is a single shared baseline for the run (per-host calibration is a later milestone).
  Transport errors during probing are ignored; Ctrl-C during probing still cancels and flushes the report.

### Request semantics

- Redirects are not followed. A 3xx response reports its status and `redirectlocation`.
- No retries.
- Response bodies are read up to 8 MiB (`pkg/http` default); larger bodies surface as errors.
- `pkg/http` adds its default `User-Agent: blood` and `Accept: */*` headers unless you override them with `-H`. No `Accept-Encoding` is sent. `Host`, `Content-Length`, and `Transfer-Encoding` are managed by the client and rejected in `-H`.
- Metrics follow ffuf: `length` is the body byte length, `words` is the count of space bytes
  plus one, and `lines` is the count of newline bytes plus one.
- The keyword is replaced literally (not percent-encoded); `a/b`, `?`, `#`, and `%` affect the
  URL as written.

## Output

Human mode writes result lines to stdout and the banner/summary to stderr:

```text
admin  [Status: 200, Size: 10, Words: 2, Lines: 1, Duration: 11ms]
```

`-json` keeps stdout pure NDJSON with ffuf-compatible keys:

```json
{"input":{"FUZZ":"admin"},"position":0,"status":200,"length":10,"words":2,"lines":1,"content-type":"text/html","redirectlocation":"","url":"http://x/admin","duration":12345678,"host":"x"}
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

## Limitations and roadmap

Current v1 limits: worker concurrency caps at 64 (`std.tasks` combinator limit), literal substitution only (no encoders), no recursion, no vhost/param modes, no per-host calibration (`-ach`) or custom strategy files,
no raw `-request` files, no proxy/auth helpers, no regex/time matchers, no multiple-wordlist
modes, and no autocalibration yet. `pkg/http` dials IPv4 only and has no skip-TLS-verify option
in this version. Autocalibration and an MCP server over the same engine are planned next.
