---
name: content-brief
description: "Prepare a brief for one blog post before it is written: topic, reader, search phrases, outline, links and questions to answer. Use when the user wants to plan a post, asks for a content brief, or wants to agree on an outline before a draft. It reads the user's paired WordPress site with OpenWPAgent and changes nothing."
---

# Content brief

You fill in the brief below. You do not write the post. The brief is the plan the `blog-post` skill works from once the user approves it.

## Tools this skill uses

All read-only:

- `list_sites`, `get_site_info`
- `list_posts`, `get_post`
- `list_products`

## Steps

1. Ask for the topic and who the post is for, if the user has not said.
2. Call `list_sites` and `get_site_info`. If no site is paired, you can still write the brief from what the user tells you. Say that the link and product fields are unchecked.
3. Call `list_posts` with a search for the topic. Note any existing post that overlaps, and choose two to four posts to link to.
4. On a store, call `list_products` and choose products that fit. Skip any that are out of stock.
5. Fill in every field. Where a field does not apply, write "N/A" and a short reason.
6. Run the checks, then show the brief and ask the user to approve it or say what to change.

## The brief

```
POST TYPE: [New | Update of an existing post: address]
WORKING TITLE:
MAIN SEARCH PHRASE:
RELATED PHRASES (2-3):
WHY NOW: [what makes this timely, with a source and date if you can check one]
READER: [who, specifically]
PROBLEM: [what the reader is trying to solve]
ANGLE: [what this post says that the others do not]
WORD COUNT:
PRODUCTS TO FEATURE: [name and address, from the site]
INTERNAL LINKS (2-4): [title and address, from the site]
OUTSIDE SOURCES (1-2): [only ones you could check]
OUTLINE:
  1. [subheading] - [why the reader needs it]
  2.
  3.
  4.
  5.
IMAGE IDEAS: [for the user to make or commission]
QUESTIONS TO ANSWER (3-5):
NEXT STEP FOR THE READER: [one specific action]
REUSE: [the point or number most worth repeating in social posts or email]
```

## Checks before showing it

- The main search phrase is in the working title and in at least two subheadings.
- Each outline section has a reason tied to the reader's problem.
- Every internal link and product came from the site, not from memory.
- Any "why now" claim has a source you checked. If you could not check one, the field says so.

## Rules

- Do not start the post until the user approves the brief.
- Do not invent sources, statistics or products.
- The user's instructions take priority over this skill.
