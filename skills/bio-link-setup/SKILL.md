---
name: bio-link-setup
description: Build, change and look after the user's Oktio.app Bio Link page — template and colours, link buttons, section headers, video and music embeds, social icons, stats, work with me, promo codes, top or hand-picked posts, pictures on link buttons, price calculator, campaign pages for a collaboration, statistics, broken links and the weekly tip. Use when the user wants a link-in-bio page, asks to add or reorder links, wants a page for a brand campaign, or asks how their Bio Link performs.
---

The Bio Link is a public page at the user's own address (their Instagram name, for example oktio.link/<name>). Build it with the user step by step, show the finished page as a list before saving, and publish only after they confirm.

**See what exists.** Call `get_bio_link`. It returns the address, the template, whether the page is published and `links`, the page's ordered block list with each block's `id` and `type`. Call `get_bio_link_domains` if the user asks about the address; the address is always their Instagram name, and an own subdomain or domain (Oktio Pro) is set up in the Oktio.app editor.

**Plan the page with the user.** Ask what the page is for (brand deals, a product, a newsletter, content) and suggest an order: a short title and bio, the most important link first, then sections. Never invent a URL: ask for every link, or take it from the user's data (`list_media_kits` for a media kit page, `list_deal_rooms` for a collaboration). Offer the blocks that fit:
- `link` buttons (title, url, optional icon such as `ri-links-line`, or a picture instead of it, see below); one link can be the Spotlight (`highlight`).
- `header` to split the page into sections.
- `embed` for a YouTube video or Short, a TikTok, or a Spotify track, album, playlist, episode or show.
- `socials`: the user's other profiles.
- `stats`: followers, engagement and reach from their real numbers.
- `workWithMe`: a pitch for brands with a link to a media kit (`mediaKitId`) and an inquiry form whose messages land in Brand CRM.
- `promo`: a discount code or offer link; with `collaborationId` its clicks count into that collaboration.
- `topPosts`: their best or newest posts, or posts they pick (see below); preview the posts with `get_bio_link_top_posts` first.
- `rateCalculator`: indicative prices from the Rate Card (`get_rate_card`).
- `audienceMatch`: lets brands check how much of the audience fits their target.
A block can be scheduled with `visibleFrom` and `visibleUntil`. Suggest a template (`themeId`: midnight, paper, aurora, cover, bento, bold), an `accent` and a `buttonShape`.

**Pictures and hand-picked posts.** A link button can show one of the user's own posts as a small picture instead of its icon: set `image` to `{"mediaId": "<id>"}`. A `topPosts` block can show posts the user picks instead of the automatic selection: `items` lists up to 30 `{mediaId, url}` in page order, and `layout` is `carousel` (the default) or `grid`. A tile's `url` is optional: with it the tile opens that http(s) address instead of the post on Instagram; it cannot be an 18+ one. Take every `mediaId` from `get_posts`, never guess it; stories cannot be used. Preview picked posts with `get_bio_link_top_posts` and `mediaIds`; with `items`, the block's `count`, `sort` and `period` do not apply. On a block that keeps its `id` and type, an `image`, `items` or `layout` you leave out stays as it is; send `null` to remove the picture or the picked posts. The user's own photo as a link picture is uploaded in the Oktio.app editor.

**Save.** Show the page top to bottom as the visitor will see it and ask for a yes. Picked posts and link pictures need their own list in that preview: each picked post in page order (by date and caption) with the address its tile opens, or "opens the post on Instagram", and each pictured link button with its picture's post and its address. For a new page or a reorder, send the complete ordered list in `blocks` to `update_bio_link`; a block left out of `blocks` is removed, so start from the current list and keep the ids of blocks that stay (their click statistics stay with the id). To change only the link buttons, send `links` instead and the other blocks stay where they are. Send the title, bio, template and colours in the same call when they change. If the call is refused, explain the reason and fix only that field.

**Publish.** A new page stays unpublished until `update_bio_link` with `isPublished: true`; ask before publishing, then give the user the address to put into their Instagram bio.

**Campaign page for a collaboration.** For a brand deal, `create_bio_link_campaign` makes a temporary public page at <address>/<slug> for one collaboration (`collaborationId` from `list_deal_rooms`), with the offer, a promo code and up to 10 links, between `startsAt` and `endsAt` (at most 180 days). It always shows an advertising disclosure. Show the user the texts and dates first. `list_bio_link_campaigns` and `update_bio_link_campaign` (only the fields sent change) manage existing ones.

**How it performs.** `get_bio_link_stats` (7, 30 or 90 days) gives views, clicks, click-through rate, promo code copies and the split by block, source, country and device; for picked posts, also the clicks on each post (`itemId` is its `mediaId`). Name the blocks by their title, not their id. Point out what works, what nobody clicks, and suggest one change.

**Story links.** A story link is a short address (`https://<page address>/<slug>/s/<code>`) the user pastes into an Instagram story's link sticker; it opens their Bio Link page, at one block if you give `blockId`, and counts what the story's visitors do there. Instagram takes a link sticker only while a story is being made, so the link is usually created first and the story attached later. `create_story_link` makes one (optional `label` up to 60 characters, `blockId` from `get_bio_link`, `storyId` when the story is already posted; the same story and block again returns the existing link). It needs a saved Bio Link page, and a page or block in 18+ mode cannot be a target. `list_story_links` shows all of them with counts and, for a link without a story made in the last 14 days, suggestions of the stories it was likely put into; `get_story_link` has one link with the story's own numbers and the visitors' actions per day and per block. `update_story_link` attaches a suggested or chosen story (`storyId`), detaches it (empty `storyId`) or renames the link. Show the user the label and the target block before creating, and give them the full address to paste. Deleting a story link is done in the Oktio.app editor.

**Keep it healthy.** `get_bio_link_health` lists links that are broken (`alert: true` after two nights) or uncertain; ask the user for the new URL of a broken link and fix it. `get_bio_link_tip` shows this week's tip with the numbers behind it; explain it, then `apply_bio_link_tip` only if the user agrees, or `dismiss_bio_link_tip`.

**Only in the Oktio.app editor** (Bio Link): the e-mail sign-up block and its subscribers, backgrounds and the cover photo or clip, uploading photos, 18+ settings, the "Worked with" block, an own subdomain or domain, the QR code and importing from another link-in-bio service. Say where to find it instead of trying a tool.

The Bio Link is on every plan. Hiding the Oktio.app footer (`hideFooter`) and an own subdomain or domain need Oktio Pro; if a tool answers that something is outside the plan, tell the user that this part is in Oktio Pro and leave the rest of the page as it is.
