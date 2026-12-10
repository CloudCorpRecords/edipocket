# edipocket

Time, JSON, EDI and HTTP utilities: clocks, cron, transforms, digests, checks and lookups. edipocket is a local forwarding client for the hosted MCP service at fluentedi.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`time_now`** — Returns the authoritative current time in one or more timezones, with UTC offset, ISO week number, day of year, weekend flag, and daylight-saving state.
- **`time_convert`** — Converts one instant into any number of timezones, handling daylight saving transitions correctly. Required: `to`.
- **`time_diff`** — Computes the elapsed time between two instants: exact totals in each unit, a calendar breakdown (years/months/days rather than 'thirteen and a half months'), the count of weekdays in between, and a human phrase.
- **`time_window`** — Answers the questions a deadline actually poses: is this instant inside the window, how long until it opens or closes, and if it is outside, by how much. Required: `start`.
- **`cron_next`** — Parses a standard 5-field cron expression (or 6-field with leading seconds, or a macro like @daily), validates it, describes it in plain English, and computes the next run times in a given timezone with daylight-saving handled. Required: `expression`.
- **`json_query`** — Runs a JSONPath query and returns the matching values with their concrete paths. Required: `json`, `path`.
- **`json_repair`** — Takes JSON that almost parses and makes it parse: markdown code fences, prose wrapped around the object, trailing commas, single or smart quotes, unquoted keys, Python True/False/None, comments, NaN, and brackets left open by a truncated response. Required: `input`.
- **`doc_extract`** — Converts a document to markdown or plain text: pass a public URL or the file itself as base64, and get back the content with headings, tables and lists preserved, at a fraction of the tokens that rendered pages cost.
- **`hash`** — Computes cryptographic digests and HMAC signatures. Required: `input`.
- **`math_eval`** — Evaluates arithmetic with correct operator precedence, parentheses, exponentiation, factorials, named variables and 30+ functions. Required: `expression`.
- **`http_check`** — Resolves a URL and reports what actually happens to it — final status, the full redirect chain, content type and page title. Required: `url`.
- **`http_assert`** — The difference between an agent believing it succeeded and knowing it did. Required: `url`.
- **`domain_lookup`** — Answers the questions WHOIS used to answer, over RDAP — the structured protocol the registries themselves now serve — with no key and no scraping: who registered a domain, when it expires, which registrar and nameservers it uses, whether transfers are locked, and whether DNSSEC is signed. Required: `query`.
- **`edi_parse`** — Reads a raw ASC X12 interchange and returns it as JSON: delimiters taken from the ISA header, the ISA/GS/ST envelope decoded, every segment split into named elements, and a document-specific summary - purchase order lines for an 850, the HL shipment hierarchy and SSCCs for an 856, invoice totals ... Required: `input`.
- **`edi_validate`** — Runs the structural checks a trading partner runs before rejecting a file: control numbers matching between the ISA/IEA, GS/GE and ST/SE header and trailer pairs, declared counts matching actual counts, and - for an 856 - the HL hierarchy. Required: `input`.
- **`edi_build`** — Compiles structured JSON into standards-valid X12. Required: `data`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/edipocket mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "edipocket": {
      "command": "npx",
      "args": ["-y", "@reneturcios/edipocket", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/edipocket
docker run --rm ghcr.io/cloudcorprecords/edipocket time_now '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
edipocket time_now '{}'
edipocket time_convert '{"to":["a","b"]}'
edipocket --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `EDIPOCKET_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://fluentedi.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so edipocket sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `edipocket error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 16 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
