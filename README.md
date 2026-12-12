# OpenWPAgent for Claude

![OpenWPAgent](.claude-plugin/icon.png)

OpenWPAgent connects Claude to a WordPress or WooCommerce site. Claude does the thinking and the writing. OpenWPAgent checks who you are and what your plan includes, then passes each action to your own site.

You can use it two ways. Anyone can ask Claude to audit a public WordPress site, with no account. With an OpenWPAgent account and a paired site, Claude can also read your posts and products, save drafts, and update SEO and product copy after you approve each change.

## What is in this plugin

- A reference to the OpenWPAgent connector at `https://app.openwpagent.com/api/mcp`.
- Five skills that tell Claude how to use it.

| Skill | What it does |
|---|---|
| `site-audit` | Runs the three audits, ranks the findings, and applies SEO title and description fixes once you confirm them. |
| `content-brief` | Plans one post: reader, search phrases, outline, links to your existing posts and products. Changes nothing. |
| `blog-post` | Writes a post and saves it as a draft. Publishes only if you ask. |
| `product-optimizer` | Rewrites product names, descriptions and SEO fields, and saves the ones you approve. |
| `getting-started` | Walks you through installing the WordPress plugin, pairing your site and signing in. |

## Install

In Claude Code:

```
/plugin marketplace add metspa/openwpagent-claude-plugin
/plugin install openwpagent@openwpagent
```

In the Claude apps, add the connector on its own: open Customize, then Connectors, choose Add custom connector, and enter `https://app.openwpagent.com/api/mcp`. Full steps are at https://openwpagent.com/docs/claude-connector.

## What you need

The three audit tools need nothing. They read pages that are already public.

Everything else needs:

1. An OpenWPAgent account on a paid plan. Site tools are not part of the Free plan. Prices are at https://openwpagent.com/pricing.
2. The OpenWPAgent WordPress plugin, version 1.6.0 or later, installed on your site.
3. Your site paired with your account. In WordPress, open the OpenWPAgent settings and choose Connect to Dashboard.
4. A sign-in from Claude. Claude opens the OpenWPAgent sign-in page the first time a tool needs your account. You choose one organization and what the connection may do.

Ask Claude to "help me get started with OpenWPAgent" and the `getting-started` skill takes you through it.

## Tools

Audits of a public site, no sign-in:

- `audit_wordpress_site`
- `audit_seo_discoverability`
- `review_homepage_design`

Reading your paired site:

- `list_sites`, `get_site_info`
- `list_posts`, `get_post`
- `list_products`, `get_product`

Changing your paired site. By default Claude asks before it runs one of these:

- `create_draft_post` always creates a draft
- `update_post`
- `publish_post`
- `update_seo_meta`
- `update_product` changes name, descriptions and SEO fields, and cannot change price, SKU, stock or status
- `update_product_stock`

Your OpenWPAgent account (sites, agents, runs, approvals, credits) has nine more tools, described in the documentation.

## What it does not do

It does not generate images, video or audio, and it does not upload media. It cannot take payments, change prices, place orders, or change your plan or billing. It cannot delete content. Scheduled agents and media generation stay in the OpenWPAgent dashboard.

A page or product that contains embedded code, such as a script, an iframe or a form, cannot be edited from Claude, because WordPress would strip that code on save. Edit those in WordPress.

## Example prompts

- "Audit example.com with OpenWPAgent. It is my site. What should I fix first?"
- "Plan a blog post about choosing a standing desk, using what is already on my site."
- "Write that post and save it as a draft."
- "Rewrite the descriptions of my five most recently changed products and show me before and after."

## Privacy Policy

The full policy is at https://openwpagent.com/privacy.

This plugin contains no code that runs on your computer. It holds text instructions for Claude and the address of the OpenWPAgent connector. It collects nothing itself.

When Claude calls a tool, the connector receives that tool's inputs: a site address for an audit, or the content of a draft or an edit for your own site. For signed-in tools it also receives the connection's access token. It does not receive the rest of your conversation, your Claude account details, or your files.

Audits read public pages and store neither the pages nor the result. To limit abuse we keep short-lived request counters, which hold a number and a time and nothing from the page. Reads of your paired site pass through to Claude and are not stored. Every change made to your site is recorded in your organization's audit log with the tool, the item changed, the outcome and the app that made it. The text of your content is not written to that log. The WordPress plugin keeps its own action log on your site, which records the length of each field but not its content.

OpenWPAgent never asks for your WordPress password, an application password, an API key or payment details through Claude. You can remove a connection at any time at https://app.openwpagent.com/account/connected-apps, and it stops working at once.

Sub-processors are listed at https://openwpagent.com/sub-processors. Privacy questions go to privacy@openwpagent.com.

## Support

Email support@openwpagent.com. We aim to reply within one business day.

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
