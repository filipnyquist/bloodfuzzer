# bloodfuzzer MCP server — design

Date: 2026-12-26
Status: implemented

## Intent

Expose bloodfuzzer to MCP clients as a local stdio server (`bloodfuzzer mcp`) so an agent can run
path discovery through the same validated configuration, autocalibration baseline, bounded engine,
and result schema as the CLI.

## Surface

```
bloodfuzzer mcp
```

Newline-delimited JSON-RPC 2.0 on stdin/stdout (MCP stdio transport). stdout carries only protocol
messages; nothing else is printed. The protocol version is `2026-07-28`, with `server/discover`
listing supported compatibility versions (`2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`).

Methods:
- `initialize` → capabilities `tools: {}`, serverInfo `bloodfuzzer`/version, instructions.
- `server/discover` → version list + server info.
- `ping` → `{}`.
- `notifications/initialized` (and other notifications) → no response.
- `tools/list` → one `fuzz` tool with JSON Schema.
- `tools/call` with `name: "fuzz"` → run a scan and return a JSON text payload.
- Unknown method → `-32601`; malformed JSON → `-32700`; bad params/unknown tool → `-32602`.

## `fuzz` tool

Arguments mirror the CLI flags, with defaults:

| Field | Type | Default |
|---|---|---|
| `url` | string (required, keyword template) | — |
| `wordlist` | string (required, `FILE` or `FILE:KEYWORD`) | — |
| `method` | string | `GET` |
| `headers` | array of `"Name: Value"` strings | `[]` |
| `cookie`, `data` | string | `""` |
| `threads`, `rate`, `timeout` | integer | `40`, `0`, `10` |
| `mc`, `ms`, `mw`, `ml` | string range specs | absent (default status matcher) |
| `fc`, `fs`, `fw`, `fl` | string range specs | absent |
| `mmode`, `fmode` | `"or"` / `"and"` | `"or"` |
| `autocalibrate` | boolean | `false` |
| `acc` | array of custom probe strings | `[]` (built-ins when autocalibrating) |
| `limit` | integer result cap (1..1000) | `100` |

Arguments are converted to `args.Args` and validated by `config.from_args`, so CLI and MCP behavior
can never drift. Tool result payload (text JSON, `schema_version: 1`):

```json
{
  "schema_version": 1,
  "stats": { "requests": 0, "matches": 0, "filtered": 0, "errors": 0, "elapsed_ms": 0,
             "wordlist_lines": 0, "wordlist_malformed": 0 },
  "calibration": "",
  "results": [],
  "results_truncated": false,
  "errors": [],
  "errors_truncated": false
}
```

`results` is capped at `limit`; `stats.matches` still reports the full count. Error details are
capped at 20 entries; `stats.errors` is exact. `calibration` is the human calibration status line
(or empty when `-ac` is off). Invalid config or a fatal wordlist failure returns a tool result with
`isError: true` and a readable message.

## Shared scan execution

`src/scan.blood` owns `prepare` (autocalibration baseline selection) and `fuzz` (engine execution
with `Rules.WithBaseline`). The CLI and MCP tool both provide the same transport/pacer layers and
call into it. MCP has no REPL banner/output; it runs on its own `provide` stack per tool call and
collects events with a callback up to the result/error caps.

## Non-goals

- Long-running async jobs, streaming progress notifications, and client cancellation of an
  in-flight scan (v1 tool calls are synchronous).
- HTTP/Streamable-HTTP MCP transport; stdio only.
- Resources/prompts.

## Testing

- `scan`: prepare/fuzz behavior via engine test services.
- `output.format_scan_result_json`: schema, caps, truncation, errors, calibration field.
- `args.Command`: root fuzz flags and `mcp` subcommand parse.
- `mcp.dispatch`: initialize, discover, ping, notifications, tools/list, unknown method/tool,
  invalid JSON, config validation errors, and a live `tools/call fuzz` against a local server.
- Manual pipe smoke: `printf ... | bloodfuzzer mcp` leaves stdout pure JSON-RPC.
