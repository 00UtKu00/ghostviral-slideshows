---
name: make-slideshow
description: Make a photo slideshow or carousel for TikTok or Instagram with GhostViral. Use when the user asks for a TikTok slideshow, an Instagram carousel, swipeable slides for social media, or wants to edit, render or post one.
---

# Make a slideshow

Use the GhostViral Slideshows connector.

1. Settle the topic. Ask only if it is missing. Use 9:16 for TikTok and 4:5 when the same post also goes to Instagram.
2. Call `create_slideshow` without `confirm`. Tell the user the credit price and suggest one template that fits the topic. Templates with a photo on every slide, such as `tiktok-classic`, `cinematic-still` and `moody-serif-guide`, also accept drawn pictures.
3. After the user agrees, call `create_slideshow` with the same fields and `confirm: true`.
4. Read the slides critically. The first slide has to make someone stop: one concrete claim or question, under about ten words. Fix weak or repeated lines with `edit_slideshow`. Do not add invented statistics, results or quotes.
5. If the user wants drawn pictures, follow the `draw-slide-art` skill.
6. Call `render_slideshow`. If it reports overflowing or unreadable text, shorten that slide with `edit_slideshow`.
7. Give the user the slide image links and the ZIP link.

## Posting

Post only when the user asks. Call `list_social_accounts`, then `post_slideshow` without `confirm`. Show the account, the caption, the fee and whether it is a draft or a public post. Call it again with `confirm: true` after the user agrees.
