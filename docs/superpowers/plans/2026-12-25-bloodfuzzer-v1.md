# bloodfuzzer v1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the v1 URL-path fuzzer `bloodfuzzer` in Blood: ffuf-compatible core CLI, streaming wordlist, bounded concurrency, global rate limiting, matchers/filters, human + NDJSON + JSON/CSV report output, graceful cancellation.

**Architecture:** A standalone Blood package. Pure modules hold metrics, matcher/filter evaluation, request templating, wordlist streaming, and slot pacing; Blood services (layers) isolate transport (`http.Client.Reactor`), pacing, and rule evaluation so the engine is testable with fakes. `engine.run` streams wordlist chunks, runs each chunk through `std.tasks.for_n_bounded`, and emits events to a caller callback; CLI output/reporting is a caller of that callback.

**Tech Stack:** Blood (zero `unsafe`, no FFI), `pkg/http` client (`http.Client.Reactor`), `std.tasks`, `std.cli`, `std.json.Writer`, `std.sys` (`Fs`, `Stdio`, `Signals`, `Clock`), `std.trace` — see `/home/mrmime/Projects/blood/skills/blood/SKILL.md`.

**Spec:** `/home/mrmime/Projects/bloodfuzzer/docs/superpowers/specs/2026-12-25-bloodfuzzer-design.md`

## Global Constraints

- Project root is `/home/mrmime/Projects/bloodfuzzer`; standalone Blood package `bloodfuzzer`, `src` layout, entry `bloodfuzzer.main`.
- Zero `unsafe`, no FFI, no new `.sh`/`.py`/heavy `.yml` tooling in the repo.
- Every new item and field is marked `pub` or `priv`; no bare helpers.
- v1 flags and defaults exactly as the spec: `-u`, `-w` (`FILE[:KEYWORD]`, default keyword `FUZZ`), `-X` (GET), `-H` (repeatable), `-b`, `-d`, `-t` (40), `-rate` (0), `-timeout` seconds (10), `-mc/-ms/-mw/-ml`, `-fc/-fs/-fw/-fl`, `-mmode` (or), `-fmode` (or), `-json`, `-o`, `-of` (json; only valid with `-o`), `-s`, `-V`.
- Default matcher statuses: `200-299,301,302,307,401,403,405,500`. Any matcher flag replaces the default set. Matchers/filters support comma lists and inclusive `a-b` ranges; default combination is OR.
- Metrics match ffuf: `length` = body bytes, `words` = count of `' '` + 1, `lines` = count of `'\n'` + 1.
- Literal keyword substitution in URL, `-d` body, and `-H` values; no percent-encoding. No synthetic User-Agent/Accept/Accept-Encoding headers.
- NDJSON is stdout-pure; diagnostics/summary go to stderr. Report JSON has `"schema_version": 1`, `"results"` (matches only), errors capped at 1,000 with `errors_truncated`.
- Exit codes: 0 completed run, 2 config/usage error, 1 fatal run/report error, 130 SIGINT, 143 SIGTERM.
- Run `blood test` for the inner loop; `blood check && blood lint && blood build bloodfuzzer.main -o /tmp/bloodfuzzer` at the end.
- Do not add co-author trailers to commits.

## Review Focus

- Wordlist boundary inputs: missing trailing newline, CRLF, empty lines, a line longer than the read buffer, and invalid UTF-8 must neither drop nor merge inputs (Task 3 tests).
- Empty and oversized response bodies: empty body must read as 1 word / 1 line; >8 MiB body must surface as a counted error without corrupting stdout (Task 1 metrics tests, Task 5 transport error mapping).
- Pacing and cancellation: `-rate N` must space starts at least `1/N` across workers; a pre-cancelled run must send zero requests and a cancelled run must still flush `-o` (Task 4 pacer tests, Task 6 cancellation tests, Task 9 signal path).
- Literal template edge cases: multiple keyword occurrences, `a/b`, `?`, `#`, `%`, custom `FILE:KEYWORD`, header values containing `:`, duplicate `-H`, and URL without keyword (Task 2 + Task 7 tests).
- CLI/report validation: `-of` without `-o`, bad range specs, invalid headers, missing wordlist, repeated `-H`, and report write failure exit nonzero (Task 7, Task 8 tests).

---

### Task 0: Bootstrap the Blood package

**Files:**
- Create: `package.blood`
- Create: `src/main.blood`
- Create: `src/smoke_tests.blood`

**Interfaces:**
- Produces: package `bloodfuzzer`, entry `bloodfuzzer.main`, `pub const bloodfuzzer.VERSION: str = "0.1.0"`; `http` dependency with its grants configured.

- [ ] **Step 1: Write the manifest, entry, and smoke test**

`package.blood`:
```blood
Package {
    name: "bloodfuzzer"
    version: "0.1.0"
    src: "src"
    entry: "bloodfuzzer.main"
    caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
    test_caps: [.Clock, .Env, .Fs, .Net, .Random, .Scheduler, .Stdio]
    deps: [
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```
`src/main.blood`:
```blood
/// bloodfuzzer: a fast URL path fuzzer.
namespace bloodfuzzer;

pub const VERSION: str = "0.1.0";

pub fn main() -> u8 {
    0
}
```
`src/smoke_tests.blood`:
```blood
namespace bloodfuzzer;

test "version is set" {
    assert VERSION == "0.1.0"
}
```

- [ ] **Step 2: Lock dependencies and run the test**

Run: `cd /home/mrmime/Projects/bloodfuzzer && blood pkg lock && blood test`
Expected: smoke test passes; no missing-package or capability errors.

- [ ] **Step 3: Commit**

If the directory is not yet a git repository, run `git init -b dev` first.
```bash
git add package.blood package.lock src/main.blood src/smoke_tests.blood docs/superpowers
git commit -m "chore: bootstrap bloodfuzzer package"
```

---

### Task 1: Metrics, range specs, matchers/filters, and `Rules` service

**Files:**
- Create: `src/metrics.blood`, `src/metrics_tests.blood`
- Create: `src/rules.blood`, `src/rules_tests.blood`

