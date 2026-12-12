---
name: site-audit
description: Audit a WordPress or WooCommerce site with OpenWPAgent, rank what to fix, and apply SEO title and description fixes to the user's paired site after they confirm. Use when the user asks for a site audit, an SEO or AI-search check, a homepage review, or what to fix first on their site.
---

# Site audit

You run the audits, read the results and write the plan. The OpenWPAgent tools fetch the site and, if the user agrees, save SEO fixes to it.

## Tools this skill uses

Audits of public pages. These need no sign-in:

- `audit_wordpress_site`
- `audit_seo_discoverability`
- `review_homepage_design`

Reads and one write on the user's paired site. These need the user to be signed in to OpenWPAgent:

- `list_sites`, `get_site_info`
- `list_posts`, `get_post`, `list_products`, `get_product`
- `update_seo_meta`

## Steps

1. Get the site address. Ask whether the user owns the site, manages it, or has permission to review it. The audit tools take `authorized_to_review`, and you set it to true only when the user has said so.
2. Run the three audit tools on that address. If one fails or reports that the service is busy, say which one and carry on with the others.
3. Merge the findings into one list. Put first whatever blocks search engines or visitors (the site cannot be indexed, pages fail to load, a certificate problem). Then order the rest by how much each fix helps against how much work it takes. Keep the evidence each tool returned next to its finding, and do not add findings the tools did not report.
4. For each finding say what to change and where. Mark each one as either something you can apply from here (SEO titles, meta descriptions and focus keywords on posts, pages and products) or something the user or their developer does in WordPress.
5. Ask the user which of the SEO fixes they want applied. Wait for the answer.

## Applying SEO fixes

Do this only for a site the user has paired, and only after they confirm.

1. Call `list_sites`. If the site is not in the list, say so and point the user to the `getting-started` skill. Stop here.
2. Call `get_site_info` and check which SEO plugin is active. `update_seo_meta` writes to Yoast SEO or Rank Math. If neither is active, tell the user and stop.
3. Find the items with `list_posts` or `list_products`, then read each one with `get_post` or `get_product` so you can see its current SEO title and description.
4. Show the user a table: the item, the current title and description, and your proposed ones. Aim for titles of 50 to 60 characters and descriptions of 150 to 160. Write them from what the page says.
5. Call `update_seo_meta` once for each item the user approved. Do not change items they did not approve.
6. Report what was saved, and anything that was refused, using the tool's own message.

## Rules

- A confirmation covers the items the user saw. New items need a new confirmation.
- If a tool refuses (not signed in, plan does not include site tools, site not paired, site unreachable, plugin needs an update), tell the user what it said in one or two sentences and continue with the parts that still work. Do not argue for a purchase.
- The audit tools see only what a visitor sees. Do not claim anything about the WordPress dashboard, analytics or search rankings.
- The user's instructions take priority over this skill.
