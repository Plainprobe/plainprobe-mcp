# Plainprobe MCP server

Web, document and company data tools for AI agents, served through the official [Apify MCP server](https://mcp.apify.com).
One remote endpoint gives your agent 13 tools: company enrichment, EU company registers, hiring signals, website contacts, tech stack, URL to Markdown, document to Markdown, YouTube transcripts, SEO audit, sitemaps, link checks and screenshots.

- Registry name: `io.github.Plainprobe/plainprobe-actors` ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=plainprobe))
- Transport: streamable HTTP (remote, nothing to install)
- Auth: your Apify API token (`Authorization: Bearer <token>`). Get one at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).
- Pricing: pay per result on Apify; failed items are free on most tools. See each tool page.

## Tools

| Tool | What it does |
|---|---|
| [`plainprobe/company-enrichment-by-domain`](https://apify.com/plainprobe/company-enrichment-by-domain) | Turn a domain into a verified company (legal name, VAT, LEI, contacts). |
| [`plainprobe/company-registry-lookup`](https://apify.com/plainprobe/company-registry-lookup) | Look up companies in official registers and GLEIF. |
| [`plainprobe/french-company-profile`](https://apify.com/plainprobe/french-company-profile) | Official profile of a French company by SIREN, SIRET or name. |
| [`plainprobe/company-hiring-signals`](https://apify.com/plainprobe/company-hiring-signals) | Find who is hiring at a company, from official ATS APIs. |
| [`plainprobe/website-contact-finder`](https://apify.com/plainprobe/website-contact-finder) | Find public emails, phones and social profiles of a website. |
| [`plainprobe/domain-tech-stack-intelligence`](https://apify.com/plainprobe/domain-tech-stack-intelligence) | Detect the tech stack, DNS and email security of a domain. |
| [`plainprobe/url-to-markdown`](https://apify.com/plainprobe/url-to-markdown) | Get clean Markdown from a URL, main content only. |
| [`plainprobe/document-to-markdown`](https://apify.com/plainprobe/document-to-markdown) | Convert PDF, Word, PowerPoint and scans to Markdown for LLMs. |
| [`plainprobe/youtube-transcript-ai`](https://apify.com/plainprobe/youtube-transcript-ai) | Get YouTube transcripts as text and RAG-ready chunks. |
| [`plainprobe/website-seo-ai-readiness-audit`](https://apify.com/plainprobe/website-seo-ai-readiness-audit) | Audit pages for SEO and AI-crawler readiness. |
| [`plainprobe/sitemap-url-extractor`](https://apify.com/plainprobe/sitemap-url-extractor) | Get every URL of a website from its sitemaps. |
| [`plainprobe/bulk-url-status-checker`](https://apify.com/plainprobe/bulk-url-status-checker) | Check HTTP status and redirects of thousands of URLs. |
| [`plainprobe/website-screenshot-monitor`](https://apify.com/plainprobe/website-screenshot-monitor) | Take website screenshots and detect visual changes. |

All tools: [apify.com/plainprobe](https://apify.com/plainprobe). Guide for agents: [plainprobe.github.io/for-ai-agents](https://plainprobe.github.io/for-ai-agents/).

## Setup

### Claude Desktop, Cursor, Windsurf and other MCP clients

```json
{
  "mcpServers": {
    "plainprobe": {
      "url": "https://mcp.apify.com?tools=plainprobe/company-enrichment-by-domain,plainprobe/company-registry-lookup,plainprobe/french-company-profile,plainprobe/company-hiring-signals,plainprobe/website-contact-finder,plainprobe/domain-tech-stack-intelligence,plainprobe/url-to-markdown,plainprobe/document-to-markdown,plainprobe/youtube-transcript-ai,plainprobe/website-seo-ai-readiness-audit,plainprobe/sitemap-url-extractor,plainprobe/bulk-url-status-checker,plainprobe/website-screenshot-monitor",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http plainprobe "https://mcp.apify.com?tools=plainprobe/company-enrichment-by-domain,plainprobe/company-registry-lookup,plainprobe/french-company-profile,plainprobe/company-hiring-signals,plainprobe/website-contact-finder,plainprobe/domain-tech-stack-intelligence,plainprobe/url-to-markdown,plainprobe/document-to-markdown,plainprobe/youtube-transcript-ai,plainprobe/website-seo-ai-readiness-audit,plainprobe/sitemap-url-extractor,plainprobe/bulk-url-status-checker,plainprobe/website-screenshot-monitor" --header "Authorization: Bearer <YOUR_APIFY_TOKEN>"
```

### Only some tools

Keep only the tools you need in the `tools=` parameter, for example:

```
https://mcp.apify.com?tools=plainprobe/url-to-markdown,plainprobe/youtube-transcript-ai
```

## Example prompts

- "Find the legal name, VAT number and public emails of acme.fr."
- "Convert this PDF to Markdown and summarize it: https://example.com/report.pdf"
- "Which of these 500 URLs are broken or redirected?"
- "Is example.com hiring engineers right now?"

## Files

- [`server.json`](server.json): the MCP Registry manifest of this server.

## License

MIT