**Interfaces:**
- Produces:
  - `bloodfuzzer.metrics.count_words(body: [u8]) -> u64`
  - `bloodfuzzer.metrics.count_lines(body: [u8]) -> u64`
  - `bloodfuzzer.rules.SetMode { Or, And }` (`@derive(std.Eq, Copy, cli.Value)`, `@cli.Value(name: "or")`/`@cli.Value(name: "and")`)
  - `bloodfuzzer.rules.Decision { Match, Filtered }` (`Copy`, `Eq`)
  - `bloodfuzzer.rules.SpecError { pub message: str }`
  - `bloodfuzzer.rules.RangeSpec.parse(text: str) -> RangeSpec fails { SpecError }`
  - `bloodfuzzer.rules.RangeSpec.contains(spec: RangeSpec, v: u64) -> bool`
  - `bloodfuzzer.rules.MatcherSet { pub status: Option<RangeSpec> = Option.None, pub size: Option<RangeSpec> = Option.None, pub words: Option<RangeSpec> = Option.None, pub lines: Option<RangeSpec> = Option.None }`
  - `bloodfuzzer.rules.MatcherSet.default_status() -> MatcherSet`
  - `bloodfuzzer.rules.MatcherSet.is_empty(m: MatcherSet) -> bool`
  - `bloodfuzzer.rules.MatcherSet.contains_status(m: MatcherSet, status: u16) -> bool`
  - `bloodfuzzer.rules.FilterSet { pub status: Option<RangeSpec> = Option.None, pub size: Option<RangeSpec> = Option.None, pub words: Option<RangeSpec> = Option.None, pub lines: Option<RangeSpec> = Option.None }`
  - `bloodfuzzer.rules.evaluate(m, f, mmode: SetMode, fmode: SetMode, status: u16, length: u64, words: u64, lines: u64) -> Decision`
  - `shareable service bloodfuzzer.rules.Rules { fn decide(status: u16, length: u64, words: u64, lines: u64) -> Decision; }`
  - `layer bloodfuzzer.rules.Rules.Fixed(m: MatcherSet, f: FilterSet, mmode: SetMode, fmode: SetMode): Rules`

- [ ] **Step 1: Write failing tests**

`src/metrics_tests.blood`:
```blood
test "empty body counts as one word and one line" {
    assert metrics.count_words([]) == 1
    assert metrics.count_lines([]) == 1
}

test "words count space bytes plus one and lines count LF bytes plus one" {
    let body = std.bytes.of_str("hello world\nsecond line\n")
    assert metrics.count_words(body.view_of()) == 4
    assert metrics.count_lines(body.view_of()) == 3
}

test "no spaces or newlines" {
    let body = std.bytes.of_str("abc")
    assert metrics.count_words(body.view_of()) == 1
    assert metrics.count_lines(body.view_of()) == 1
}
```
`src/rules_tests.blood`:
```blood
test "status spec parses lists and inclusive ranges" {
    let s = rules.RangeSpec.parse("200,300-304,401-403")?
    assert s.contains(199) == false
    assert s.contains(200) == true
    assert s.contains(300) == true
    assert s.contains(304) == true
    assert s.contains(305) == false
    assert s.contains(403) == true
}

test "invalid specs fail" {
    for bad: str in ["", "abc", "200-", "300-200", "1,,2", "1-2-3"] {
        assert try { let _ = rules.RangeSpec.parse(bad)?; false } catch { rules.SpecError { .. } => true }
    }
}

test "default matcher and overrides" {
    assert rules.MatcherSet.default_status().contains_status(199) == false
    assert rules.MatcherSet.default_status().contains_status(200) == true
    assert rules.MatcherSet.default_status().contains_status(302) == true
    assert rules.MatcherSet.default_status().contains_status(404) == false
    assert rules.MatcherSet.default_status().contains_status(500) == true
}

test "matchers combine by mode and filters exclude" {
    let m = rules.MatcherSet { status: Option.Some(rules.RangeSpec.parse("200-299")?), size: Option.Some(rules.RangeSpec.parse("10-20")?), .. }
    assert rules.evaluate(m, rules.FilterSet {}, SetMode.Or, SetMode.Or, 200, 999, 1, 1) is Decision.Match
    assert rules.evaluate(m, rules.FilterSet {}, SetMode.And, SetMode.Or, 200, 999, 1, 1) is Decision.Filtered
    let f = rules.FilterSet { status: Option.Some(rules.RangeSpec.parse("403")?), size: Option.Some(rules.RangeSpec.parse("10"))?, .. }
    assert rules.evaluate(m, f, SetMode.Or, SetMode.Or, 403, 999, 1, 1) is Decision.Filtered
    assert rules.evaluate(m, f, SetMode.Or, SetMode.And, 403, 999, 1, 1) is Decision.Match
    assert rules.evaluate(m, rules.FilterSet {}, SetMode.Or, SetMode.Or, 403, 999, 1, 1) is Decision.Filtered
}
```
Add a `MatcherSet.contains_status` helper (or assert `contains` on `status` explicitly) and an empty-`FilterSet` constructor in implementation.

- [ ] **Step 2: Run tests to verify they fail**

Run: `blood test -k 'metrics\|status spec'`
Expected: FAIL — modules/types not defined.

- [ ] **Step 3: Implement `src/metrics.blood` and `src/rules.blood`**

`metrics.blood`:
```blood
namespace bloodfuzzer.metrics;
pub fn count_words(body: [u8]) -> u64 { /* count ' ' + 1 */ }
pub fn count_lines(body: [u8]) -> u64 { /* count '\n' + 1 */ }
```
`rules.blood`: implement `RangeSpec` as `priv ranges: Vec<(u64,u64)>`; parse trims? no — reject whitespace or accept? Accept surrounding whitespace trimmed; each comma token is `n` or `a-b`, both u64, `a <= b`; empty tokens fail. `evaluate`: matcher dimensions present are checked (`Or`: any true, `And`: all true; no dimensions → `Match`); a matching filter (`Or`: any, `And`: all; no filters → no exclusion) returns `Filtered`. `Rules.Fixed` layer calls `evaluate`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `blood test -k 'metrics\|rules\|status\|words'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/metrics.blood src/metrics_tests.blood src/rules.blood src/rules_tests.blood
git commit -m "feat: add response metrics and matcher/filter rules"
```

---

### Task 2: HTTP data types, method/header parsing, and request templates

**Files:**
- Create: `src/http_types.blood`
- Create: `src/template.blood`, `src/template_tests.blood`

