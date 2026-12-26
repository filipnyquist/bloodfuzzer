# bloodfuzzer MCP Server Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `bloodfuzzer mcp`, a stdio MCP server exposing a `fuzz` tool backed by the same config validation, calibration, engine, and JSON result schema as the CLI.

**Architecture:** Extract shared calibration/engine execution into `src/scan.blood`; add `output.format_scan_result_json`; add a `Command { Fuzz(Args), Mcp(McpArgs) }` CLI enum; implement `src/mcp.blood` with JSON-RPC dispatch and stdio loop using `std.json.Cursor`/`Writer`.

**Tech Stack:** Blood, existing `bloodfuzzer` modules, `std.json`, `std.sys.Stdio`.

**Spec:** `/home/mrmime/Projects/bloodfuzzer/docs/superpowers/specs/2026-12-26-mcp-design.md`

## Global Constraints

- Zero `unsafe`, no FFI, no new scripts; `pub`/`priv` on all new items.
- `bloodfuzzer mcp` uses newline-delimited JSON-RPC 2.0 on stdin/stdout; stdout carries only protocol messages.
- Protocol version `2026-07-28`; `initialize` returns `tools: {}` capability and serverInfo `bloodfuzzer`.
- `fuzz` args mirror CLI flags in `args.Args`; validation goes through `config.from_args`.
- `limit` clamps result rows 1..1000 (default 100); error details cap 20; stats stay exact.
- Tool result text is JSON with `schema_version: 1`, stats, calibration line, results, errors, truncation flags.
- CLI flags and behavior unchanged; existing 79 tests stay green.
- Finish gate: `blood test`, `blood check`, `blood lint src`, `blood build bloodfuzzer.main -o /tmp/bloodfuzzer`.

## Review Focus

- MCP stdout purity and JSON-RPC envelope/id handling (string, numeric, null, notifications, parse errors).
- Config validation parity between CLI and `fuzz` tool arguments, including defaults and keyword rules.
- Result/error caps with exact stats; autocalibration status reflected in payload.
- Synchronous tool errors (`isError: true`) vs JSON-RPC errors, and no process crash on bad params.
- Signal/scope cleanup and nested Reactor provide per tool call.

---

### Task 1: Shared scan execution (`src/scan.blood`) + main refactor

**Files:**
- Create: `src/scan.blood`, `src/scan_tests.blood`
- Modify: `src/main.blood`

**Interfaces:**
- `bloodfuzzer.scan.prepare(cfg: config.Config, tok: std.tasks.CancelToken) -> Option<calibrate.CalibrationResult> needs { std.tasks.Tasks, http_types.Transport, pacer.Pacer, std.sys.Random }`
- `bloodfuzzer.scan.fuzz(cfg: config.Config, baseline: rules.BaselineFilter, tok: std.tasks.CancelToken, on_event: |engine.RunEvent| -> bool from {}) -> Result<engine.Stats, engine.EngineError> needs { std.sys.Fs, std.sys.Clock, std.tasks.Tasks, http_types.Transport, pacer.Pacer }`

- [ ] Write failing scan tests: `prepare` returns `None` when autocalibrate false; returns calibration with provided probes; `fuzz` runs with FakeTransport and applies baseline filter; returns EmptyWordlist/Io errors.
- [ ] Implement `scan.blood`, replace `choose_baseline` and inline engine run in `main.blood` with `scan.prepare` + `scan.fuzz`; print calibration line from `prepare` result.
- [ ] Run `blood test`, `blood check`, and re-smoke `-ac` CLI.
- [ ] Commit `refactor: share scan execution between CLI and future frontends`.

### Task 2: MCP scan payload formatter

**Files:**
- Modify: `src/output.blood`, `src/output_tests.blood`

**Interfaces:**
- `bloodfuzzer.output.format_scan_result_json(cfg: config.Config, stats: engine.Stats, rows: Vec<engine.ResultRow>, results_truncated: bool, errors: Vec<engine.RunError>, errors_truncated: bool, calibration: str) -> str`

- [ ] Write failing tests for exact schema keys/order, empty calibration, truncation flags, and errors array.
- [ ] Implement using `std.json.Writer` + existing result field writer.
- [ ] Run `blood test`, commit `feat: add MCP scan result JSON payload`.

### Task 3: CLI command enum (`fuzz` root + `mcp`)

**Files:**
- Modify: `src/args.blood`, `src/args_tests.blood`, `src/main.blood`

**Interfaces:**
- `bloodfuzzer.args.Command` (`@derive(cli.Command)`) with `@cli.Command(root: true) Fuzz(Args)` and `Mcp(McpArgs)`.

- [ ] Write failing tests: `cli.parse<args.Command>(["-u","http://x/FUZZ","-w","list"])` is `Fuzz`; `cli.parse<args.Command>(["mcp"])` is `Mcp`; help lists both.
- [ ] Implement enum + `McpArgs`; main parses `Command` and dispatches to MCP.
- [ ] Run `blood test`; commit `feat: add mcp subcommand surface`.

### Task 4: MCP dispatch, fuzz tool, stdio loop

**Files:**
- Create: `src/mcp.blood`, `src/mcp_tests.blood`

**Interfaces:**
- `bloodfuzzer.mcp.dispatch(payload: str) -> McpReply needs { ...host services... }`
- `bloodfuzzer.mcp.run_stdio() -> () needs { ...host services + Stdio... }`
- `McpReply { body: str, has_response: bool }`
- `FuzzArgs` JSON struct + conversion to `args.Args` + `config.from_args`.

- [ ] Write failing dispatch tests for initialize/discover/ping/notifications/tools/list/unknown method/bad JSON/unknown tool/bad config/`tools/call fuzz` (local loopback server + temp wordlist, checks result JSON, limit truncation, calibration field, `isError`).
- [ ] Implement dispatch + tool runner (nested Reactor/Transport/Pacer provide per call; collect events; caps).
- [ ] Implement stdio loop (newline buffer; stdout pure; skip empty lines; handle EOF).
- [ ] Run `blood test`, `blood check`, `blood lint src`; commit `feat: add stdio MCP server with fuzz tool`.

### Task 5: Docs, smoke, finalization

- [ ] Update README (MCP section, usage example, layout, limitations/roadmap; remove "no MCP server yet", mention `mcp`).
- [ ] Manual pipe smoke: initialize/tools/list/tools/call fuzz over `bloodfuzzer mcp` with a local server; verify stdout is pure JSON-RPC and results match.
- [ ] `blood test` (all green), `blood check`, `blood lint src`, `blood build`.
- [ ] Commit docs; push `dev` to origin.
