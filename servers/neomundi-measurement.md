# NeoMundi Measurement

> Last updated: 2026 | Status: Local pilot | Maintained by: NeoMundi Research

## What it does

The local MCP server exposes `measure_execution`. An assistant can submit an existing model answer to the hosted measurement API and inspect the resulting observations, including unavailable signals and their provenance.

## Quick setup

Install Node.js 24 or later. In clients supporting MCPB, open the [official release bundle](https://github.com/neomundi-io/neomundi-measurement-mcp/releases/latest) and configure the measurement credentials in the client. For a stdio client, use the [maintainer's setup guide](https://github.com/neomundi-io/neomundi-measurement-mcp/blob/HEAD/docs/PLUGIN.md). The launch command is `node` with the absolute path to `runtime/stdio.mjs` as its argument.

## What you can do

- Measure a question and its existing answer in execution mode.
- Inspect the reported signals and reasons for missing values.
- Try the local simulation using `npm run demo` from the repository root, without a key or network request.

## Requirements

Live measurements require a NeoMundi account and API key. Configure the API base URL and key through the client environment. Generation additionally requires the corresponding provider credential.

## Links

- [Official repository and trial details](https://github.com/neomundi-io/neomundi-measurement-mcp)
- [Local plugin documentation](https://github.com/neomundi-io/neomundi-measurement-mcp/blob/HEAD/docs/PLUGIN.md)
