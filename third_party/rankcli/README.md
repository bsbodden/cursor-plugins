# RankCLI

Cursor plugin that connects agents to [RankCLI](https://rankcli.dev) through RankCLI's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server.

Check a public URL for technical SEO and AI-search readiness: AI crawler access, robots.txt, structured data, Core Web Vitals, security headers, images and mobile, plus generated robots.txt, schema and header configs. No sign-in.

## Install

1. Open Cursor Settings, then Plugins.
2. Search for **RankCLI** and click Install.

Or run `/add-plugin rankcli`.

## MCP

```json
{
  "mcpServers": {
    "rankcli": {
      "type": "http",
      "url": "https://mcp.rankcli.dev/mcp/free"
    }
  }
}
```

The endpoint needs no sign-in or API key. Every tool is read-only and only fetches the public URL you give it.

## What agents can do

| Area | What it does | Tools |
| --- | --- | --- |
| Audit | Run the full SEO and AI-search audit on a page, check whether AI search engines can read and cite it, and list known crawlers by purpose | `seo_analyze`, `seo_geo_check`, `seo_ai_crawlers` |
| Crawler access | Read robots.txt as each crawler class does and generate a robots.txt that admits the ones you want | `seo_robots_ai`, `seo_generate_robots` |
| Page checks | Estimate Core Web Vitals and check structured data, security headers, images, internal links and mobile setup | `seo_core_web_vitals`, `seo_structured_data`, `seo_security_headers`, `seo_images`, `seo_internal_links`, `seo_mobile` |
| Generators | Produce JSON-LD templates and a security-header config | `seo_generate_schema`, `seo_generate_security_headers` |

The same checks run locally with `npx @rankcli/cli audit -u <url>` ([source](https://github.com/integrallis/rankcli)).
