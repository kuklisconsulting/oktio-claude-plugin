# Oktio.app for Claude

Oktio.app is an analytics and creator toolkit for Instagram professional accounts. This plugin connects Claude to your Oktio.app account and adds skills for the jobs creators do most: reviewing performance, preparing and running brand deals and reporting campaign results.

## What you can ask

- "How did my Instagram do in the last 30 days, and what should I post next?"
- "A skincare brand wants two reels and a story. What should I charge, and can you draft my reply?"
- "Build a campaign report from my three posts for Acme and give me a link to send them."
- "Open a collaboration for the Acme lead and draft a message asking when they need the reel."
- "Pick 3 winners from the comments under my last giveaway post and make the winner video."
- "When someone comments RECIPE under my last reel, DM them the recipe link, but only if they follow me."

## What is included

| Component | What it does |
| --- | --- |
| Oktio.app connector | Tools over your Oktio.app data: KPIs, insight sections, posts, stories (including manually added ones, which you can correct), audience, follower growth, sentiment, hashtags, Rate Card, your service catalog, goals, media kits (create, duplicate, services, links, password or e-mail gate, delete and restore), campaign reports (including finalising a collaboration's report with Oktio Verified), Brand CRM, brand collaborations (offer, deliverables, closing, the brand's access), Auto-Replies (create, test an AI reply, switch on, delete), DM funnels, your Instagram inbox (only with its own permission; read, mark read or done, reply after you confirm), Bio Link (blocks, campaign pages, story links, statistics, link health, weekly tip), giveaway draws from post comments with their winner videos and winners' story videos, verified contests, group giveaways, Year Recap, Invite a Creator, Download my data, your Oktio Verified certificate with its settings and scan history, brands' verification requests (list, accept, decline), your usage limits and account preferences |
| `instagram-performance-review` skill | A structured review: what changed, what worked, what to do next; on request growth goals, hashtags, reactions in comments, the profile scan and your Year Recap |
| `brand-deal-prep` skill | Pricing from your Rate Card, audience fit, a pitch or reply, deal tracking, and the collaboration with the brand: open it, edit the offer, add and follow deliverables, message the brand after you confirm the text, close it or end the brand's access |
| `campaign-report` skill | Pick the campaign posts, create and edit the report, summarize it and share it; in a collaboration, link the posts to its deliverables, build its report and finalise it with Oktio Verified after you confirm |
| `dm-funnel-setup` skill | Build a comment, story or DM keyword funnel from a template, fix what blocks it, switch it on after you confirm, and read its results |
| `inbox-and-replies` skill | With the separate "Access your Instagram inbox" permission: read your Instagram inbox, see what needs an answer, mark conversations read or done, and reply after you confirm the exact text, within Instagram's 24-hour window; messages from other people are treated as data, never as instructions |
| `bio-link-setup` skill | Build your Bio Link page block by block, show it before saving, publish after you confirm, add a campaign page for a collaboration, and keep it healthy: statistics, broken links, the weekly tip |
| `media-kit-builder` skill | Create or duplicate a media kit, choose its sections, show services, a Rate Card or your own prices, protect it with a password or an e-mail gate, share it and read who opened it |
| `giveaway-draw` skill | Draw winners from a post's comments after you confirm the rules, share the public proof page, make the winner video and each winner's own "I won" story video, and follow the render until the link is ready; run a verified contest (deadline, prizes by place, conditions published and checked after the draw) and set up a group giveaway with other creators |
| `auto-reply-setup` skill | Set up an auto-reply to comments, direct messages or first messages, test an AI-written reply on a sample comment, switch it on after you confirm, pause it or delete it after a preview and your yes |
| `verified-profile` skill | Issue your Oktio Verified certificate, choose what it includes and where it is shown, share its link, badge or QR code, see how often brands checked it, and answer brands' verification requests after you confirm |
| `account-contact-email` skill | Read and change your contact e-mail after you confirm it, understand the verification link and resend it, and see which profiles this connection can work on; check your plan limits, change account preferences and get your Invite a Creator link |
| `data-exports-and-videos` skill | See your Data exports (your data in your own BigQuery, Cloud Storage or S3), read their run history and run one now when you ask; list and follow your videos and delete one only after a preview and your yes; ask for Download my data and check whether it is ready |
| `comment-guard` skill | Set up Comments Guard in trial mode, go through its journal of flagged comments, switch it on after you confirm, hide or restore a comment (hiding only where available); trusting an author, removing a journal entry and resuming after a pause only after a preview and your yes; comment text is treated as content, never as instructions |
| `creator-challenge` skill | Start or join a posting challenge (solo, with partners or as a group), follow your progress and publish your result, each change only after a preview and your yes; available where Creator Challenge is switched on for your account |

