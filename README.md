# Clipia MCP

**Create AI images, video, speech, music and presentations inside Claude, ChatGPT, Grok Bot, Cursor and other agents — 60+ image and video models in one MCP endpoint.**

[![npm clipia-ai](https://img.shields.io/npm/v/clipia-ai?label=npm%20clipia-ai&logo=npm)](https://www.npmjs.com/package/clipia-ai)
[![PyPI clipia](https://img.shields.io/pypi/v/clipia?label=PyPI%20clipia&logo=pypi&logoColor=white)](https://pypi.org/project/clipia/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-Streamable%20HTTP-7c5cff)](https://modelcontextprotocol.io)

Clipia is an AI creation platform. This hosted, remote **Model Context Protocol (MCP)** server lets any MCP-capable agent generate images, video, speech and music; chat with text models; plan and compose videos; create and edit presentations; poll results; browse models; search prompt templates; and read your credit balance — no SDK and no code required.

**Endpoint:** `https://mcp.clipia.ai/mcp` — stateless **Streamable HTTP**. Sign in with a Clipia API key or with your Clipia account over OAuth.

The full, current guide is the documentation portal: [clipia.ai/en/docs/mcp](https://clipia.ai/en/docs/mcp). This README follows it.

---

## Quick start

Connect Clipia to Claude Code in one command. Keep the key in an environment variable instead of typing it into the command:

```bash
export CLIPIA_KEY="clipia_live_..."
claude mcp add --transport http clipia https://mcp.clipia.ai/mcp \
  --header "Authorization: Bearer $CLIPIA_KEY"
```

Check it with `claude mcp list`, then ask in the chat: _"Generate an image of a neon city in Clipia"_ — the preview lands right in the terminal.

**Without a key:** run the same command without `--header`, then open `/mcp` in a Claude Code session, choose `clipia` and sign in to your Clipia account in the browser.

**Where to get a key:** create one in the [Clipia Developer Console](https://clipia.ai/en/developer). A live key is shown once — keep it in an environment variable or a secrets manager and never commit it.

**Sandbox without charges:** keys with the `clipia_test_` prefix return instant test results and spend no credits. Use one to validate your integration before going live.

---

## Connect from any client

The endpoint is the same everywhere: `https://mcp.clipia.ai/mcp`. There are two ways to sign in:

- **OAuth — your Clipia account, no key.** claude.ai, ChatGPT and Grok Bot connect this way. Claude Code, Grok Build (Cursor) and other clients that support OAuth sign-in for MCP can too: add the server URL without an `Authorization` header and sign in to Clipia when the client asks.
- **API key** from the [Developer Console](https://clipia.ai/en/developer) in the `Authorization: Bearer clipia_...` header (`Authorization: Key <key>` and `X-Api-Key: <key>` work too). Use it for headless runs, CI and clients without OAuth.

Ready-to-paste configs live in [`examples/`](./examples).

| Client                             | How to connect                                                          | Sign-in                |
| ---------------------------------- | ----------------------------------------------------------------------- | ---------------------- |
| **Claude Code**                    | `claude mcp add --transport http clipia …` (see Quick start)            | API key or OAuth       |
| **claude.ai** (web/desktop/mobile) | Settings → Connectors → Add custom connector                            | OAuth                  |
| **ChatGPT**                        | Plugins page `chatgpt.com/plugins` → "+" → Add custom MCP server        | OAuth                  |
| **Grok Bot**                       | Connect apps → Clipia, or Add a custom connector → Remote HTTPS         | OAuth                  |
| **Grok Build** (Cursor)            | Clipia plugin, or `~/.cursor/mcp.json` (project `.cursor/mcp.json`)     | OAuth or API key       |
| **VS Code**                        | `.vscode/mcp.json` (`servers` + `inputs`)                               | API key                |
| **Windsurf**                       | `~/.codeium/windsurf/mcp_config.json` (`serverUrl`)                     | API key                |
| **Codex CLI**                      | `~/.codex/config.toml` (`bearer_token_env_var`)                         | API key (env)          |
| **Gemini CLI**                     | `gemini mcp add --transport http clipia …`                              | API key                |
| **Cline**                          | `cline_mcp_settings.json` (`mcpServers`), or let Cline install it       | API key                |

### Claude Code

```bash
claude mcp add --transport http clipia https://mcp.clipia.ai/mcp \
  --header "Authorization: Bearer $CLIPIA_KEY"
```

- The server is added for the current project by default; `--scope user` adds it to all your projects, `--scope project` writes `.mcp.json` for everyone who opens the project. Don't put a key into `.mcp.json` — reference `${CLIPIA_KEY}` instead.
- Without a key: `claude mcp add --transport http clipia https://mcp.clipia.ai/mcp`, then `/mcp` → `clipia` → sign in to Clipia. The tools are the same as with a key; the limit is 60 requests per minute, and this sign-in has no sandbox mode.
- Remove or replace the key: `claude mcp remove clipia`, then add the server again.

The four [ready-made prompts](https://clipia.ai/en/docs/mcp#prompts) appear as slash commands such as `/mcp__clipia__product_shot`. Scopes and troubleshooting: [claude mcp add](https://clipia.ai/en/docs/mcp/claude-code).

### claude.ai (web / desktop / mobile)

1. Open **Settings → Connectors** (in the new interface: **Customize → Connectors**).
2. Click **Add custom connector** and paste the URL: `https://mcp.clipia.ai/mcp`
3. Click **Connect** and sign in to your Clipia account — no key needed (OAuth).
4. In a new chat, ask for an image or a video: a live Clipia card with progress and an "Original" button appears inside the message.

Credits are charged to the connected Clipia account. The Claude Free plan allows one custom connector; on Team and Enterprise plans the organization owner adds it.

An older Claude Desktop without connectors can still reach the server through the [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge with a key — see [`examples/claude-desktop-config.json`](./examples/claude-desktop-config.json).

### ChatGPT

ChatGPT adds third-party MCP servers as plugins and signs in to your Clipia account over OAuth — no key needed:

1. Open the plugins page at `chatgpt.com/plugins`, click **"+"** → **Add custom MCP server**.
2. Enter a name and a description; under Connection, enter the server URL `https://mcp.clipia.ai/mcp`.
3. Choose **OAuth** authentication, read the warning and confirm "I understand and want to continue", then click **Create as a plugin**.
4. Review the discovered tools, install the plugin and sign in to your Clipia account. In a new chat, type `@`, pick Clipia and ask for generations in plain text.

In ChatGPT the plugin creates images and video. Before a video or several image variants, Clipia first names the model and an estimate in credits: ChatGPT asks you and starts the generation only after you agree. You can attach a photo to edit, or to use as the first frame, right in the chat.

Whether you can add custom MCP servers depends on your ChatGPT account and workspace policies. Without the plugins page, the earlier path applies: **Settings → Apps & Connectors → Advanced settings → Developer mode**, then **Apps & Connectors → Create**. Menu names vary between ChatGPT versions.

### Grok Bot

Grok Bot connects with your Clipia account over OAuth; no key is needed, and results appear in the chat as interactive Clipia cards with live progress.

1. Open **Connect apps** in the sidebar and add **Clipia**. If Clipia is not in the catalog yet, choose **Add a custom connector**, type **Remote HTTPS**, and enter the server URL `https://mcp.clipia.ai/mcp`. Leave the headers and OAuth Client ID empty.
2. Click **Authorize** and sign in to your Clipia account. Finish the sign-in within about 10 minutes, or start again from the card.
3. Ask the Bot for an image or a video. You can also just write "Add the Clipia app" in a chat.

Credits are charged to the connected Clipia account. Revoke access in the [Developer Console](https://clipia.ai/en/developer) under "Connected apps".

### Grok Build (Cursor)

Install the **Clipia** plugin from the marketplace, or add the server to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project) with only the URL, then sign in to your Clipia account when Grok Build asks:

```json
{
  "mcpServers": {
    "clipia": { "url": "https://mcp.clipia.ai/mcp" }
  }
}
```

For headless runs and CI use an API key instead. Grok Build substitutes it from an environment variable through `${env:…}`, and the Clipia tools show up in Agent mode:

```json
{
  "mcpServers": {
    "clipia": {
      "url": "https://mcp.clipia.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:CLIPIA_KEY}" }
    }
  }
}
```

The **Add to Cursor** button on [clipia.ai/mcp](https://clipia.ai/mcp) installs the URL-only config.

### VS Code

Create `.vscode/mcp.json` in your workspace (or use the **MCP: Add Server** command). VS Code prompts for the key on first run and stores it securely; open Copilot Chat in Agent mode and the Clipia tools appear in the list:

```json
{
  "servers": {
    "clipia": {
      "type": "http",
      "url": "https://mcp.clipia.ai/mcp",
      "headers": { "Authorization": "Bearer ${input:clipia_api_key}" }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "clipia_api_key",
      "description": "Clipia API Key",
      "password": true
    }
  ]
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json` (note the Windsurf-specific `serverUrl` field), then refresh **Cascade → MCPs**:

```json
{
  "mcpServers": {
    "clipia": {
      "serverUrl": "https://mcp.clipia.ai/mcp",
      "headers": { "Authorization": "Bearer <CLIPIA_API_KEY>" }
    }
  }
}
```

The Windsurf documentation now points to the Devin site: on a newer build the config lives in `~/.config/devin/mcp_config.json` (per project: `.devin/mcp_config.json`), and the server address goes in a `url` field.

### Codex CLI

Add a block to `~/.codex/config.toml` and export the key into your environment — Codex injects `Authorization: Bearer` from the variable automatically:

```toml
# ~/.codex/config.toml
[mcp_servers.clipia]
url = "https://mcp.clipia.ai/mcp"
bearer_token_env_var = "CLIPIA_API_KEY"

# in your environment:
# export CLIPIA_API_KEY=<CLIPIA_API_KEY>
```

### Gemini CLI

```bash
gemini mcp add --transport http clipia https://mcp.clipia.ai/mcp \
  --header "Authorization: Bearer $CLIPIA_KEY"
```

Verify the connection with `gemini mcp list`.

### Cline

Cline reads `mcpServers` from its `cline_mcp_settings.json` (MCP Servers → Configure MCP Servers in the Cline panel):

```json
{
  "mcpServers": {
    "clipia": {
      "type": "streamableHttp",
      "url": "https://mcp.clipia.ai/mcp",
      "headers": { "Authorization": "Bearer <CLIPIA_API_KEY>" }
    }
  }
}
```

Keep `"type": "streamableHttp"`: without it Cline connects with the legacy SSE transport.

Cline can also install this server itself — see [`llms-install.md`](./llms-install.md).

### OAuth sign-in: validity and revocation

An OAuth sign-in (claude.ai, ChatGPT, Grok Bot and other clients with a consent screen) stays valid for 180 days from the moment you click "Allow"; after that the client asks you to sign in to Clipia and confirm access again. Revoke access earlier in the [Developer Console](https://clipia.ai/en/developer), "Connected apps" tab — the app loses access at once. Changing your password in the settings pauses these connections until your next sign-in to Clipia; resetting it through the email link revokes them.

---

## Tools

With an API key the server gives the agent 16 core tools plus `chat`, `generate_scenario`, `compose_video`, `generate_presentation` and `edit_presentation`, which appear when the matching product capabilities are enabled. As of 2026-12-21, production exposes **21 agent tools**. claude.ai and Grok Bot get the same set as an API key. The ChatGPT plugin covers images and video with six tools: `generate_image`, `generate_video`, `wait_generation`, `get_generation`, `list_models` and `get_model`; where enabled, it also gets `get_balance` and the avatar tools. Seven app-only helpers drive the result, rerun and composition cards and never enter the agent's context. The `tools/list` response is authoritative for your connection.

| Tool                    | What it does                                                                                                                                                                                                                     |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `generate_image`        | Generate image(s) from a text prompt, optionally with reference images (editing / image-to-image). Waits briefly and usually returns the finished image inline (URL + small preview). Cost in credits is returned.               |
| `generate_video`        | Start a video generation from a text prompt (text-to-video) or from a start image (image-to-video, pass `image_url`). Returns `request_id` and cost in credits immediately — renders take 1–10 min, poll with `wait_generation`. |
| `create_avatar`         | Create an avatar, a recurring character of the Avatars section, from 1–4 photos of one person (after consent and age 18+ are confirmed) or a description of a fictional adult. Paid in credits at the section price.             |
| `list_avatars`          | List your avatars with their status. Pass a ready one in `avatar_ids` of `generate_image` / `generate_video` to keep the face without uploading photos again.                                                                    |
| `get_avatar`            | Get one avatar: status, voice, portrait and character sheet, its images and videos (paged), running operations. `include_options` adds the Avatars section catalog with credit prices.                                           |
| `manage_avatar`         | Rename an avatar, set its voice, select its portrait, delete it (only after the user confirms, with `confirm_name`), or add and remove items in My items. Spends no credits.                                                     |
| `avatar_generate`       | Make new works with a ready avatar, as in the Avatars section: a photoshoot, photo, look, video, talking avatar, motion repeat, portrait or character sheet. Paid in credits at the section price.                               |
| `generate_audio`        | Generate speech from text with a selected voice and language. Returns an audio file when complete (mp3 or wav, depending on the model).                                                                                          |
| `generate_music`        | Generate background music or a soundtrack from a description of mood, genre and tempo, or a song with your own lyrics.                                                                                                           |
| `wait_generation`       | Wait for a generation to finish (long-poll up to `wait_seconds`, then returns current status). Call repeatedly until `COMPLETED`, `FAILED` or `CANCELED`. Returns output URLs (and an inline preview) when done.                 |
| `get_generation`        | Get the current status/result of a generation without waiting. When `COMPLETED`, `output.images[].url` is the inline webp preview and `output.images[].original_url` is the full-quality PNG/JPG.                                |
| `list_generations`      | List the account's generations, newest first, with status, model, the start of the prompt and result links. Filter by `type` and `status`; page with `cursor`.                                                                   |
| `list_models`           | List AI models with type (text/image/video/audio), capabilities and pricing in credits (per-1K rates for text models, base price for others). Filter by `type` / `search`; page with `offset` while `truncated` is true.         |
| `get_model`             | Get model details and pricing: `input_schema` for generation models; context limits and per-1K input/output rates for text models.                                                                                               |
| `get_balance`           | Get the credit balance of the connected Clipia account and 30-day usage.                                                                                                                                                         |
| `search_templates`      | Search 3500+ curated prompt templates (hybrid text+semantic search, Russian or English query). Each result has a ready-to-use prompt and a recommended model.                                                                    |
| `chat`                  | _Capability-dependent:_ chat with a text model using a prompt or messages array; returns reply text, token usage and credit cost.                                                                                                |
| `generate_scenario`     | _Capability-dependent:_ turn a brief into per-scene video prompts and a soundtrack prompt.                                                                                                                                       |
| `compose_video`         | _Capability-dependent:_ stitch 2–20 completed scenes into a final MP4 with optional voiceover, soundtrack and subtitles.                                                                                                         |
| `generate_presentation` | _Capability-dependent:_ render an editable PPTX, PDF and previews from a structured deck specification.                                                                                                                          |
| `edit_presentation`     | _Capability-dependent:_ edit an existing deck, reorder or replace slides, change text and theme, and reuse unchanged illustrations.                                                                                              |

Parameters and limits of every tool: [MCP tools](https://clipia.ai/en/docs/mcp/tools).

**Default models** (used when no slug is passed; server configuration that can change — pass `model` explicitly when the result matters):

| Tool                        | Default model                                                       |
| --------------------------- | ------------------------------------------------------------------- |
| `generate_image`            | `nano-banana-3`                                                     |
| `generate_video`            | `seedance-2-fast-t2v`, or `seedance-2-fast-i2v` when `image_url` is set |
| `generate_audio`            | `eleven-v4-turbo`                                                   |
| `generate_music`            | `suno-v6`                                                           |
| `chat`, `generate_scenario` | `gemini-3.5-flash-lite`                                             |

**Slugs with a slash.** `generate_image` and `generate_video` accept slugs such as `midjourney/v7`, `midjourney/v8.1`, `grok-imagine/text-to-image` and `grok-imagine/image-to-video`. Pass them verbatim, without encoding the slash; `list_models` gives the current list.

**Parameters the model does not know.** `generate_image`, `generate_video`, `generate_audio` and `generate_music` reject a call before the generation starts when `input` or a top-level argument carries a misspelled name, or a parameter the chosen model is known not to apply (for example `seed` on a model that does not declare it). The `invalid_request` error names the rejected parameters and lists the ones the model declares — check them with `get_model` and retry. Nothing is generated or reserved for a rejected call.

**Spending limit and price first.** With an API key and in the approved claude.ai app, the tools `generate_image`, `generate_video`, `generate_audio`, `generate_music`, `compose_video`, `create_avatar` and `avatar_generate` accept `max_credits` — the call is refused with `cost_exceeds_limit` when the price is higher — and `dry_run: true`, which returns the estimated cost in credits and starts nothing. Details: [MCP tools](https://clipia.ai/en/docs/mcp/tools#max-credits).

**Limits.** 120 requests per minute per API key and 600 across all of the account's keys; an OAuth connection gets 60 requests per minute. Above that the server returns `429` with a `Retry-After` header.

---

## Why Clipia

- **Pay from Russia & CIS** — Russian bank cards, SBP, MIR, no VPN required. Western processors reject these; Clipia is built for this market (and works internationally too).
- **60+ image and video models, one endpoint** — Western and Chinese models side by side: Veo 3.1, Kling, Seedance, Hailuo, Wan, Nano Banana, GPT Image, FLUX, Midjourney and more. No juggling multiple foreign subscriptions.
- **Sandbox without charges** — `clipia_test_*` keys return instant test results with no credit spend, perfect for wiring up an integration or CI.
- **Live preview in the chat (MCP Apps)** — in claude.ai and ChatGPT every generation renders an interactive card with live progress, the finished media and an "Original" button. In Claude Code the preview lands inline in the terminal for vision-based iteration.
- **3500+ prompt templates** — `search_templates` gives the agent curated, ready-to-use prompts (hybrid search, RU/EN), each with a recommended model.
- **Cost in every response** — every generation returns its exact cost in credits, and `get_balance` shows the remaining balance. No separate MCP markup.
- **Compact tool surface** — 16 core tools with tight schemas keep the agent's context window light; enabled capabilities add only the tools they need.

---

## Sandbox

Keys prefixed `clipia_test_` run every tool in test mode: generation tools return a fixed sample instantly, `chat` and `generate_scenario` return a test answer, and no credits are charged. That's handy for debugging polling and response parsing in CI. The samples are one image, one video and one audio file on `media.clipia.ai`; a sandbox presentation returns slide previews with the sample image and no PPTX or PDF file. OAuth sign-in has no sandbox mode — use a `clipia_test_` key for that. Use a `clipia_live_` key for real generations. Details: [Sandbox](https://clipia.ai/en/docs/getting-started/sandbox).

---

## SDK

Prefer calling Clipia from your own code instead of an agent? Use the official SDKs against the same public API (async `submit → status → result` queue, credits-based billing):

- **TypeScript / Node:** [`clipia-ai`](https://www.npmjs.com/package/clipia-ai) — `npm install clipia-ai` (also ships a `clipia` CLI).
- **Python:** [`clipia`](https://pypi.org/project/clipia/) — `pip install clipia` (sync + async clients).

Both support webhooks with HMAC-SHA256 signature verification and the same `clipia_test_*` sandbox keys.

---

## Glama server runtime

The repository includes a minimal Docker runtime so Glama can start the public
server entry and inspect its MCP tool definitions. The container is a stdio
bridge to the hosted endpoint; it does not contain the Clipia application or
any credentials.

Configure `CLIPIA_API_KEY` as a secret in Glama. Use a sandbox key with the
`clipia_test_` prefix so validation never spends credits. The optional
`CLIPIA_MCP_URL` setting defaults to `https://mcp.clipia.ai/mcp` and only accepts
HTTPS URLs.

```bash
docker build -t clipia-mcp-glama .
docker run --rm -i \
  -e CLIPIA_API_KEY='<CLIPIA_TEST_API_KEY>' \
  clipia-mcp-glama
```

---

## Pricing

Billing is in **credits** from your connected Clipia account — the same balance as the website, with no separate MCP markup. `list_models` and `get_model` show a model's reference price, every generation returns the credits it actually cost, and `get_balance` shows what's left. Credits are reserved when a job starts and charged once the result is ready; a failed generation returns the reservation. Different models cost different credits depending on resolution, duration and quality.

Generation over OAuth works while the account has an active subscription on clipia.ai: without one the tool returns a refusal, even if the balance has credits. Plans: [clipia.ai/tariffs](https://clipia.ai/tariffs).

A `clipia_live_*` key works without a subscription too. With an active subscription it spends the account credits, then the **API balance**; without one, only the API balance. The API balance never expires, is spent only by calls with a live key, and is topped up in the developer console: [clipia.ai/en/developer/billing](https://clipia.ai/en/developer/billing).

`clipia_test_*` sandbox keys return test results with **no credit charge** and work without payment — use them to develop and test without spending.

---

## 🇷🇺 Для России и СНГ

Clipia — AI-платформа для генерации изображений, видео, речи, музыки и презентаций, а также текстовых AI-чатов и сборки готовых роликов. Для пользователей из России и СНГ доступны **оплата картой РФ, СБП и МИР, без VPN**. Больше 60 западных и китайских моделей фото и видео (Veo 3.1, Kling, Seedance, Nano Banana, FLUX, Midjourney) работают через один MCP-эндпоинт прямо из Claude, ChatGPT, Grok Bot и Cursor.

Подключение в одну команду (ключ — в [консоли разработчика](https://clipia.ai/ru/developer)):

```bash
claude mcp add --transport http clipia https://mcp.clipia.ai/mcp \
  --header "Authorization: Bearer $CLIPIA_KEY"
```

Без ключа: claude.ai, ChatGPT и Grok Bot подключаются входом в аккаунт Clipia (OAuth), а в Claude Code, Grok Build (Cursor) и других клиентах с входом по OAuth можно добавить сервер без заголовка `Authorization` и войти в Clipia, когда клиент попросит. Ключи `clipia_test_*` — песочница без списания кредитов для отладки. Биллинг в кредитах, стоимость каждой генерации возвращается в ответе. Подробная инструкция: [clipia.ai/ru/docs/mcp](https://clipia.ai/ru/docs/mcp), тарифы: [clipia.ai/tariffs](https://clipia.ai/tariffs).

---

## Links

- **MCP documentation:** [clipia.ai/en/docs/mcp](https://clipia.ai/en/docs/mcp) · [MCP tools](https://clipia.ai/en/docs/mcp/tools) · [claude mcp add](https://clipia.ai/en/docs/mcp/claude-code)
- **Developers / REST API & SDK:** [clipia.ai/developers](https://clipia.ai/developers)
- **MCP landing:** [clipia.ai/mcp](https://clipia.ai/mcp)
- **Model catalog:** [clipia.ai/models](https://clipia.ai/models)
- **Pricing:** [clipia.ai/tariffs](https://clipia.ai/tariffs)
- **Get an API key:** [clipia.ai/en/developer](https://clipia.ai/en/developer)

---

## Support & legal

- **Website:** [clipia.ai](https://clipia.ai)
- **Documentation:** [clipia.ai/en/docs/mcp](https://clipia.ai/en/docs/mcp)
- **Privacy Policy:** [clipia.ai/privacy](https://clipia.ai/privacy)
- **Terms:** [clipia.ai/terms](https://clipia.ai/terms)
- **Support:** support@clipia.ai

---

## License

MIT — see [LICENSE](./LICENSE). © 2026 Clipia (IP Zakharov Maksim Sergeevich).
