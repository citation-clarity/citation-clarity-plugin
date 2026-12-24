# Privacy notice for the Citation Clarity MCP server

Last updated: 24 December 2026

This notice describes the remote MCP server at `https://mcp.citationclarity.com/mcp`, which provides the tools `check_site` and `explain_audit` for the Citation Clarity plugin. The Citation Clarity website has its own privacy policy at https://citationclarity.com/privacy.html.

## What the server does

- `check_site` requests publicly available pages of the domain you enter, such as the homepage, robots.txt, llms.txt, sitemap.xml, the pricing page and up to 25 pages linked from the sitemap. It reads them the way a normal browser or crawler would.
- `explain_audit` returns a fixed text. It does not contact any website.

## No login and no write access

The server never asks for a login, password, API key or access to your website, hosting or content management system. It does not change or publish anything on any website.

## What is processed

- The domain you enter, and the optional pricing path, are used to run the check and to return the result to the app that called the tool.
- The websites that are checked see requests from the Citation Clarity server, including its IP address.
- The server receives your IP address as part of each connection. It uses the IP address only to enforce rate limits (at most 10 checks per hour and 30 checks per day per IP address). The counters are kept in memory only and disappear when the server restarts, and in any case they cover at most the last 24 hours.

## What is stored

The server is stateless. It does not write the domains you check, the results, or your IP address to disk. Operational log lines contain only the time, the outcome and the duration of a check, without the domain and without the IP address. The hosting provider's web server (nginx) may keep standard access logs for its own operation.

## What is not done

- No AI assistant is queried.
- No cookies are set.
- No data is sold or shared with third parties for their own purposes.
- No contact details are collected, and no form or payment is part of the plugin.

## Contact

Citation Clarity, hello@citationclarity.com
