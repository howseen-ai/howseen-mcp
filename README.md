# Howseen MCP server

Ask Claude, ChatGPT, Cursor or Codex how your brand shows up in AI answers, and act on it, without leaving your AI assistant.

[Howseen](https://howseen.ai) tracks which brands ChatGPT, Gemini, Perplexity, Google AI Overviews and Google AI Mode recommend on the questions your buyers ask, which sources those engines cite, and writes the content to win the spots you are missing. This repository documents its remote MCP server.

- **Server URL for Claude.ai and ChatGPT:** `https://app.howseen.ai/mcp` (Streamable HTTP, sign in with Howseen through OAuth)
- **Server URL with an API key:** `https://app.howseen.ai/api/mcp` with `Authorization: Bearer <your Howseen API key>` (Claude Code, Cursor, Codex)
- **Docs:** https://howseen.ai/mcp
- **Get a key:** Howseen dashboard > Settings > API & AI assistants ([3-day free trial](https://app.howseen.ai/signup))

## Connect your AI assistant

Replace `hs_live_YOUR_KEY` with your key.

**Claude Code**

```bash
claude mcp add --scope user --transport http howseen https://app.howseen.ai/api/mcp --header "Authorization: Bearer hs_live_YOUR_KEY"
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "howseen": {
      "url": "https://app.howseen.ai/api/mcp",
      "headers": { "Authorization": "Bearer hs_live_YOUR_KEY" }
    }
  }
}
```

**Codex**

```bash
export HOWSEEN_API_KEY=hs_live_YOUR_KEY
codex mcp add howseen --url https://app.howseen.ai/api/mcp --bearer-token-env-var HOWSEEN_API_KEY
```

**Claude.ai and ChatGPT** (custom connector): add `https://app.howseen.ai/mcp` and sign in with your Howseen account. No key to paste.

**Claude plugin**: the [Howseen plugin](https://github.com/howseen-ai/howseen-plugin) bundles this server with ten GEO skills.

## What you can ask

- "What is my AI visibility this month, per engine?"
- "On which buyer questions does ChatGPT name a competitor and not us?"
- "Which sites does AI cite when we lose? Where should we get listed first?"
- "What changed since the last scan?"
- "Draft an article for the question we lose the most, then publish it to our site."

## Tools

12 tools: six read tools and six write tools. Each read tool takes a `view`, each write tool an `operation`.

| Tool | What it does |
|---|---|
| `get_account` | Brands, plan usage, settings, connections, billing |
| `get_visibility` | Visibility per engine, competitors, changes, sentiment, cited sources, easiest wins, alerts |
| `get_prompts` | Tracked buyer questions, gaps where a competitor is named instead, real AI answer excerpts |
| `get_actions` | Next step, action plan, site audit |
| `get_content` | Article plan, articles, article performance |
| `get_traffic` | Visits from AI assistants, Search Console, analytics |
| `manage_tracking` | Add, archive or remove questions and competitors |
| `manage_actions` | Mark done, dismiss or create actions |
| `manage_articles` | Draft, refresh, delete or restore articles |
| `publish_article` | Publish to the connected site (WordPress, Shopify, Ghost, BigCommerce, webhook) or the hosted blog |
| `update_settings` | Brand profile, writing instructions, Autopilot |
| `create_share_report` | A public report link with your branding |

Write tools need a key with actions enabled (or a signed-in OAuth session). Without `confirm: true` they change nothing and return a preview. The former tool names (for example `get_prompt_gaps`) still work.

## REST API

The same data is available as a JSON API, and every tool is also a REST call (`/api/v1/tools/{name}`). OpenAPI 3.1 spec: https://app.howseen.ai/openapi.json

```bash
curl -H "Authorization: Bearer hs_live_YOUR_KEY" https://app.howseen.ai/api/v1/brands
curl -H "Authorization: Bearer hs_live_YOUR_KEY" "https://app.howseen.ai/api/v1/brands/BRAND_ID/visibility?from=2026-09-01&engine=chatgpt"
```

## Glama

Howseen is listed on [Glama](https://glama.ai/mcp/connectors/ai.howseen/howseen-mcp), where you can browse its tools, check their quality score and test the server with the MCP Inspector.

## Pricing

The MCP server and the API are included in the Pro and Business plans, and in the 3-day free trial. See https://howseen.ai/pricing.

## Support

Questions or issues: open an issue here or write to raphael@howseen.ai.