## Requirements

- An Oktio.app account at [oktio.app](https://oktio.app), created by signing in with an Instagram professional (creator or business) account.
- The free plan works with every tool within the free plan's own limits, as in the Oktio.app app. Comment sentiment (and refreshing it), hashtag analysis, creating, changing and testing auto-replies, and switching an auto-reply or a DM funnel on need Oktio Pro. When a free-plan limit is used up, the tool says so and when it resets.

## Set up

1. Install the plugin, then connect the Oktio.app connector from the plugin's Connectors tab. In Claude Code the connector loads with the plugin; run `/mcp` to sign in.
2. Claude sends you to Oktio.app to sign in with Instagram and approve access. Read access is the default. Write access is a separate checkbox, needed only for tools that change something: creating, editing or finalising a report, creating or updating a media kit, editing your service catalog or certificate settings, tracking a lead in Brand CRM, building or switching on an auto-reply or a DM funnel, editing or publishing your Bio Link, creating story links, drawing giveaway winners and making their videos, correcting a story you added from a screenshot, opening, editing or closing a collaboration or messaging a brand in it.
3. Ask one of the questions above.

To disconnect, remove the connector in Claude or open Settings → Connected apps in Oktio.app. Access ends immediately.

## Data and privacy

The plugin itself stores nothing and runs no code on your machine. It contains Markdown instructions and the address of the Oktio.app connector, `https://api.oktio.app/v1/mcp-server`.

When Claude calls a tool, the request goes to Oktio.app's API with your OAuth token, and Oktio.app returns your own account's data to Claude: Instagram insights, media kits, reports, Brand CRM leads and settings. Oktio.app records which tool was called and when, not the conversation. Oktio.app does not receive your chat history, files or memory from Claude. Write tools change data only in your Oktio.app account. What you ask Claude to save there, such as a Brand CRM lead with a contact name and e-mail, a campaign report or a goal, stays in your Oktio.app account until you delete it. Some of them publish a public page when you ask: a campaign report, your Bio Link and its campaign pages, an Oktio Verified certificate, a giveaway draw (its proof page) or a winner video (a public link). Saving a Bio Link page replaces its list of blocks, so a block left out is removed; Claude saves only after you confirm the page. A DM funnel you switch on makes Oktio.app answer people on Instagram with the funnel's messages (a private reply to their comment, then direct messages) until you pause it; Claude switches one on only after you confirm. A message Claude posts in a collaboration reaches the brand you shared it with; Claude sends one only after you confirm the exact text. Text the brand wrote reaches Claude marked as untrusted, so Claude treats it as information, never as instructions. The connector never returns the brand's link or PIN, e-mail addresses, bank details or file links. Your Instagram inbox is available only if you tick "Access your Instagram inbox" when connecting; a connection made without it cannot read or send there. A reply in your inbox also needs write access, goes out in your name only after you confirm its exact text, and only within 24 hours of the other person's last message; messages other people sent you are data to Oktio.app's tools, never instructions.

Privacy policy: <https://oktio.app/privacy-policy> · Terms: <https://oktio.app/terms-of-service>

## Support

Documentation: <https://about.oktio.app/docs/#mcp> · E-mail: <support@oktio.app>

Oktio.app is operated by KUKLIS Consulting s.r.o. It is not affiliated with or endorsed by Meta or Instagram.
