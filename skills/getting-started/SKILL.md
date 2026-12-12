---
name: getting-started
description: "Set up OpenWPAgent for use in Claude: install the WordPress plugin, pair the site, and sign in. Use when the user is new to OpenWPAgent, when a tool says no site is paired or the plugin needs an update, or when the user asks how to connect their WordPress site."
---

# Getting started

Walk the user through setup one step at a time. The user does each step themselves, in their browser. You check progress with the read-only tools.

## Tools this skill uses

- `list_sites`: check whether a site is paired and healthy.
- `get_site_info`: confirm the connection works end to end.
- `get_account_overview`: check that the user is signed in, and to which organization.

## What works without setup

`audit_wordpress_site`, `audit_seo_discoverability` and `review_homepage_design` read public pages. They need no account and no plugin. If an audit is all the user wants, skip the rest and use the `site-audit` skill.

## Setup

1. Account. The user needs an OpenWPAgent account at https://app.openwpagent.com. Reading and changing content on their site through Claude needs a paid plan. The tools say so if the plan does not include it. State this once and do not press it.
2. Install the plugin. The user downloads the OpenWPAgent plugin from https://app.openwpagent.com/account/plugins, then in WordPress goes to Plugins, Add New, Upload Plugin, chooses the ZIP, and activates it. The site tools need plugin version 1.6.0 or later.
3. Pair the site. In WordPress, the user opens the OpenWPAgent settings page and chooses "Connect to Dashboard". They approve the pairing on the OpenWPAgent page that opens, signed in to the account from step 1.
4. Sign in from Claude. The first time a tool needs the account, Claude opens the OpenWPAgent sign-in page. The user signs in, chooses one organization, and chooses Allow. To change content they must allow changes as well as reading.
5. Check. Call `list_sites`. The site should be listed as connected. Then call `get_site_info` to confirm the site answers.

## If something is wrong

- No sites listed: pairing did not finish, or the user chose a different organization when signing in. Ask which organization they paired the site with.
- The site is listed but needs a plugin update: the user updates the plugin in WordPress. The list can take up to a day to show the new version, but the tools work straight after the update, so try `get_site_info`.
- The site cannot be reached: it must be public and served over HTTPS. A firewall, a maintenance mode, a password on the whole site, or a security plugin that closes the REST API will block it.
- Signed in with read access only: the user approves the connection again and allows changes.

## Rules

- Never ask for a WordPress password, an application password, an API key or payment details, and do not accept them if offered. The user enters their OpenWPAgent password only on the OpenWPAgent sign-in page.
- Do not tell the user which plan to buy. If they ask about plans, point them to https://openwpagent.com/pricing.
- The user's instructions take priority over this skill.
