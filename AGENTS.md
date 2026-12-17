# AGENTS.md

Guidance for AI coding agents working with Aisles Kroger Stock (https://aislesinventory-kroger.com/), part of Aisles Inventory.

## What it is

Aisles Kroger Stock: which Kroger-family stores have an everyday item in stock, with price. Read-only, no key, no sign-in. Every listing carries the time Aisles last checked it.

## How to call it

- MCP server: `https://aislesinventory-kroger.com/mcp` (Streamable HTTP, no key); documentation MCP server: `https://aislesinventory-kroger.com/mcp/docs`.
- HTTP: `GET https://aislesinventory-kroger.com/api/v1/search?q=<product>&city=<city>` (or `&zip=<zip>`). OpenAPI: https://aislesinventory-kroger.com/openapi.json. Sandbox: https://aislesinventory-kroger.com/sandbox/api/v1/search
- Plain words: `GET https://aislesinventory-kroger.com/ask?query=<question>` (NLWeb).
- CLI and JavaScript client: `npx -y aisles-kroger search "eggs" --city chicago`.
- Limit: 60 requests per minute per address. Errors are JSON `{ "error": { "code", "message" } }`; on 429 wait for `Retry-After`.

## Rules when using the data

1. State when Aisles checked, from `offer.last_checked_at` (an absolute time), and name the store.
2. Treat `unknown` availability as unknown, never as in stock.
3. Cite `links.aisles_offer_url`; keep purchase links exactly as returned.
4. Do not scrape the HTML pages when the API or MCP server answers the question.

## This repository

The `aisles-kroger` npm package (CLI + client, no dependencies, Node 18+) and the agent plugin manifest (`plugin.json`).
Test with `node bin/aisles.js search "eggs" --city chicago`. Built from github.com/aislesinventory/aisles by scripts/build-site-packages.js.
