# Upstash

A collection of [Agent Skills](https://developers.openai.com/codex/skills/) for
building with the [Upstash](https://upstash.com) serverless data SDKs — Redis,
Vector, QStash, Workflow, Search, Ratelimit, and Box.

Skills are contextual and auto-loaded based on your conversation. When a request
matches a skill's triggers, Codex loads and applies the relevant skill to give
accurate, up-to-date guidance for the Upstash TypeScript/JavaScript SDKs.

## Skills

| Skill | Useful for |
|-------|------------|
| `upstash-redis-js` | Serverless Redis — caching, sessions, rate limiting, leaderboards, full-text search, and all Redis data structures. |
| `upstash-vector-js` | Vector database features, SDK usage, and framework integrations. |
| `upstash-qstash-js` | Serverless messaging and scheduling via HTTP endpoints — publish, schedule, queue, and verify messages. |
| `upstash-workflow-js` | Durable workflows — define, trigger, run steps, and manage multi-step processes. |
| `upstash-search-js` | Full-text search quick starts, core concepts, and TypeScript SDK usage. |
| `upstash-ratelimit-js` | Rate limiting with the Upstash Redis Ratelimit SDK — setup, algorithms, and traffic protection. |
| `upstash-box-js` | Sandboxed cloud containers with AI agents, shell, filesystem, and git. |
| `upstash-redis-start` | Provision a zero-config, no-signup Upstash Redis database for scratch agent memory in a single request. |
| `upstash-cli` | Drive the Upstash CLI against the Developer API — manage databases, indexes, QStash, backups, and teams with JSON output. |

## Example asks

```text
Add Redis caching to my Next.js route with Upstash.
Schedule an Upstash QStash job to hit my webhook every hour.
Build a semantic search feature with Upstash Vector.
Add a sliding-window rate limit to my API with Upstash Ratelimit.
Define a durable multi-step workflow with Upstash Workflow.
```

## MCP server (optional)

For full access to the Upstash control plane (create databases, publish
messages, query vectors, etc.) you can additionally install the
[`@upstash/mcp-server`](https://www.npmjs.com/package/@upstash/mcp-server). It is
not bundled with this plugin because it requires your own account credentials —
add it manually and supply your own values for the placeholders:

```bash
codex mcp add upstash -- npx -y @upstash/mcp-server@latest \
  --email YOUR_UPSTASH_EMAIL --api-key YOUR_UPSTASH_API_KEY
```

Get your API key from the [Upstash console](https://console.upstash.com). Never
commit your email or API key.

## Plugin contents

- `.codex-plugin/plugin.json` — Codex plugin metadata and interface
- `skills/` — the bundled Upstash agent skills (self-contained, no external references)
- `assets/` — Upstash brand assets (icon and logo)

## About Upstash

[Upstash](https://upstash.com) provides serverless data platforms with
per-request pricing: Redis, Vector, QStash, Workflow, Search, and Box. The
canonical, always-current source for these skills is
[`upstash/skills`](https://github.com/upstash/skills).
