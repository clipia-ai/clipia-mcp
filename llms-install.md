# Installing Clipia MCP (instructions for an AI agent)

You are an AI agent (Cline or similar) installing the **Clipia MCP server** for the user. Clipia generates AI images, video, speech, music and presentations; it also supports text chat and server-side video composition. Follow these steps exactly.

The full, current guide is the documentation portal: **https://clipia.ai/en/docs/mcp**. When this file and the portal disagree, follow the portal.

## 1. What you are connecting

- **Server name:** `clipia`
- **Transport:** Streamable HTTP (remote, hosted — there is nothing to clone, build or run locally)
- **Endpoint URL:** `https://mcp.clipia.ai/mcp`
- **Sign-in:** the user's Clipia account over OAuth (recommended, no key), or a Clipia API key sent as `Authorization: Bearer <key>`

## 2. Choose how to sign in

- **OAuth — the user's Clipia account, no key (recommended).** Use it when the host supports OAuth sign-in for remote MCP servers. The server publishes standard OAuth metadata (`/.well-known/oauth-protected-resource`) with client registration, so the host only needs the URL: it opens a browser window where the user signs in to Clipia and clicks "Allow".
- **API key (alternative).** Use it when the host cannot sign in over OAuth, for headless runs and CI, or for the sandbox — OAuth sign-in has no sandbox mode.

Do **not** ask for a key if OAuth works. Do **not** invent or hard-code a key.

## 3. Add the server to the MCP settings

Add the entry to the user's MCP settings file (for Cline: `cline_mcp_settings.json`). Merge it into the existing `mcpServers` object — do not overwrite other servers.

**OAuth (recommended)** — the URL only, no `headers`:

```json
{
  "mcpServers": {
    "clipia": {
      "type": "streamableHttp",
      "url": "https://mcp.clipia.ai/mcp"
    }
  }
}
```

Then start the authorization: in the Cline CLI wizard (`cline mcp`) choose **Authorize OAuth**; other hosts open the sign-in page on the first connection. Ask the user to sign in to their Clipia account and confirm access. If the host never offers a sign-in and the server answers `401`, the host has no OAuth for remote servers — use the API key below.

**API key (alternative).** Ask the user for their Clipia API key. If they don't have one, tell them to create it in the Developer Console at **https://clipia.ai/en/developer** (a live key is shown only once).

- Live keys start with `clipia_live_` (charges credits).
- Sandbox keys start with `clipia_test_` (instant test results, **no credit charge**) — recommended for first-time testing.

Replace `<CLIPIA_API_KEY>` with the exact key the user provides. Never write the key into a file that is committed to a repository.

```json
{
  "mcpServers": {
    "clipia": {
      "type": "streamableHttp",
      "url": "https://mcp.clipia.ai/mcp",
      "headers": {
        "Authorization": "Bearer <CLIPIA_API_KEY>"
      }
    }
  }
}
```

The `"type": "streamableHttp"` field is for Cline: without it Cline connects with the legacy SSE transport. Other hosts name this transport `"type": "http"` — set it if the host requires an explicit type. The host expects a remote HTTP server — no `command`/`args`, no local process.

## 4. Verify the connection

After saving the settings, confirm the server is reachable:

1. Reload / refresh the MCP server list so the host re-reads the config.
2. Call the `list_models` tool (no arguments needed). A successful response returns the first page of the catalog (text, image, video and audio models with their credit prices) plus `total` and `truncated` — this proves sign-in works. When `truncated` is `true`, pass `offset: next_offset` or filter by `type` to see the rest. Use `type: "text"` to discover slugs accepted by `chat`.
3. Optionally call `get_balance` to confirm the connected account and remaining credits.

## 5. Smoke-test a generation

With a `clipia_test_*` key, run a no-cost test:

- Call `generate_image` with `{ "prompt": "a red panda coding at night" }`.
- The sandbox returns an instant test `COMPLETED` result with no credit charge.

Over OAuth or with a live key the same call performs a real generation, and the response includes the exact cost in credits. Over OAuth it spends the account's credits and works only while the account has an active subscription on clipia.ai. A live key works without a subscription too: it then spends the API balance, topped up at https://clipia.ai/en/developer/billing. Ask the user before running one; `list_models` above is enough to prove the connection.

## 6. Available tools (for reference)

The 10 core tools are `generate_image`, `generate_video`, `generate_audio`, `generate_music`, `wait_generation`, `get_generation`, `list_models`, `get_model`, `get_balance` and `search_templates`. Production currently also exposes `chat`, `generate_scenario`, `compose_video`, `generate_presentation` and `edit_presentation`; clients should use `tools/list` because these additional capabilities are feature-gated. The same tools are available over OAuth and with a key. Parameters and limits: https://clipia.ai/en/docs/mcp/tools.

Typical flow: `generate_image` / `generate_video` → if the result is non-terminal (`IN_QUEUE` / `IN_PROGRESS`), poll with `wait_generation` using the returned `request_id` until `COMPLETED`. Video takes 1–10 minutes. Never tell the user the result is ready before a tool returns `COMPLETED` with an output URL.

Limits: 120 requests per minute per API key and 600 across all of the account's keys; an OAuth connection gets 60 requests per minute.

## 7. Done

Report success to the user and tell them:

- An OAuth sign-in stays valid for 180 days; they can revoke it earlier in the Developer Console at https://clipia.ai/en/developer, "Connected apps" tab. A key is managed or revoked on the same page.
- Billing is in credits from the connected Clipia account (see https://clipia.ai/en/tariffs).
