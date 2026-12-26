# bloodfuzzer autocalibration — design

Date: 2026-12-26
Status: implemented

## Intent

Add `-ac` autocalibration so a daily ffuf run stops drowning in soft-404 noise without
hand-tuning `-fs/-fw/-fl` first. Probes run once before fuzzing, learn the target's
baseline for paths that almost certainly do not exist, and turn that baseline into an
automatic filter. `-acc STR` lets the user supply custom probe values instead of the
built-in set.

## Goals

- One flag to enable (`-ac`); optional repeatable `-acc` overrides the built-in probes.
- Probes are real requests through the same transport, pacer, and timeout policy, so
  they respect `-rate`, TLS, headers, cookies, body, and method.
- Only probes that user matchers/filters would show can teach a baseline, matching
  ffuf's contract ("calibration never invents a filter for traffic you never see").
- Conservative analysis: only filter an observed, repeatable probe signature; print a
  clear stderr line explaining what was calibrated.
- Existing user rules remain authoritative: calibrated baseline is a separate filter,
  never mutates or weakens `-mc/-fc/-mmode/-fmode` semantics.

## Non-goals

- Per-host calibration (`-ach`), ffuf JSON strategy files, and `-acs` stacking.
- Calibrating elapsed-time/duration baselines.
- Filtering by status code in the baseline (ffuf's calibration uses size, words, lines;
  status filtering would hide every 200 on a wildcard-200 server).

## CLI

| Flag | Meaning | Default |
|---|---|---|
| `-ac` | Run calibration probes before fuzzing | off |
| `-acc STR` | Custom probe value; repeatable, implies `-ac`, replaces built-ins; at least 2 probes required | built-in set |

Built-in probe set (4 values, all 24 characters long so reflected probes keep a stable
size):
1. random 24-char lowercase hex token
2. a second random 24-char hex token (index-mixed so it differs from #1)
3. dotfile shape: `.` + 23 random hex chars
4. directory shape: 23 random hex chars + `/`

With `-acc`, the supplied values are used verbatim as the entire probe set, substituted
for the configured keyword like any wordlist input.

## Analysis

`calibrate` sends the probes (bounded concurrency, cancellable through the scope token)
and collects samples. A sample is **eligible** when its request succeeded and
`rules.evaluate(matchers, filters, mmode, fmode, ...)` is `Match` (the user's own rules,
without the calibrated baseline). Transport errors and ineligible probes are ignored.

Pure `analyze(samples)` chooses:
1. Fewer than two eligible samples → no baseline filter.
2. Group eligible samples by exact `(length, words, lines)`. If one group is a unique
   mode with count >= 2, use its signature; prefer `Size`. (This lets plain random
   probes win even when a dotfile/directory probe takes a different route.)
3. Otherwise, if all eligible samples share `length`, filter `Size`; else if all share
   `words`, filter `Words`; else if all share `lines`, filter `Lines`; else no filter.

`BaselineFilter { metric: Option<BaselineMetric { Size, Words, Lines }>, value: u64 }`
lives in `rules`. `Rules.WithBaseline(matchers, filters, mmode, fmode, baseline)` filters
a response when the baseline matches, then applies the normal user rules.

## Reports and errors

- Stderr line (printed unless `-s`): `calibration: filtered size=4242 (3/4 probes)` or
  `calibration: no stable baseline (4/4 probes)` or `calibration: insufficient matching
  probes (1/4 probes)`.
- `-ac` with fewer than two `-acc` values or an empty `-acc` value is a config error
  (exit 2).
- Calibration probe transport errors do not fail the run; they only reduce the sample
  set.
- Cancellation during calibration stops the run promptly and still finishes normally
  (report/summary/exit code path).

## Code shape

- `src/rules.blood`: `BaselineMetric`, `BaselineFilter`, `Rules.WithBaseline`.
- `src/calibrate.blood`: `ProbeSample`, `CalibrationResult`, `default_probes`,
  `analyze`, `calibrate`, `describe`.
- `src/args.blood` / `src/config.blood`: `-ac`, `-acc`; `Config.autocalibrate`,
  `Config.calibration_probes`.
- `src/main.blood`: calibrate before running the engine, then provide
  `Rules.WithBaseline` for the fuzz phase; reuse the existing signal/cancel plumbing.

## Testing

- Pure analysis: unique mode signature, size/words/lines fallback, ties, insufficient
  eligible samples, ineligible probes ignored, empty probes.
- Probe generation: four distinct 24-char values with the expected shapes.
- Execution with fake transport: eligible/ineligible/error samples, pacer calls,
  cancellation, baseline filter applied by `Rules.WithBaseline`.
- CLI/config: `-ac`, `-acc` implies `-ac`, repeatable custom probes, fewer than two
  custom probes rejected, empty custom probe rejected.
- Live smoke: soft-404 local server hides noise with `-ac` and reports calibration on
  stderr; real target sanity check.
