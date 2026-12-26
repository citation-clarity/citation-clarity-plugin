# Citation Clarity plugin

Check whether AI crawlers can read your public website, see what blocks or hides your content, and get the one gap to fix first. Read-only: no login and no access to your website or CMS.

The plugin contains one remote MCP server and one skill.

## Benchmark Snapshot (Dec 2026)

In December 2026, Citation Clarity ran two separate checks of technical AI search readiness signals. The first checked 30 purposefully selected B2B websites (19 B2B SaaS companies and 11 B2B agencies) on 22 December 2026. The second checked 15 well-known B2B SaaS homepages on 24 December 2026. The two samples are different, so their results are reported separately.

<p align="center">
  <img src="docs/assets/slide-01.png" width="300" alt="Cover: Blocking AI crawlers is rare. Unreadable pricing is not. 1 of 30 B2B websites blocked AI crawlers, 7 of 30 had no structured data, 14 of 30 showed no readable price.">
  <img src="docs/assets/slide-06.png" width="300" alt="No readable price at /pricing: 10 of 11 agencies, 4 of 19 SaaS companies, 14 of 30 overall.">
  <img src="docs/assets/slide-07.png" width="300" alt="llms.txt is optional and sits at step 6 of 7 in our free check, which lists readable pricing as step 7. 13 of 15 SaaS homepages served a real llms.txt, 16 of 30 B2B websites had none.">
</p>

| Finding | Result | Checked |
|---|---|---|
| Blocked AI crawlers in robots.txt | 1 of 30 B2B websites | 22 Dec 2026 |
| No structured data (JSON-LD) on the homepage | 7 of 30 B2B websites | 22 Dec 2026 |
| No readable price at /pricing | 14 of 30 B2B websites (10 of 11 agencies, 4 of 19 SaaS companies) | 22 Dec 2026 |
| No llms.txt | 16 of 30 B2B websites | 22 Dec 2026 |
| Allowed all five AI crawlers in robots.txt | 14 of 15 B2B SaaS homepages | 24 Dec 2026 |
| Served a real llms.txt | 13 of 15 B2B SaaS homepages | 24 Dec 2026 |

The order this check uses to pick the first gap to fix has seven steps: 1. Homepage reachable, AI crawlers not blocked. 2. No snippet blockers on key pages. 3. Real text in the raw HTML. 4. Structured data, then Organization schema. 5. No broken internal links, no pages over 3 clicks deep. 6. llms.txt present and served as plain text (optional). 7. Readable prices on the pricing page.

Full benchmark: [B2B AI Search Readiness Benchmark 2026](https://citationclarity.com/b2b-ai-visibility-benchmark-2026.html).

## What it checks

`check_site` reads public pages of one domain and reports:

- robots.txt and whether AI search crawlers are blocked, plus how the server answers requests that identify as AI crawlers
- snippet blockers such as `nosnippet`, `max-snippet:0` and `data-nosnippet`
- structured data (JSON-LD, Organization), the canonical tag and the amount of readable text in the raw HTML
- `llms.txt` and `sitemap.xml`
- readable prices on the pricing page
- with the crawl (on by default, up to 25 pages): broken internal links and pages more than 3 clicks from the homepage

The result lists every check with its evidence, names the one gap to fix first in plain language, adds up to three other findings, and states its limits.

`explain_audit` returns a fixed description of the one-time Citation Clarity Audit (99 USD) and the optional monthly monitoring (49 USD per month).

## Limits

The check looks only at public technical signals. It does not ask ChatGPT, Gemini, Perplexity or any other AI assistant, and it does not measure whether they recommend or cite a website. No tool can guarantee a mention or recommendation in AI answers. The one-time Citation Clarity Audit at https://citationclarity.com/ tests live AI answers and competitors.

## Privacy advantage

- Read-only: the server only requests public pages.
- No login, no password, no API key.
- No access to your website, hosting or content management system, and no write access.
- Stateless: checked domains and results are not stored. See [PRIVACY.md](PRIVACY.md).

## Tools

| Tool | Input | Purpose |
|---|---|---|
| `check_site` | `domain` (required), `pricing_path` (optional), `include_crawl` (optional, default true) | Technical read-only check and the one gap to fix first |
| `explain_audit` | none | Description of the audit and monitoring |

Both tools are read-only.

## Use it now as a custom connector

The remote MCP endpoint is:

```
https://mcp.citationclarity.com/mcp
```

It uses the Streamable HTTP transport and needs no authentication.

- **Grok Bot:** open the connector settings, add a custom connector, and enter the endpoint URL above.
- **Cursor:** add the server to your MCP configuration, for example in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "citation-clarity": {
      "url": "https://mcp.citationclarity.com/mcp"
    }
  }
}
```

- **Claude Code:**

```bash
claude mcp add --transport http citation-clarity https://mcp.citationclarity.com/mcp
```

- **Claude (Claude.ai / Claude Desktop):** add `https://mcp.citationclarity.com/mcp` as a remote custom connector (no authentication required).
- **OpenAI Codex / Windsurf / any Streamable HTTP MCP client:** configure a remote Streamable HTTP MCP server pointing to `https://mcp.citationclarity.com/mcp` (no API key or OAuth required).

Then ask, for example: "Can AI crawlers read example.com?"

## Limits of use

To keep the free check fair, each client can run at most 10 checks per hour and 30 checks per day. Only public website domains can be checked. IP addresses, local names and private networks are refused.

## License

MIT License. See [LICENSE](LICENSE).

The technical checks are based on `site_check.py` from [openaeo](https://github.com/wespreadjam/openaeo) (`skills/openaeo/scripts/site_check.py`, commit `c2ceed6613c58da37aea4b5e1e4df97f8fb3d659`), MIT License, Copyright (c) 2026 openaeo contributors, with local additions for snippet blockers, click depth and broken internal links, and with a hardened fetch layer for the hosted server.

## Contact

Citation Clarity, https://citationclarity.com/, hello@citationclarity.com
