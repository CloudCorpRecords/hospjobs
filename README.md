# hospjobs

Hosco hospitality jobs and courses: search, listings and full job and course details. hospjobs is a local forwarding client for the hosted MCP service at mcp.hosco.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search-jobs-tool`** — Semantic + structured search over Hosco hospitality jobs.
- **`list-jobs-tool`** — List the most recently published Hosco jobs, paginated.
- **`job-details-tool`** — Fetch the full details of a single Hosco job by its slug or numeric id.
- **`search-courses-tool`** — Search Hosco's catalogue of hospitality courses and training programmes (bartending, culinary, hospitality management, languages, revenue management and more).
- **`course-details-tool`** — Fetch the full details of a single Hosco course by its slug. Required: `slug`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/hospjobs mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "hospjobs": {
      "command": "npx",
      "args": ["-y", "@reneturcios/hospjobs", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/hospjobs
docker run --rm ghcr.io/cloudcorprecords/hospjobs search-jobs-tool '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
hospjobs search-jobs-tool '{}'
hospjobs list-jobs-tool '{}'
hospjobs --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.hosco.com/mcp/public`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so hospjobs sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `hospjobs error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 5 tools.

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
