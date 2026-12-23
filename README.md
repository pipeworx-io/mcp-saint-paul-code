# @pipeworx/saint-paul-code

Saint Paul, Minnesota Legislative Code Chapter 193A (Residential Rent Stabilization), section by section, and a passage search over the city's Rent Stabilization Rules that implement it.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 6326+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `stpaul_code_section(section?)` — the text and amendment history of one section of Chapter 193A (e.g. `193A.04`, the 3% annual limit), with the ordinance version date; omit `section` to list all sections with titles.
- `stpaul_rent_rules(query, limit?)` — passages of the Department of Safety and Inspections Rent Stabilization Rules that match the query words, with page numbers: just-cause vacancy proof, the new construction exception, reasonable-return (MNOI) applications.

## Auth

Keyless.

## Data sources

- City of Saint Paul, Legislative Code Chapter 193A, Residential Rent Stabilization (the ordinance as published by the city).
- City of Saint Paul Department of Safety and Inspections, Rent Stabilization Rules.

Both documents are located from the city's rent stabilization rules page on each call, so a new version is used as soon as the city links it; if the page cannot be read the last known versions are used, and every answer names the version date it read. Only Chapter 193A is covered; the rest of the Legislative Code is published through a code host that refuses automated requests. The June 2025 rules describe no self-certification process; the ordinance's exceptions are in 193A.08.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "saint-paul-code": {
      "url": "https://gateway.pipeworx.io/saint-paul-code/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/saint-paul-code/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/saint-paul-code/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/saint-paul-code/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 6326+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/stpaul_code_section \
  -H 'Content-Type: application/json' \
  -d '{"section":"193A.04"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/stpaul_code_section`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-saint-paul-code` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/saint-paul-code/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "saint-paul-code": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-saint-paul-code"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Saint Paul Code data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
