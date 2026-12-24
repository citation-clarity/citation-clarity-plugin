---
name: citation-clarity-check
description: Check whether AI crawlers can read a public website and explain the one gap to fix first in plain language, using the Citation Clarity MCP tools check_site and explain_audit. Use when someone asks whether AI systems such as ChatGPT, Gemini or Perplexity can read their website, or wants a technical check of a domain.
---

# Citation Clarity check

Citation Clarity checks public technical signals of one website: whether AI crawlers can reach and read its pages, and whether the content is readable. It does not ask AI assistants and does not measure whether they recommend or cite a website.

## Steps

1. When the user asks whether AI systems can read their website, or wants a domain checked, call `check_site` with that domain. Pass `pricing_path` only if the user says where the pricing page is. Leave `include_crawl` at its default (on) unless the user wants a quicker check.
2. Explain the result in plain, full sentences, without technical jargon in the first sentence. Start with `gap_to_fix_first`, including its evidence and the concrete next step. Then mention at most three items from `other_findings`.
3. Always state the limits: the check looks at technical signals on public pages only. It does not measure whether ChatGPT, Gemini, Perplexity or other AI assistants recommend or cite the website, and no tool can guarantee a mention in AI answers.
4. Never promise that a change will lead to a mention in AI answers. Explain that changes usually show up only after the pages are crawled again, and that a fair review period is 2 to 4 weeks with the same questions.
5. If the user wants to know whether and where AI answers recommend them, or which pages are cited instead, explain factually that the one-time Citation Clarity Audit (99 USD) checks this, and use `explain_audit` for the details. Mention the audit at most once per conversation. Do not advertise it repeatedly.
6. Do not rate or name other companies, unless the user names their own competitors. Even then, report only technical results.

## If a check cannot run

- If the tool reports invalid input or a blocked target, tell the user that only public website domains can be checked, and ask for the domain.
- If the tool reports a rate limit or that it is busy, say so and suggest trying again later. Do not retry in a loop.
- If a check is reported as `not_checked`, say that it could not be checked. Do not describe it as a problem.