**Interfaces:**
- Produces:
  - `bloodfuzzer.http_types.Request { pub method: str, pub url: str, pub headers: Vec<(str,str)>, pub body: str }`
  - `bloodfuzzer.http_types.Response { pub status: u16, pub content_type: str, pub redirect_location: str, pub body: Vec<u8> }`
  - `bloodfuzzer.http_types.TransportError { pub message: str, pub cancelled: bool }`
  - `shareable service bloodfuzzer.http_types.Transport { fn send(req: Request) -> Response fails { TransportError }; }`
  - `bloodfuzzer.http_types.method_from_str(raw: str) -> Option<str>` (uppercase wire name for GET/HEAD/POST/PUT/DELETE/PATCH/OPTIONS/CONNECT/TRACE/QUERY)
  - `bloodfuzzer.template.RequestTemplate { pub method, pub url_template, pub headers: Vec<(str,str)>, pub body_template: str, pub keyword: str }`
  - `bloodfuzzer.template.RequestTemplate.render(t: RequestTemplate, input: str) -> http_types.Request`
  - `bloodfuzzer.template.parse_header(raw: str) -> (str, str) fails { HeaderError }`, `HeaderError { pub message: str }`
  - `bloodfuzzer.template.host_of_url(url: str) -> str`

- [ ] **Step 1: Write failing tests**

`src/template_tests.blood`:
```blood
test "substitutes every occurrence in url, body, and header values" {
    let t = template.RequestTemplate {
        method: "POST",
        url_template: "http://x/FUZZ?a=FUZZ",
        headers: [("X-Test", "pre-FUZZ-post")],
        body_template: "v=FUZZ&w=FUZZ",
        keyword: "FUZZ",
    }
    let req = t.render("a/b?c#d%20")
    assert req.url == "http://x/a/b?c#d%20?a=a/b?c#d%20"
    assert req.headers[0].1 == "pre-a/b?c#d%20-post"
    assert req.body == "v=a/b?c#d%20&w=a/b?c#d%20"
}

test "custom keyword only replaces that keyword" {
    let t = template.RequestTemplate { method: "GET", url_template: "http://x/WORD?FUZZ=1", headers: [], body_template: "", keyword: "WORD" }
    assert t.render("v").url == "http://x/v?FUZZ=1"
}

test "parse_header splits at first colon and rejects empty name or bad bytes" {
    let (n, v) = template.parse_header("X-A: b:c")?
    assert n == "X-A" && v == "b:c"
    assert try { let _ = template.parse_header(": v")?; false } catch { template.HeaderError { .. } => true }
    assert try { let _ = template.parse_header("no-colon")?; false } catch { template.HeaderError { .. } => true }
}

test "default content type is added once for non-empty body and never overrides explicit" {
    let base = template.RequestTemplate { method: "POST", url_template: "http://x/FUZZ", headers: [], body_template: "a=b", keyword: "FUZZ" }
    let r1 = base.render("1")
    assert r1.headers.contains(("Content-Type", "application/x-www-form-urlencoded"))
    let explicit = template.RequestTemplate { headers: [("content-type", "application/json")], ..base }
    let r2 = explicit.render("1")
    assert r2.headers.len() == 1 && r2.headers[0].0 == "content-type"
    let no_body = template.RequestTemplate { body_template: "", ..base }
    assert no_body.render("1").headers.len() == 0
}

test "host_of_url strips scheme, userinfo, path, and default port" {
    assert template.host_of_url("https://u:p@Example.COM:8443/a?b") == "Example.COM:8443"
    assert template.host_of_url("http://127.0.0.1:80/x") == "127.0.0.1:80"
    assert template.host_of_url("https://example.com/x") == "example.com"
}

test "method_from_str accepts known methods case-insensitively and rejects others" {
    assert http_types.method_from_str("get") == Option.Some("GET")
    assert http_types.method_from_str("QUERY") == Option.Some("QUERY")
    assert http_types.method_from_str("BREW") == Option.None
}
```
(Adjust struct-update syntax in tests to whatever Blood accepts; explicit field lists are fine.)

- [ ] **Step 2: Run tests to verify they fail**

Run: `blood test -k 'substitutes\|parse_header\|host_of_url\|method_from_str'`
Expected: FAIL — modules not defined.

- [ ] **Step 3: Implement `http_types.blood` and `template.blood`**

