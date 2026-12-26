# bloodfuzzer Autocalibration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `-ac`/`-acc` autocalibration with built-in probes, conservative baseline selection, a `Rules.WithBaseline` layer, and clear stderr reporting.

**Architecture:** Keep probe execution behind the existing `Transport`/`Pacer` services; put pure sample analysis and probe generation in `src/calibrate.blood`; add `BaselineFilter` and `Rules.WithBaseline` to `src/rules.blood`; wire calibration in `main.blood` before engine execution so the same cancel scope and signal watcher cover both phases.

**Tech Stack:** Blood, existing `bloodfuzzer` modules and services.

**Spec:** `/home/mrmime/Projects/bloodfuzzer/docs/superpowers/specs/2026-12-26-autocalibration-design.md`

## Global Constraints

- Zero `unsafe`, no FFI, no new scripts; every new item/field `pub` or `priv`.
- `-ac` enables built-in probes; `-acc STR` repeatable, implies `-ac`, replaces built-ins; at least two non-empty probes or config error (exit 2).
- Built-ins: 4 distinct 24-char probes (two random hex, dotfile `.` + 23 hex, directory 23 hex + `/`).
- Analysis: only eligible probes (transport ok + user matcher/filter `Match`); unique-mode exact `(length, words, lines)` with count >= 2 → `Size`; else common `Size` → `Words` → `Lines`; else none; fewer than 2 eligible → none.
- Baseline filter is evaluated before user rules in `Rules.WithBaseline`; user rules are otherwise unchanged.
- Probe failures are ignored (not run-fatal); calibration respects cancellation, transport, timeout, headers/body/method, and pacer.
- Stderr calibration line unless `-s`; output NDJSON stays stdout-pure; README/spec updated.
- Finish gate: `blood test`, `blood check`, `blood lint src`, `blood build bloodfuzzer.main -o /tmp/bloodfuzzer`.

## Review Focus

- Probes whose responses reflect their own path (fixed-length built-ins keep size stable) and dynamic responses where only words/lines are stable.
- Ineligible probes (404 under default matcher, user filter hits) must not set a baseline.
- Fewer than 2 eligible probes, transport errors, and cancellation during calibration must not create filters or fail the run.
- `Rules.WithBaseline` must not weaken user matchers/filters or baseline-filter an otherwise matching real page's different signature.
- `-ac` with `-acc` (0, 1, empty, multiple) and `-s`/`-json` stream purity.

---

### Task 1: `BaselineFilter` and `Rules.WithBaseline`

**Files:**
- Modify: `src/rules.blood`
- Modify: `src/rules_tests.blood`

**Interfaces:**
- Produces:
  - `bloodfuzzer.rules.BaselineMetric { Size, Words, Lines }` (`Copy`, `Eq`)
  - `bloodfuzzer.rules.BaselineFilter { pub metric: Option<BaselineMetric> = Option.None, pub value: u64 = 0u64 }` (`Copy`, `Eq`)
  - `BaselineFilter.none() -> BaselineFilter`
  - `BaselineFilter.is_some(b) -> bool`
  - `BaselineFilter.matches(b, length: u64, words: u64, lines: u64) -> bool`
  - `BaselineFilter.describe(b) -> str`
  - `layer Rules.WithBaseline(m: MatcherSet, f: FilterSet, mmode: SetMode, fmode: SetMode, baseline: BaselineFilter): Rules`

- [ ] **Step 1: Write failing tests in `src/rules_tests.blood`**
  - `BaselineFilter.none().is_some() == false`; `.matches(1,1,1) == false`; `.describe() == "none"`.
  - `BaselineFilter Size/10` matches only length 10; `Words/2` only words 2; `Lines/3` only lines 3; describe returns `"size=10"`, `"words=2"`, `"lines=3"`.
  - `provide { rules.Rules.WithBaseline(m, f, Or, Or, baseline) }`: a response matching the baseline is `Decision.Filtered`; a different size with user matcher pass is `Decision.Match`; a user-filtered response is `Filtered`; a response failing user matcher is `Filtered`.

- [ ] **Step 2: Run them red**

Run: `blood test -k 'baseline'` (or full `blood test`)
Expected: FAIL/unbound until implemented.

- [ ] **Step 3: Implement in `src/rules.blood`**

Add the types/functions after `FilterSet`; `matches` checks only the selected metric; `describe` returns `none` or `<lowercase metric>=<value>`. Add the layer:
```blood
pub layer Rules.WithBaseline(m: MatcherSet, f: FilterSet, mmode: SetMode, fmode: SetMode, baseline: BaselineFilter): Rules {
    fn decide(status: u16, length: u64, words: u64, lines: u64) -> Decision {
        if baseline.matches(length, words, lines) {
            Decision.Filtered
        } else {
            evaluate(m, f, mmode, fmode, status, length, words, lines)
        }
    }
}
```

