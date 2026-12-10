# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.fluentedi/tools MCP server (v1.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `time_now`, `time_convert`, `time_diff`, `time_window`, `cron_next`, `json_query`, `json_repair`, `doc_extract`, `hash`, `math_eval`, `http_check`, `http_assert`, `domain_lookup`, `edi_parse`, `edi_validate`, `edi_build` — the kept captured surface, 16 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `edipocket error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
