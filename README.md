# Citation Clarity plugin

Check whether AI crawlers can read your public website, see what blocks or hides your content, and get the one gap to fix first. Read-only: no login and no access to your website or CMS.

The plugin contains one remote MCP server and one skill.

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

Then ask, for example: "Can AI crawlers read example.com?"

## Limits of use

To keep the free check fair, each client can run at most 10 checks per hour and 30 checks per day. Only public website domains can be checked. IP addresses, local names and private networks are refused.

## License

MIT License. See [LICENSE](LICENSE).

The technical checks are based on `site_check.py` from [openaeo](https://github.com/wespreadjam/openaeo) (`skills/openaeo/scripts/site_check.py`, commit `c2ceed6613c58da37aea4b5e1e4df97f8fb3d659`), MIT License, Copyright (c) 2026 openaeo contributors, with local additions for snippet blockers, click depth and broken internal links, and with a hardened fetch layer for the hosted server.

## Contact

Citation Clarity, https://citationclarity.com/, hello@citationclarity.com