- [ ] **Step 4: Run tests green**

Run: `blood test`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/rules.blood src/rules_tests.blood
git commit -m "feat: add calibrated baseline filter rules"
```

---

### Task 2: `-ac` / `-acc` CLI and config

**Files:**
- Modify: `src/args.blood`, `src/args_tests.blood`
- Modify: `src/config.blood`, `src/config_tests.blood`

**Interfaces:**
- Produces:
  - `Args.autocalibrate: bool` (`@cli.Command(alias: "-ac", help: ...)`)
  - `Args.acc: Vec<str>` (`@cli.Command(alias: "-acc", help: ...)`)
  - `Config.autocalibrate: bool`
  - `Config.calibration_probes: Vec<str>`

- [ ] **Step 1: Write failing tests**
  - Args: `-ac` parses true; `-acc a -acc b` yields two values; defaults false/empty.
  - Config: `-ac` sets `autocalibrate=true` and empty probes (built-ins); `-acc one -acc two` implies `autocalibrate=true` and stores probes; `-acc ""` is a config error; exactly one `-acc` value is a config error; `-acc` plus `-ac` fine; `-ac` absent + no `-acc` false.

- [ ] **Step 2: Run red** — `blood test` (new symbols/tests fail).

- [ ] **Step 3: Implement**

Add fields to `Args` with aliases (`-ac` flag, `-acc` Vec option). In `config.from_args`: `let autocalibrate: bool = a.autocalibrate || a.acc.len() > 0u64`; if `A.acc.len() > 0 && A.acc.len() < 2` → `ConfigError` "autocalibration needs at least two probes"; reject any empty probe value; store cloned probes; pass fields into `Config`.

- [ ] **Step 4: Run green** — `blood test`.

- [ ] **Step 5: Commit**

```bash
git add src/args.blood src/args_tests.blood src/config.blood src/config_tests.blood
git commit -m "feat: add -ac and -acc autocalibration flags"
```

---

### Task 3: Probe generation and pure analysis

**Files:**
- Create: `src/calibrate.blood`, `src/calibrate_tests.blood`

**Interfaces:**
- Produces:
  - `bloodfuzzer.calibrate.ProbeSample { pub input: str, pub sent: bool, pub succeeded: bool, pub eligible: bool, pub length: u64, pub words: u64, pub lines: u64 }`
  - `bloodfuzzer.calibrate.CalibrationResult { pub filter: rules.BaselineFilter, pub sent: u64, pub succeeded: u64, pub eligible: u64 }`
  - `default_probes() -> Vec<str> needs { std.sys.Random }`
  - `default_probes_deterministic(seed: Vec<u8>) -> Vec<str>` (pure helper for tests)
  - `analyze(samples: Vec<ProbeSample>) -> CalibrationResult`
  - `describe(result: CalibrationResult) -> str`

- [ ] **Step 1: Write failing tests in `src/calibrate_tests.blood`**
  - `default_probes()` under `provide { std.sys.Random.Fixed }` returns 4 distinct strings, each length 24; shapes: probes[2] starts `.`, probes[3] ends `/`, probes[0]/[1] plain.
  - Same deterministic seed produces same probes; different seeds differ.
  - analysis: four eligible same `(100,10,2)` → filter size 100, eligible 4, sent 4, succeeded 4; `describe` contains `size=100`.
  - size differs but words same across all → words filter; sizes+words differ but lines same → lines; all differ → none, describe `no stable baseline`.
  - unique mode: two plain `(100,10,2)` + two distinct others → size 100.
  - tie 2+2 with common words across all → words; tie 2+2 with no common metric → none.
  - fewer than 2 eligible (rest ineligible/failed/unsent) → none, eligible count correct; describe `insufficient matching probes`.
  - ineligible and failed probes don't influence metrics.

- [ ] **Step 2: Run red** — `blood test`.

- [ ] **Step 3: Implement `src/calibrate.blood` pure parts**

`default_probes_deterministic(seed: Vec<u8>)`: need 12 random bytes per probe; mix probe index into byte 11/10 with XOR so fixed seed yields distinct probes; hex-encode; return four 24-char shapes: full 24 hex; second 24 hex; `"." + hex[0..23]`? Build as described with 11.5 bytes? Simpler: generate 24-char hex token for each probe then modify:
- token0 = hex(seed) where seed 12 bytes → 24 chars
- token1 = hex(seed with last byte ^ 1) → 24 chars
- dotfile: "." + token2[0..23] where token2 seeded with last byte ^2
- dir: token3[0..23] + "/" where token3 seeded with last byte ^3
All 24 chars, distinct shapes because dot/dir differ from plain, and plain tokens differ at last hex unless collision? XOR byte 11 changes last 2 hex chars, so distinct. Need hex helper local.
`default_probes()`: for i in 0..4: `let seed = try { std.sys.Random.bytes(12u64)? } catch { std.os.Errno { .. } => fallback_seed() }`; fallback seed maybe Vec of bytes derived from i? But default_probes_deterministic handles index XOR via seed; if fallback all zero, still distinct because XOR per probe? Wait if we call Random.bytes per probe and XOR the last byte with index inside default_probes_deterministic? My design mixes index into seed; if default_probes calls Random.bytes(12) per probe and passes seed, then two calls under Fixed both same seed; need index mixing in default_probes: after bytes, `seed[11] = seed[11] ^ index.to_u8()`? Or pass each seed to helper that mixes? Let's design `default_probes_deterministic(seed: Vec<u8>) -> Vec<str>`: clones seed per probe and XOR last byte with probe index (1? for plain 0/1 need distinct: XOR with i+1? plain0 XOR1, plain1 XOR2 distinct maybe both differ; use XOR with i (0,1,2,3) → plain0 seed^0, plain1 seed^1 distinct; dotfile i=2 token differs; dir i=3). If seed is 12 zero bytes: tokens 0..3 differ. But dotfile uses "." + token2[0..23], plain uses token0 full; shapes distinct; dir token3[0..23] + "/". Good. `default_probes()` calls Random.bytes(12) once; catch Errno → seed zeros (Vec of 12 zeros). Then default_probes_deterministic(seed). Need fallback Vec zeros creation: `let seed: Vec<u8> = []` loop push 0u8 12 times.
`describe`: e.g.:
- if filter.is_some: `"calibration: filtered ${filter.describe()} (${eligible}/${sent} probes)"`; maybe succeeded? Spec line says `3/4 probes`; use eligible/sent? If transport errors, sent counts attempts? Define sent = total samples (probes attempted), succeeded = transport successes, eligible. Line should show eligible/sent? Reviewer design says `(3/4 probes)`; use eligible/sent? If 4 probes sent, 3 succeeded, 1 eligible, `1/4`. Maybe mention succeeded? Could say `(eligible/succeeded of sent)`. Simpler `"calibration: filtered size=4242 (3/4 probes)"` using eligible/sent. `no stable baseline (4/4 probes)`; `insufficient matching probes (1/4 probes)`. Tests check substrings.
`analyze`: implement grouping with Vec of (sig, count) manual; unique max count >=2 and strictly greater than second max; then fallback common. Need careful with eligible <2. `sent` = samples.len() as u64 (all attempts); succeeded = count succeeded; eligible count. For cancelled unsent samples sent=false; maybe sent counts only sent? "sent" field; should reflect attempts? Let's define slightly: ProbeSample sent true if request attempted; sent count = samples with sent; succeeded count = succeeded; eligible count. Total probes = samples.len()? describe uses sent? If cancellation, some unsent; sent counter more accurate. Let's define `sent` in result as number of samples attempted (sent true), `eligible` count; describe `eligible/sent`? In `default` all sent. Use total samples for denominator? Hmm design says `(3/4 probes)`; probes count = sent attempts; use `sent`? If 0 sent due cancel → "0/0". Fine. Tests will assert fields: for four valid samples sent 4 succeeded 4 eligible 4. For fewer eligible: sent 4 maybe succeeded 3, eligible 1; describe uses `eligible/sent` = 1/4. Good.
- `ProbeSample` fields: input needed? maybe for diagnostics; include `pub input: str` but constructing in tests needs input; could omit input? Design spec had input; include for possible error messages; tests set. Fine. `sent` bool; `succeeded`; `eligible`; length/words/lines. If not succeeded metrics 0 ignored.

- [ ] **Step 4: Run green** — `blood test`.
- [ ] **Step 5: Commit**

```bash
git add src/calibrate.blood src/calibrate_tests.blood
git commit -m "feat: add probe generation and calibration analysis"
```

---

### Task 4: Probe execution through Transport and Pacer

**Files:**
- Modify: `src/calibrate.blood`, `src/calibrate_tests.blood`

**Interfaces:**
- Produces:
  - `calibrate(tpl: template.RequestTemplate, probes: Vec<str>, matchers: rules.MatcherSet, filters: rules.FilterSet, mmode: rules.SetMode, fmode: rules.SetMode, max_concurrency: u64, cancel: std.tasks.CancelToken) -> CalibrationResult needs { std.sys.Clock, std.tasks.Tasks, http_types.Transport, pacer.Pacer }`

- [ ] **Step 1: Write failing tests using a fake `Transport` layer (reuse/create scripted fake in `calibrate_tests.blood`)**
  - Two eligible probes returning same body/size → result filter size with `sent == 2`, `eligible == 2`; both probes actually sent through transport once.
  - One probe 404 under matcher `200-299` (eligible=false), one 200 same body → eligible 1 → no filter.
  - User filter excluding probe response → ineligible.
  - Transport error probe ignored (succeeded false), others still analyzed.
  - Pre-cancelled token → no probes sent (`sent == 0`).
  - `Pacer` acquire failure (cancelled) → no request sent; sample unsent.
  - Custom probes from args are used verbatim (request URLs end with the given strings).

- [ ] **Step 2: Run red** — `blood test`.

- [ ] **Step 3: Implement `calibrate` in `src/calibrate.blood`**

For each probe index `i`, worker:
- if `cancel.is_cancelled()` → unsent sample.
- `Pacer.acquire()` catch `Cancelled` → unsent sample.
- render `tpl.render(probe.clone())`; timer start (clock); `Transport.send(req)` catch `TransportError`: if cancelled → unsent? or failed succeeded=false; mark `sent=true, succeeded=false, eligible=false`; return.
- on response: length/words/lines; `eligible = rules.evaluate(matchers, filters, mmode, fmode, status, length, words, lines) is Decision.Match`; return sample with sent=true, succeeded=true, metrics.
Run workers via `std.tasks.for_n_bounded<ProbeSample>(probes.len(), max_concurrency clamped 1..64.min(len), |i| ...)`; collect Vec, then `analyze(samples)`. Note cancellation mid-run: workers' Pacer cancels; outcome samples may be unsent; analyze counts.

- [ ] **Step 4: Run green** — `blood test`.
- [ ] **Step 5: Commit**

```bash
git add src/calibrate.blood src/calibrate_tests.blood
git commit -m "feat: execute calibration probes through transport and pacer"
```

---

### Task 5: Wire main, docs, and verify

**Files:**
- Modify: `src/main.blood`, `README.md`, `docs/superpowers/specs/2026-12-26-autocalibration-design.md` if finalized details differ.

- [ ] **Step 1: Wire `main.blood`**
  - After transport/pacer provides, create watcher scope and run calibration on the main thread with the scope token:
    - determine probes: `cfg.calibration_probes` if non-empty else `calibrate.default_probes()`;
    - if `cfg.autocalibrate`: `let cal = calibrate.calibrate(tpl, probes, matchers, filters, mmode, fmode, threads, tok)`; if `!silent` print `calibrate.describe(cal)` to stderr.
    - otherwise `cal = rules.BaselineFilter.none()`.
  - Provide `rules.Rules.WithBaseline(matchers, filters, mmode, fmode, cal)` and run `engine.run` in the same scope/cancel path so SIGINT during calibration still cancels and exits via the existing partial-report path. If catalog calibration labels aren't recorded in report, keep report schema unchanged.
  - Existing modes (`-s`, `-json`, reports) unchanged.
  - Reuse `engine.MAX_WORKERS`/`worker_count` instead of hardcoding.

- [ ] **Step 2: Update `README.md`**
  - Flags table rows `-ac`, `-acc`; section "Autocalibration" describing built-in probes, eligibility, size→words→lines selection, custom `-acc`, stderr line, limitations (single shared baseline; per-host `-ach` later; probes count against rate limit).

- [ ] **Step 3: Automated gates**
  - `blood test`, `blood check`, `blood lint src`, `blood build bloodfuzzer.main -o /tmp/bloodfuzzer` all green.

- [ ] **Step 4: Live smoke tests**
  - Local server returning a fixed soft-404 body for missing paths and a different body for an existing path: run with `-ac -mc 200` and verify the soft-404 noise is hidden and stderr shows `calibration: filtered size=...`; existing real path still appears.
  - Local server where probes return 404 (default matcher excludes) → `calibration: insufficient matching probes` and no filter.
  - `-acc` custom probes with a server checking they were requested.
  - `-s` suppresses calibration line; `-json` stdout remains pure NDJSON.
  - Rate-limited calibration respects `-rate`.
  - SIGINT during calibration exits 130 and writes partial/empty report as before.
  - `-ac -acc onlyone` exits 2; `-ac -acc ""` exits 2.

- [ ] **Step 5: Update design doc status/details if needed; commit**

```bash
git add src/main.blood README.md docs/superpowers
git commit -m "feat: wire autocalibration into the fuzzer CLI"
```
