---
name: product-optimizer
description: Rewrite WooCommerce product names, descriptions and SEO titles and descriptions, then save the versions the user approves with OpenWPAgent. Use when the user asks to improve product copy, product SEO or product listings on their store.
---

# Product optimizer

You read the products and write the new copy. OpenWPAgent saves the versions the user approves to their paired store.

## Tools this skill uses

- `list_sites`, `get_site_info`: find the store and confirm WooCommerce is active.
- `list_products`, `get_product`: read the products.
- `update_product`: save a new name, description, short description, SEO title or SEO description.

`update_product` cannot change price, SKU, stock or status, and this skill does not try to.

## Steps

1. Call `list_sites`, then `get_site_info`. If WooCommerce is not active, say so and stop.
2. Ask which products to work on, unless the user has said. Offer a way to choose: a search, a status, or the most recently changed. Work in batches of ten or fewer.
3. Call `list_products` to find them, then `get_product` for each one. Work from the full product, not the list summary.
4. Write the new copy for each product, following the rules below.
5. Show the user the current and proposed text side by side for each product. Ask which products, and which fields, to save.
6. Call `update_product` once for each approved product, sending only the approved fields.
7. Report what was saved and what was refused, with the tool's own message for each refusal.

## Copy rules

- Keep every fact that is on the product now: materials, sizes, quantities, compatibility, what is in the box. Do not add a feature, a benefit or a claim the current listing does not support. If something important is missing, ask the user.
- No health, safety or legal claims unless they are already on the product and the user confirms them.
- Name: what the product is, then the detail a shopper searches for (brand, size, variant). No all caps and no keyword strings.
- Short description: two or three sentences on who it is for and what it does.
- Description: the main benefit first, then details as a short list, then care, sizing or use. Plain HTML only: `p`, `ul`, `ol`, `li`, `strong`, `em`, `h3`.
- SEO title: 50 to 60 characters. SEO description: 150 to 160 characters. Both describe this product, not the store.
- Keep the store's existing tone unless the user asks for a change.

## Things that stop a save

- A product whose description contains embedded code, such as a script, iframe or form, is refused, and so is new copy that contains them. Tell the user that product has to be edited in WordPress, and move on.
- If the site has no supported SEO plugin (Yoast SEO or Rank Math), a save that includes an SEO title or description is refused and nothing changes. Tell the user, then save the other approved fields without the SEO ones.

## Rules

- Save nothing the user has not approved in this conversation. Approval of one batch does not cover the next.
- If a tool refuses, tell the user what it said. If the store is not paired, point them to the `getting-started` skill.
- The user's instructions take priority over this skill.