`render` builds headers by substituting header values, appends `Content-Type: application/x-www-form-urlencoded` when `body_template` is non-empty and no header name matches `content-type` ASCII case-insensitively, and returns `http_types.Request`. `host_of_url` returns the authority host (strip `userinfo@`, keep explicit port as written; if port is the scheme's default 80/443, omit it? Test above expects explicit `:80` kept for `http://127.0.0.1:80`; keep the authority host+port text as written). `parse_header` trims spaces around the value, rejects empty names, and validates with `http.is_valid_header`? The package does not depend on `http` yet for this module? It does via deps, so either validate in config (Task 7) using `http.is_valid_header` or here; keep `parse_header` pure (non-empty name, at least one colon, no CR/LF) and let Task 7 call `http.is_valid_header` too. Avoid newline bytes in names/values in `parse_header` tests.

- [ ] **Step 4: Run tests to verify they pass**

Run: `blood test -k 'template\|method_from_str'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/http_types.blood src/template.blood src/template_tests.blood
git commit -m "feat: add request types, header parsing, and literal templates"
```

---

### Task 3: Streaming wordlist batches

**Files:**
- Create: `src/wordlist.blood`, `src/wordlist_tests.blood`

**Interfaces:**
- Produces:
  - `bloodfuzzer.wordlist.WordlistStats { pub lines: u64, pub malformed: u64 }`
  - `bloodfuzzer.wordlist.for_each_batch(path: str, batch_size: u64, body: |Vec<str>| -> bool from {}) needs { std.sys.Fs } fails { std.sys.IoError } -> WordlistStats`
  - `requires batch_size > 0`; callback returns `false` to stop reading.

- [ ] **Step 1: Write failing tests**

`src/wordlist_tests.blood` (use `std.r#test.TempDir.with_prefix` + `std.sys.Fs.write`):
```blood
test "splits CRLF, skips empty lines, keeps unterminated last line, batches at boundary" {
    // file bytes: "a\r\n\r\nb\nc" -> batches ["a"], ["b","c"] with batch_size 2
    // assert collected == ["a", "b", "c"], stats.lines == 3, stats.malformed == 0
}

test "line longer than the read buffer is not split" {
    // write "x" repeated 100_000 + "\nshort\n"; batch_size 10
    // assert first line length 100_000 and second == "short"
}

test "malformed UTF-8 line is skipped and counted" {
    // bytes: "ok\n\xff\xfe\nlast\n"
    // assert collected == ["ok", "last"], stats.malformed == 1
}

test "callback false stops reading" {
    // 5 lines, batch_size 2, callback returns false after first batch
    // assert only first 2 lines collected and no error
}

test "missing file fails IoError" {
    assert try { let _ = wordlist.for_each_batch("/definitely/missing/list", 2, { _b => true })?; false } catch { std.sys.IoError { .. } => true }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `blood test -k 'splits CRLF\|longer than\|malformed UTF-8\|callback false\|missing file'`
Expected: FAIL — module not defined.

- [ ] **Step 3: Implement `src/wordlist.blood`**

Open with `std.sys.Fs.open(path, std.sys.OpenHow.Read)`, close with `std.sys.Fs.close_quiet` in `defer`. Read chunks via `std.sys.Fs.read_some(fd, mut buf)` into a reused `std.bytes.Bytes` with capacity 64 KiB. Carry an incomplete trailing line across reads; split on `\n`; strip one trailing `\r`; skip zero-length lines; decode each line with `std.text.from_utf8_slice` catching `std.Malformed` (increment `malformed`); accumulate up to `batch_size` lines and invoke `body(batch)`; stop when it returns `false`; after EOF process any pending line. Return `WordlistStats`; no extra allocation of the whole file.

- [ ] **Step 4: Run tests to verify they pass**

Run: `blood test -k 'wordlist\|splits CRLF\|longer than\|malformed UTF-8\|callback false'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/wordlist.blood src/wordlist_tests.blood
git commit -m "feat: stream wordlist lines in bounded batches"
```

---

### Task 4: Slot pacer

**Files:**
- Create: `src/pacer.blood`, `src/pacer_tests.blood`

**Interfaces:**
- Produces:
  - `bloodfuzzer.pacer.PacerState` with `new(rate_per_sec: u64) -> PacerState`, `interval_ns(rate_per_sec: u64) -> u64`, `reserve(mut s: PacerState, now_ns: u64) -> u64` (returns nanoseconds to wait)
  - `shareable service bloodfuzzer.pacer.Pacer { fn acquire() fails { std.tasks.Cancelled }; }`
  - `layer bloodfuzzer.pacer.Pacer.Live(rate_per_sec: u64): Pacer needs { std.sys.Clock, std.tasks.Tasks }`
  - `layer bloodfuzzer.pacer.Pacer.Immediate: Pacer`

- [ ] **Step 1: Write failing tests**

`src/pacer_tests.blood`:
```blood
test "interval is ceiling of one second over rate, min 1" {
    assert PacerState.interval_ns(0) == 0
    assert PacerState.interval_ns(1) == 1_000_000_000
    assert PacerState.interval_ns(3) == 333_333_334
    assert PacerState.interval_ns(100) == 10_000_000
    assert PacerState.interval_ns(2_000_000_000) == 1
}

test "reserve spaces slots evenly and catches up after idle" {
    let s = PacerState.new(4) // 250ms
    assert s.reserve(0) == 0
    assert s.reserve(0) == 250_000_000
    assert s.reserve(100_000_000) == 150_000_000
    assert s.reserve(1_000_000_000) == 0
    assert s.reserve(1_000_000_000) == 250_000_000
}

test "rate zero is unpaced" {
    let s = PacerState.new(0)
    assert s.reserve(123) == 0 && s.reserve(123) == 0
}

test "Immediate pacer acquires without services" {
    provide { Pacer.Immediate } { Pacer.acquire()? }
}
```
`PacerState.new` and `reserve` take `mut` state or return state? Follow Blood style: `PacerState.reserve(mut s: PacerState, now_ns: u64) -> u64` requires mutable binding in test: `let mut s = ...; s.reserve(...)` (adjust to compile).

- [ ] **Step 2: Run tests to verify they fail**

Run: `blood test -k 'interval is ceiling\|reserve spaces\|rate zero is unpaced\|Immediate pacer'`
Expected: FAIL.

- [ ] **Step 3: Implement `src/pacer.blood`**

Pure `PacerState` holds `priv rate: u64`, `priv next_ns: u64`. `reserve`: if `rate == 0` wait 0; else `slot = max(now_ns, next_ns)`; `wait = slot - now_ns`; `next_ns = slot + interval_ns(rate)` (saturating add); return wait. `Pacer.Live(rate)` captures `let state: std.sync.Mutex<PacerState> = std.sync.Mutex.new<PacerState>(PacerState.new(rate))`; `acquire`: if rate == 0 return; `now = std.sys.Clock.now()`; compute wait under mutex; if wait > 0 call `std.tasks.sleep(std.time.nanos(wait))?`. `Pacer.Immediate` returns immediately.

- [ ] **Step 4: Run tests to verify they pass**

Run: `blood test -k 'pacer\|interval is ceiling\|reserve spaces\|rate zero is unpaced'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/pacer.blood src/pacer_tests.blood
git commit -m "feat: add smooth slot pacer service"
```

---

### Task 5: HTTP transport layer

**Files:**
- Create: `src/transport.blood`, `src/transport_tests.blood`

**Interfaces:**
- Consumes: `http_types.{Request, Response, TransportError, Transport}`, `http_types.method_from_str`, `pkg/http` client.
- Produces:
  - `layer bloodfuzzer.transport.Transport.Http(timeout_ms: u64): http_types.Transport needs { http.Client }`
  - `bloodfuzzer.transport.client_error_message(err: http.ClientError) -> (str, bool)` (message, cancelled)

- [ ] **Step 1: Write failing tests**

`src/transport_tests.blood` using `provide { http.Client.Stub(ClientStubConfig.empty()), Transport.Http(1_500) }` (map every `ClientError` variant, including `ResponseError.BodyTooLarge`, to a non-cancelled `TransportError`):
```blood
test "sends method, url, headers, and body and extracts response fields" {
    // route POST /post -> 201 with headers content-type: application/json, location: /next, body "hi"
    // send Request { method: "POST", url: "http://example.com/post", headers: [("X-A","B")], body: "v=1" }
    // assert resp.status == 201, resp.content_type == "application/json",
    //   resp.redirect_location == "/next", resp.body == bytes("hi")
    // assert ClientStubCtrl.requests()[0] has POST, url, header X-A: B, body "v=1", timeout total_ms == 1500
}

test "timeout and cancellation errors map distinctly" {
    // on_error /err with RequestError.Timeout { phase: TimeoutPhase.Total }
    // assert err.message contains "timeout", err.cancelled == false
    // on_error /cancel with RequestError.Cancelled
    // assert err.cancelled == true
}

test "response-side and transport failures map to non-cancelled errors" {
    // on_error /big with StubRoute.err(Method.Get, StubMatch.Exact { path: "/big" }, RequestError.BodyRead { detail: "body too large" })
    // assert err.cancelled == false and message non-empty
}
```
`client_error_message` matches `ClientError.Request { kind, .. }`: `Timeout` → `("timeout", false)`, `Cancelled` → `("cancelled", true)`, `Connect/Dns/Tls/Transport/BodyRead/InvalidUrl/InvalidHeader/...` → descriptive non-empty message, `false`. Response errors → message `"response: ..."`, `false`.

- [ ] **Step 2: Run tests to verify they fail**

Run: `blood test -k 'transport\|sends method\|timeout and cancellation\|body too large'`
Expected: FAIL.

- [ ] **Step 3: Implement `src/transport.blood`**

`Transport.Http` layer: construct once:
`let timeout: http.ClientTimeout = http.ClientTimeout { connect_ms: std.num.min(timeout_ms, 10_000), headers_ms: timeout_ms, total_ms: timeout_ms, idle_ms: timeout_ms }`.
`send(req)`: map method via `http_types.method_from_str` (unknown → `TransportError { message: "unsupported method <m>", cancelled: false }`); build `ClientRequest.new(http_method, req.url.clone()).with_text_body(req.body.clone())` if body non-empty; add each header with `with_added_header` (map `InvalidHeader` to `TransportError`); apply `.with_timeout(timeout)`; `http.Client.execute(client_req)` catch `ClientError`: call `client_error_message` and fail `TransportError`; on success return `Response` with `status`, `content_type = headers.get("content-type") ?? ""`, `redirect_location = headers.get("location") ?? ""`, `body`.

- [ ] **Step 4: Add a real loopback test (native only)**

In `src/transport_tests.blood`, add a test guarded by `if std.perf.steps() == 0u64 && !(std.os.target() is .Wasm)` that starts a `std.sys.Net.listen(SocketAddr.localhost(0), ...)` echo/responder on a forked task, provides `{ std.sys.Host, std.tasks.PoolTasks, http.DnsLookup, http.Client.Reactor(ClientReactorConfig.default().with_allow_http(true).with_allow_private_ips(true)), Transport.Http(2_000) }`, sends one GET to `http://127.0.0.1:<port>/ok`, and asserts status 200 and body. This proves the Reactor configuration used by `main` works for cleartext loopback.

- [ ] **Step 5: Run tests to verify they pass**

Run: `blood test -k 'transport\|sends method\|timeout and cancellation\|body too large\|loopback'`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add src/transport.blood src/transport_tests.blood
git commit -m "feat: add http.Client-based transport service"
```

---

### Task 6: Engine

**Files:**
- Create: `src/engine.blood`, `src/engine_tests.blood`

**Interfaces:**
- Consumes: `http_types.{Request, Response, Transport}`, `template.RequestTemplate`, `rules.{Rules, Decision}`, `pacer.Pacer`, `wordlist.for_each_batch`.
- Produces:
  - `bloodfuzzer.engine.ResultRow { pub input: str, pub position: u64, pub url: str, pub status: u16, pub length: u64, pub words: u64, pub lines: u64, pub content_type: str, pub redirect_location: str, pub duration_ns: u64 }`
  - `bloodfuzzer.engine.RunError { pub input: str, pub url: str, pub message: str }`
  - `bloodfuzzer.engine.RunEvent { Result { row: ResultRow }, Error { err: RunError } }`
  - `bloodfuzzer.engine.Stats { pub requests: u64, pub matches: u64, pub filtered: u64, pub errors: u64, pub elapsed_ms: u64 }`
  - `bloodfuzzer.engine.EngineConfig { pub threads: u64, pub batch_size: u64 }`
  - `bloodfuzzer.engine.batch_size_for(threads: u64) -> u64` = clamp(threads * 4, 64, 4096)
  - `bloodfuzzer.engine.run(path: str, tpl: template.RequestTemplate, cfg: EngineConfig, cancel: std.tasks.CancelToken, on_event: |RunEvent| -> bool from {}) needs { std.sys.Fs, std.sys.Clock, std.tasks.Tasks, http_types.Transport, pacer.Pacer, rules.Rules } fails { std.sys.IoError } -> Stats`

- [ ] **Step 1: Write failing tests**

`src/engine_tests.blood` with a private fake `Transport` layer (script: path suffix → `Response` or error; records request count/URLs under a `std.sync.Mutex` or a `FakeCtrl` service) and a wordlist temp file:
```blood
test "runs every input once in order with matching, filtering, and errors" {
    // wordlist: alpha, site-404, missing, forbidden
    // fake: /alpha -> 200 body "ok" (2 bytes, 1 word, 1 line)
    //       /site-404 -> 404
    //       /missing -> error "connect"
    //       /forbidden -> 403
    // matchers: status 200-299; filters: status 403
    // provide { Tasks = Tasks.Deterministic, FakeTransport(...), Rules.Fixed(...), Pacer.Immediate }
    // collect RunEvents in a Vec
    // assert stats.requests == 4, stats.matches == 1, stats.filtered == 1, stats.errors == 1
    // assert row.position == 0, row.input == "alpha", row.status == 200, row.length == 2, row.words == 1, row.lines == 1
    // assert events contain exactly one Error with input "missing"
}

test "pre-cancelled token sends zero requests" {
    // CancelSource.new(); cancel(); run(..., source.token(), ...) ; assert stats.requests == 0
}

test "callback false stops before the next batch" {
    // 5 inputs, batch_size 2, fake counts requests; callback returns false on first event
    // assert requests == 2 (first batch only)
}

test "batch_size_for clamps" {
    assert batch_size_for(1) == 64
    assert batch_size_for(40) == 160
    assert batch_size_for(2000) == 4096
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `blood test -k 'engine\|runs every input\|pre-cancelled\|callback false\|batch_size_for'`
Expected: FAIL.

- [ ] **Step 3: Implement `src/engine.blood`**

`run`: start `std.time.Timer.start()`; call `wordlist.for_each_batch(path, cfg.batch_size, |batch| { ... })`. In the batch callback:
- if `cancel.is_cancelled()` return `false`;
- `let outcomes = std.tasks.for_n_bounded<Outcome>(batch.len(), min(cfg.threads, batch.len()), |i| -> Outcome { worker(...) })`; positions are `next_position + i`.
- Worker: if `cancel.is_cancelled()` → `Outcome.Cancelled`; `Pacer.acquire()` catch `Cancelled` → `Outcome.Cancelled`; start timer, `Transport.send(request)` catch `TransportError`: `cancelled` → `Outcome.Cancelled` else `Outcome.Error`; on success compute `metrics.count_*`, `Rules.decide`; build `Outcome.Matched { row }` or `Outcome.Filtered`.
- Process all outcomes in index order for stats (`requests += 1` for Matched/Filtered/Error; not Cancelled); emit `RunEvent.Result` for Matched and `RunEvent.Error` for Error through `on_event` until it returns `false`; if `cancel.is_cancelled()` or callback stopped or any Cancelled outcome (when cancel set) return `false` to stop reading.
- After reading, `elapsed_ms = Timer.elapsed_ms()`; return Stats.
Note: the callback closure mutates outer stats/stop state; `for_each_batch` callback return controls stopping. If Blood rejects capturing the batch/tpl inside `for_n_bounded`, wrap the request template and batch lookup in a small shareable service layer — keep the public interfaces unchanged.

- [ ] **Step 4: Run tests to verify they pass**

Run: `blood test -k 'engine\|runs every input\|pre-cancelled\|callback false\|batch_size_for'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/engine.blood src/engine_tests.blood
git commit -m "feat: add bounded batch fuzzing engine"
```

---

### Task 7: CLI parser and normalized config

**Files:**
- Create: `src/args.blood`, `src/args_tests.blood`
- Create: `src/config.blood`, `src/config_tests.blood`

(The args module is named `args`, not `cli`, so `cli.parse` continues to mean `std.cli`.)

**Interfaces:**
- Consumes: `rules`, `template`, `http_types.method_from_str`.
- Produces:
  - `@derive(cli.Command)` `bloodfuzzer.args.Args` with fields matching the Global Constraints flag table.
  - `bloodfuzzer.config.OutputFormat` (`@derive(std.Eq, Copy, cli.Value)`, `@cli.Value(name: "json") Json`, `@cli.Value(name: "csv") Csv`) and `bloodfuzzer.config.Config`, `ConfigError { pub message: str }`, `Config.keyword` etc.
  - `bloodfuzzer.config.from_args(args: args.Args) -> Config fails { ConfigError }`

- [ ] **Step 1: Write failing tests**

`src/args_tests.blood`:
```blood
test "parses ffuf-style core flags" {
    let a = cli.parse<args.Args>(["-u", "http://x/FUZZ", "-w", "list", "-H", "A: 1", "-H", "B: 2", "-t", "8", "-rate", "50", "-mc", "200,300-304", "-mmode", "and", "-json", "-of", "csv", "-o", "out.csv"])?
    assert a.url == "http://x/FUZZ" && a.wordlist == "list" && a.headers.len() == 2
    assert a.threads == 8 && a.rate == 50 && a.json && a.mode == rules.SetMode.And
}

test "defaults" {
    let a = cli.parse<args.Args>(["-u", "http://x/FUZZ", "-w", "list"])?
    assert a.method == "GET" && a.threads == 40 && a.rate == 0 && a.timeout == 10 && !a.json && !a.silent
}
```
And config tests: defaults produce `Matchers.default_status()` and `Filters{}`; any of `-mc/-ms/-mw/-ml` removes default status unless `-mc` given; `-fs 404` filter parsed; wordlist `"list:WORD"` → path `list`, keyword `WORD`, bare path keeps `FUZZ`; URL without keyword → `ConfigError`; `-t 0`, `-timeout 0`, invalid method, invalid range, bad header (`"NoColon"`, `"Bad Name: x"`, value with CR/LF), `-of csv` without `-o`, empty keyword after colon → `ConfigError`; `-b` appends `("Cookie", value)`; default `Content-Type` comes from template render not config; output fields (`json`, `silent`, `output_path`, `output_format`).

- [ ] **Step 2: Run tests to verify they fail**

Run: `blood test -k 'args\|config\|parses ffuf\|defaults'`
Expected: FAIL.

- [ ] **Step 3: Implement `src/args.blood` and `src/config.blood`**

`Args` mapping (omit `Version` fields—`std.cli` derives `-V`/`--version` from the header):
```blood
@derive(cli.Command)
@cli.Command(name: "bloodfuzzer", about: "Fast URL path fuzzer", version: VERSION)
pub struct Args {
    @cli.Command(short: "u", help: "Target URL template containing FUZZ") pub url: str,
    @cli.Command(short: "w", help: "Wordlist FILE or FILE:KEYWORD") pub wordlist: str,
    @cli.Command(short: "X", help: "HTTP method") pub method: str = "GET",
    @cli.Command(short: "H", help: "Header 'Name: Value' (repeatable)") pub headers: Vec<str>,
    @cli.Command(short: "b", help: "Cookie header value") pub cookie: Option<str>,
    @cli.Command(short: "d", help: "Request body template") pub data: str = "",
    @cli.Command(short: "t", help: "Concurrent workers") pub threads: u64 = 40,
    @cli.Command(alias: "-rate", help: "Global requests/sec cap (0 = unlimited)") pub rate: u64 = 0,
    @cli.Command(alias: "-timeout", help: "Per-request timeout in seconds") pub timeout: u64 = 10,
    @cli.Command(alias: "-mc", help: "Match status codes/ranges") pub mc: Option<str> = Option.None,
    @cli.Command(alias: "-ms", help: "Match response sizes") pub ms: Option<str> = Option.None,
    @cli.Command(alias: "-mw", help: "Match word counts") pub mw: Option<str> = Option.None,
    @cli.Command(alias: "-ml", help: "Match line counts") pub ml: Option<str> = Option.None,
    @cli.Command(alias: "-fc", help: "Filter status codes/ranges") pub fc: Option<str> = Option.None,
    @cli.Command(alias: "-fs", help: "Filter response sizes") pub fs: Option<str> = Option.None,
    @cli.Command(alias: "-fw", help: "Filter word counts") pub fw: Option<str> = Option.None,
    @cli.Command(alias: "-fl", help: "Filter line counts") pub fl: Option<str> = Option.None,
    @cli.Command(alias: "-mmode", help: "Matcher set operator: or|and") pub mode: rules.SetMode = rules.SetMode.Or,
    @cli.Command(alias: "-fmode", help: "Filter set operator: or|and") pub fmode: rules.SetMode = rules.SetMode.Or,
    @cli.Command(alias: "-json", flag: true, help: "Newline-delimited JSON to stdout") pub json: bool = false,
    @cli.Command(short: "o", help: "Write report file") pub output: Option<str> = Option.None,
    @cli.Command(alias: "-of", help: "Report format: json|csv (requires -o)") pub of: Option<config.OutputFormat> = Option.None,
    @cli.Command(short: "s", flag: true, help: "Silent mode") pub silent: bool = false,
}
```
Define `SetMode` as `@derive(cli.Value)` (or implement `cli.Value` for it) accepting `or`/`and`; verify with tests. `config.from_args`: validates all inputs and builds `Config { url_template, wordlist_path, keyword, method (uppercase), headers (parsed + validated via http.is_valid_header + cookie appended), body_template, threads, rate, timeout_ms = timeout * 1000, matchers, filters, mmode, fmode, json, silent, output_path, output_format }`. Wordlist split: if string contains `:`, split at the last `:`, left = path, right = keyword; both must be non-empty. URL must contain keyword. `-of` requires `-o`; effective output format defaults to json.

- [ ] **Step 4: Run tests to verify they pass**

Run: `blood test -k 'args\|config\|parses ffuf\|defaults'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/args.blood src/args_tests.blood src/config.blood src/config_tests.blood
git commit -m "feat: add ffuf-style CLI and config validation"
```

---

### Task 8: Output formatting and reporter

**Files:**
- Create: `src/output.blood`, `src/output_tests.blood`

**Interfaces:**
- Consumes: `engine.{ResultRow, RunError, RunEvent, Stats}`, `config.{Config, OutputFormat}`.
- Produces:
  - `bloodfuzzer.output.format_human_row(row: ResultRow) -> str`
  - `bloodfuzzer.output.format_json_line(row: ResultRow, keyword: str) -> str`
  - `bloodfuzzer.output.format_report_json(cfg: Config, stats: Stats, rows: Vec<ResultRow>, errors: Vec<RunError>, truncated: bool) -> str`
  - `bloodfuzzer.output.format_report_csv(rows: Vec<ResultRow>) -> str`
  - `bloodfuzzer.output.summary_text(stats: Stats) -> str`
  - `bloodfuzzer.output.Reporter` with `new(cfg: Config) -> Reporter`, `on_event(mut r: Reporter, ev: RunEvent) -> bool`, `finish(mut r: Reporter, stats: Stats) -> u8 needs { std.sys.Stdio, std.sys.Fs }`

- [ ] **Step 1: Write failing tests**

`src/output_tests.blood`:
```blood
test "human row uses ffuf-like fields" {
    let r = ResultRow { input: "admin", position: 0, url: "http://x/admin", status: 200, length: 12, words: 2, lines: 1, content_type: "", redirect_location: "", duration_ns: 12_345_678 }
    assert format_human_row(r) == "admin  [Status: 200, Size: 12, Words: 2, Lines: 1, Duration: 12ms]"
}

test "json line has ffuf keys and escapes input" {
    // row input "a\"b", content-type "text/html", location "/x"
    // parse with std.json.Cursor or compare exact string:
    // {"input":{"FUZZ":"a\"b"},"position":0,"status":200,"length":12,"words":2,"lines":1,"content-type":"text/html","redirectlocation":"/x","url":"http://x/a\"b","duration":12345678,"host":"x"}
}

test "report json carries schema_version, results, capped errors flag" {
    // assert starts_with {"schema_version":1,"tool":"bloodfuzzer", and contains "results":[...], "errors_truncated":true
}

test "csv quotes commas, quotes, and newlines" {
    // row input "a,b\"c" and url with newline-ish? assert header and quoted field a,"b""c"
}

test "reporter writes NDJSON stdout, stores report, and summarizes on stderr" {
    // provide Capture; cfg json=true/output_path=Some(tmp); send Result event + Error event; finish
    // assert stdout_lines == ["{...}\n"], report file exists with schema_version 1 and result, stderr contains summary
    // json+silent => stderr empty
}

test "error detail cap 1000 sets truncated" {
    // feed 1001 RunEvent.Error events; report json contains errors_truncated:true and 1000 error entries
}
```
Use exact `format_json_line` key order from `std.json.Writer` calls in implementation; assert decoded fields too where convenient.

- [ ] **Step 2: Run tests to verify they fail**

Run: `blood test -k 'human row\|json line\|report json\|csv quotes\|reporter writes\|error detail cap'`
Expected: FAIL.

- [ ] **Step 3: Implement `src/output.blood`**

Use `std.json.Writer` for all JSON (no hand-rolled escaping). `format_json_line`: begin_object; `field_object("input", ...)` with one `field_str(keyword, row.input)`; `field_u64("position", ...)`; `field_u64("status", row.status.to_u64())`; `field_u64("length"...)`; `"words"`, `"lines"`; `field_str("content-type", ...)`; `field_str("redirectlocation", ...)`; `field_str("url", ...)`; `field_u64("duration", row.duration_ns)`; `field_str("host", template.host_of_url(row.url))`; finish. `format_report_json` uses `schema_version` first with `field_u64`, `tool`, `version` (import VERSION), `config` object (`url_template`, `wordlist`, `keyword`, `method`, `threads`, `rate`, `timeout_ms`), `stats` object (`requests`, `matches`, `filtered`, `errors`, `elapsed_ms`, `errors_truncated`), `results` array of `format_json_line`-style objects? `Writer.field_object`/`field_array` needs a builder; write a helper `write_result_fields(mut w, row, keyword)` that emits the same fields (with `input` object) inside array items. `errors` array of objects {input,url,message}. CSV escapes fields containing `,`, `"`, `\n`, `\r`. `Reporter`: on `Result` writes human/JSON line to stdout (propagating write failure as false), stores row; on `Error` increments error count and stores up to 1000 with truncation flag; `finish` prints summary to stderr unless silent, writes report atomically via `std.sys.Fs.write_atomic` if output_path set, returns 1 on report write failure else 0. Sort stored rows by `position` before report (insertion sort or `Vec.sort_by`).

- [ ] **Step 4: Run tests to verify they pass**

Run: `blood test -k 'output\|human row\|json line\|report json\|csv quotes\|reporter writes\|error detail cap'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/output.blood src/output_tests.blood
git commit -m "feat: add JSON/CSV/console output and reporter"
```

---

### Task 9: Wire `main`, signals, docs, and end-to-end verification

**Files:**
- Modify: `src/main.blood`
- Create: `src/signal.blood`, `src/signal_tests.blood` (or fold signal helper into main with tests if simpler)
- Create: `README.md`
- Modify: `src/smoke_tests.blood` (remove/replace placeholder as appropriate)

**Interfaces:**
- Consumes: all prior modules.
- Produces: working `bloodfuzzer` binary; `signal.watch(tok: std.tasks.CancelToken) -> u32 needs { std.sys.Signals, std.tasks.Tasks }` (opens SIGINT/SIGTERM watcher, polls with 100 ms timeout, cancels `tok` and returns 130/143 on signal, returns 0 when `tok` is cancelled, closes watcher).

- [ ] **Step 1: Write failing tests for signal helper and main flow seams**

`src/signal_tests.blood`:
```blood
test "watch returns immediately when token is already cancelled" {
    // provide { std.sys.Host? or Signals.Test? } Use std.sys.Signals.Test if available; otherwise test via CancelSource:
    // let src = CancelSource.new(); src.cancel(); provide { std.sys.Signals.Test? } { assert watch(src.token()) == 0 }
}
```
If testing real signal layers is awkward, keep the watcher logic thin and test the traceable `signal_exit_code` mapping (`Int -> 130`, `Term -> 143`) as pure code; report the chosen seam in the commit message. Do not add a flaky real-signal test.
Also add `src/main_tests.blood` (or in `config_tests.blood`) for the banner/summary gating? Keep `output_tests.blood` covering stderr suppression; main wiring is verified in the manual smoke step.

- [ ] **Step 2: Implement `src/main.blood` and signal helper**

Main structure:
```blood
pub fn main() -> u8 {
    provide { std.sys.Host, std.tasks.PoolTasks } {
        cli.run_as("bloodfuzzer", VERSION, |args: args.Args| -> u8 { run_cli(args) })
    }
}
```
`run_cli(args)`: `config.from_args(args)` catch → `std.sys.Stdio.eprintln("bloodfuzzer: <message>")`, return 2. Build `RequestTemplate` and `EngineConfig { threads: cfg.threads, batch_size: engine.batch_size_for(cfg.threads) }`. Build Reactor config: `ClientReactorConfig.default().with_allow_http(true).with_allow_private_ips(true).with_max_conns_per_host(cfg.threads).with_max_idle_per_host(cfg.threads).with_max_idle_total(cfg.threads)`. Inside `provide { http.DnsLookup, http.Client.Reactor(reactor_cfg), Transport.Http(cfg.timeout_ms), Pacer.Live(cfg.rate), Rules.Fixed(cfg.matchers, cfg.filters, cfg.mmode, cfg.fmode) }`:
- Print banner to stderr unless `cfg.json || cfg.silent`.
- `let reporter = output.Reporter.new(cfg)` (clone config as needed).
- `scope { let tok = std.tasks.scope_token(); let watcher = fork { signal.watch(tok) }; ... }`: run `engine.run(cfg.wordlist_path, tpl, engine_cfg, tok, |ev| reporter.on_event(ev))`; catch `std.sys.IoError` → eprintln error, cancel tok, join watcher, finish? return 1 (no report needed for startup read failure; if some batches ran, still write partial report? define: write partial report if requested, else 1). On success: `tok.cancel(); let sig = watcher.join_ok(); let finish_code = reporter.finish(stats); if sig != 0 { sig } else if finish_code != 0 { finish_code } else { 0 }`.
- Broken stdout (`on_event` false due to write failure): treat as stop; finish still runs; return 1 if write failed? Keep finish code; acceptable.
- Ensure `std.sys.Stdio.eprintln` strips/no double newline appropriately.

- [ ] **Step 3: Build and run the automated suite**

Run: `blood test && blood check && blood lint`
Expected: all tests pass; check/lint clean.

- [ ] **Step 4: Build and smoke-test the binary**

Run: `blood build bloodfuzzer.main -o /tmp/bloodfuzzer`.
Then smoke against a local server (e.g. start a simple local HTTP server serving a directory with a few files and a 404; run `/tmp/bloodfuzzer -u http://127.0.0.1:<port>/FUZZ -w <small wordlist> -mc 200 -json`; verify JSON lines, status/length/words/lines, and that filtered/404 entries stay out). Also run against a real HTTPS endpoint (e.g. `-u https://example.com/FUZZ -w <list with "">` or a known path) to verify `pkg/http` TLS behavior; record any TLS limitation and ensure it is noted in the README.
Verify `-s`, `-o out.json -of json`, `-o out.csv -of csv`, a bad `-mc` (exit 2), and SIGINT during a slow/rate-limited run (`-rate 1` with several words) exits 130, prints partial summary, and still writes `-o`.

- [ ] **Step 5: Write `README.md`**

Include: what it is, install/build (`blood build bloodfuzzer.main -o bloodfuzzer`), all v1 flags and defaults, examples (path fuzz, matchers/filters, JSON, report, rate/concurrency, custom keyword), JSON NDJSON field reference (ffuf-compatible), report schema (`schema_version: 1`), exit codes, and known limitations (TLS unaudited/pre-alpha, IPv4-only, no skip-verify/autocalibration/recursion/modes/MCP yet; raw literal substitution, no encoders; metrics follow ffuf word/line counting).

- [ ] **Step 6: Final gates and commit**

Run: `blood test && blood check && blood lint && blood build bloodfuzzer.main -o /tmp/bloodfuzzer`
Expected: all pass.
```bash
git add src/main.blood src/signal.blood src/signal_tests.blood README.md docs/superpowers
git commit -m "feat: wire CLI, output, signals, and docs for bloodfuzzer v1"
```

---

## Self-review notes

- Spec coverage: all v1 flags, metrics, matcher/filter semantics, literal substitution, no synthetic headers, streaming wordlist, bounded batches, rate pacer, cancellation, stdout purity, report schema, exit codes, and later-milestone seams (Rules/Transport/Pacer services + engine callback) are covered by Tasks 0–9.
- Deliberate deviations from the spec text are reflected back into the design doc: batch-order live output; slot pacer in place of `pkg/ratelimit`; `for_n_bounded` batches in place of a channel worker queue.
- Type/name consistency: module names `metrics`, `rules`, `http_types`, `template`, `wordlist`, `pacer`, `transport`, `engine`, `args`, `config`, `output`, `signal`; `RunEvent`, `ResultRow`, `RunError`, `Stats`, `Outcome` (`Matched`/`Filtered`/`Error`/`Cancelled`) are referenced consistently.
- Later milestones (not in this plan): autocalibration, `-k`, recursion, vhost/param modes, raw requests, proxy/auth, regex/time matchers, multiple wordlists, MCP subcommand over `pkg/jsonrpc`.
