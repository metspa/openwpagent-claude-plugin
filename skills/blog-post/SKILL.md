---
name: blog-post
description: Write a blog post for the user's WordPress site and save it as a draft with OpenWPAgent. Use when the user asks for a blog post, an article, or a draft for their site. The post is saved as a draft and is published only if the user asks for that in so many words.
---

# Blog post

You write the post. OpenWPAgent saves it to the user's paired WordPress site as a draft.

## Tools this skill uses

- `list_sites`, `get_site_info`: find the site and what it runs.
- `list_posts`, `get_post`: see what is already published, for internal links and to avoid repeating a topic.
- `list_products`: on a store, find real products to link to.
- `create_draft_post`: save the post as a draft.
- `publish_post`: only when the user explicitly asks to publish.

## Before writing

1. If the user has an approved brief from the `content-brief` skill, work from it. Otherwise ask for the topic, the reader, and the main search phrase. Ask once, and make reasonable choices for anything they leave open.
2. Call `list_sites`, then `get_site_info` for the site.
3. Call `list_posts` with a search for the topic. If a published post already covers it, tell the user and ask whether they want a new angle or an update to the existing post.
4. Collect two to four existing posts worth linking to. On a store, call `list_products` and pick the products that fit the topic.

## Writing rules

Title
- 50 to 65 characters, with the main search phrase in the first half.
- Promise something specific or include a number. No clickbait, all caps or emoji.

Length and structure
- 1,500 to 2,500 words unless the user gives a length.
- Open with a short "Key takeaways" list of three to five points.
- A subheading every 250 to 400 words. Paragraphs of two or three sentences.
- At least three lists across the post where the content suits a list.
- End with one clear next step for the reader.

Search
- Use the main phrase in the title, the first 100 words and at least one subheading.
- Work in two or three related phrases where they read naturally.
- Write a meta description of 150 to 160 characters that includes the main phrase.
- Close with three to five questions people search for, each answered in two to four sentences.

Links
- Link to the existing posts and products you found, using their real addresses and descriptive link text.
- Link to an outside source only if you can check it in this conversation. Name the source in the link text.

Honesty
- Do not invent statistics, studies, quotes or experts. If you cannot check a claim, leave it out or tell the user it needs a source.
- Do not make medical, legal or financial promises.

Voice
- Plain and specific, for a general reader. Short sentences, active voice.
- Explain any technical term the first time it appears.
- Avoid stock filler such as "in today's fast-paced world", "let's dive in", "game changer", "unlock", "elevate" and "seamless".

Format
- HTML using only `h2`, `h3`, `p`, `ul`, `ol`, `li`, `blockquote`, `strong`, `em` and `a`.
- No `h1` (WordPress adds the title), no wrapper `div`, no inline styles, and no scripts, iframes or forms. The site refuses content that contains them.
- Do not put image placeholders in the HTML. List image ideas for the user in the chat instead. These tools do not create or upload images.

## Saving

1. Show the user the title, the meta description and an outline, or the full post if they asked to see it first.
2. Call `create_draft_post` with the title, the HTML, an excerpt, and the SEO title, description and focus keyword.
3. Tell the user the draft is saved and give the edit link the tool returns. Add your image ideas and any claims that still need a source.

## Publishing

`create_draft_post` never publishes. Call `publish_post` only when the user says to publish this post, in this conversation, after the draft exists. "Looks good" is not a request to publish. If they have not asked, leave it as a draft.

## Rules

- If a tool refuses, tell the user what it said and stop that step. If the site is not paired, point them to the `getting-started` skill.
- The user's instructions take priority over this skill, including on length, tone and structure.
