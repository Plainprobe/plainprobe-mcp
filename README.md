# Plainprobe MCP tools: YouTube transcripts and URL to Markdown

Two tools for AI agents that need to read the web, served through the official [Apify MCP server](https://mcp.apify.com):

| Tool | What it does | Price on Apify |
|---|---|---|
| [`plainprobe/youtube-transcript-ai`](https://apify.com/plainprobe/youtube-transcript-ai) | Transcripts of videos, playlists, channels or searches: text, timestamped segments and chunks with links to the exact second. | First 100 transcripts free (until 31 January 2027), then $2 per 1,000. Videos without a transcript are free. |
| [`plainprobe/url-to-markdown`](https://apify.com/plainprobe/url-to-markdown) | Clean Markdown from web pages, PDF, DOCX and PPTX: main content, tables, title, author, date, token count. | First 100 pages free (until 31 January 2027), then $1 per 1,000. Failed pages are free. |

- **Transport:** streamable HTTP. Nothing to install.
- **Auth:** sign in with Apify (OAuth) in clients that support it, or send an Apify API token from [Apify Console > Settings > Integrations](https://console.apify.com/settings/integrations). Usage is billed to your Apify account.
- **No Apify account:** an agent can buy a prepaid token, from $1, through [Apify agentic payments](https://docs.apify.com/agents/payments). It works like an API token and expires after 14 days.
- **Registry name:** `io.github.Plainprobe/plainprobe-actors`

This is not a separate server: the endpoint is Apify's, limited to these two tools with the `tools=` parameter.

## Setup

### Claude Code

```bash
claude mcp add --transport http plainprobe "https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai,plainprobe/url-to-markdown" --header "Authorization: Bearer <YOUR_APIFY_TOKEN>"
```

To sign in instead, leave out `--header` and its value, then run `/mcp` in Claude Code.

Only need YouTube? This plugin adds the transcript tool and two skills:

```
/plugin marketplace add Plainprobe/plainprobe-skills
/plugin install plainprobe-youtube@plainprobe
```

### Clients that accept a remote URL with headers (Grok Build, formerly Cursor, for example)

```json
{
  "mcpServers": {
    "plainprobe": {
      "url": "https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai,plainprobe/url-to-markdown",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

`tools/list` returns the two tools above plus four Apify helpers that read run results or stop a run.

### Only one tool

Every tool definition takes room in your agent's context. If you only need transcripts:

```
https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai
```

## Agent skill: find the exact moment something is said

For coding agents that support [skills](https://github.com/vercel-labs/skills) (Claude Code, Cursor, Codex and others):

```bash
npx skills add Plainprobe/plainprobe-skills
```

[`youtube-quote-finder`](https://github.com/Plainprobe/plainprobe-skills/blob/main/skills/youtube-quote-finder/SKILL.md) searches YouTube captions and answers with a quote and a link to the second. It uses the Apify CLI and your own token.

## Example prompts

- "Get the transcript of https://www.youtube.com/watch?v=jNQXAC9IVRw and quote it with timestamps."
- "Which videos published by this channel in the last 7 days mention pricing? Link to the exact second."
- "Convert this PDF to Markdown and summarize it: https://example.com/report.pdf"

## More tools

Sitemaps, website contacts, SEO audit, company enrichment and screenshots are listed on [apify.com/plainprobe](https://apify.com/plainprobe). Add any of them to the `tools=` parameter. Guide: [plainprobe.github.io/for-ai-agents](https://plainprobe.github.io/for-ai-agents/).

## License

MIT
