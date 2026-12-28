---
name: instagram-performance-review
description: Review how an Instagram account is performing using Oktio.app data. Use when the user asks how their Instagram is doing, wants a weekly or monthly recap, asks which posts or formats worked, why reach or engagement changed, when their followers are online or when they should post. Also for their growth goals, which hashtags work, how people react in comments, the profile scan and their Year Recap.
---

Review the account with the Oktio.app connector's tools. Use only numbers the tools return.

1. Call `get_account_overview` to see which account is connected, its plan and whether its data is fully loaded.
2. Call `get_analytics_kpis` with `windowDays` matching the period the user asked about (7, 30 or 90; use 30 when they did not say). The result includes the previous period, so report each KPI with its change. Name the period from `windowDays` in the result.
3. Call `get_posts` with `sort: "reach"` and the same `windowDays` to find the top posts. Look at what the top three share: format, topic, posting time.
4. Call `get_follower_growth` for the trend, and `get_stories_analytics` when the user posts stories. Stories the user added from a screenshot in Oktio.app are in `list_manual_stories`; if a number or date is wrong, `update_manual_story` corrects it after the user confirms the new values (only what is sent changes; saving rebuilds every campaign report that contains the story, published ones too, so brands see the change). `delete_manual_story` deletes one for good in two steps: call it without `confirm` (nothing changes; it answers a preview of what goes and a `confirmToken`), show the preview to the user, and call again with `confirm: true` and that `confirmToken` (valid 10 minutes, once) only after the user explicitly says yes; the preview lists every campaign report that contains the story: those reports are rebuilt without it, published ones too, so brands with the link see the new totals. Say that before you ask.
5. Go deeper with `get_insight_section` where it answers the user's question (`windowDays` 7, 30 or 90 for the first six):
   - `engagement_quality`: likes, comments, saves and shares as shares of all engagement, and the saves + shares quality score.
   - `format_breakdown`: reach and engagement rate per format (photo, video or reel, carousel).
   - `reels_performance`: reels views, reach and engagement, views per reach and the top 3 reels.
   - `content_patterns`: what the top 5 posts have in common (hour, weekday, format, caption length, hashtags).
   - `reach_quality`: reach from followers and from non-followers per post, and the most viral posts.
   - `discoverability`: how reach turns into profile visits and follows, and the posts that brought the most follows.
   - `followers_online`: when followers are online, per hour and weekday (pass the user's `timezone`).
   - `weather_correlation`: engagement of recent posts by the weather in the top audience city; `weather_context` is today's weather there.
   - `sponsored_posts`: posts marked as paid partnerships against the user's other posts.
   A section without data comes back empty with a reason; say so instead of guessing.
6. Call `get_smart_insights` for best posting times and recommendations.

**When the user asks for more than the review:**
- **Goals.** `get_goals` shows each target with the last 30 days' progress. `update_goal` sets one (`engagement_rate_30d` in percent, `avg_reach_30d`, `followers_growth_30d`): repeat the type and the number and call it after the user says yes.
- **Hashtags** (Oktio Pro). `get_hashtag_intelligence` covers the user's own posts of the last 90 days.
- **Reactions in comments** (Oktio Pro). `get_sentiment` shows the mood of the comments; `not_ready` means nothing was computed yet, so do not report the zeros. `refresh_sentiment` starts a new analysis in the background: call it when the user asks, then read `get_sentiment` after `etaSeconds`. Turning it on or changing its window is `update_account_preferences`.
- **Profile scan.** `get_profile_scan` is the short walk through their numbers over 90 days. A step with `available: false` has no value: give its reason, never zeros.
- **Year Recap.** `get_year_recap` is their year from their own posts. Say what the numbers are as the tool describes them (views are not people reached). `publish_year_recap` makes a public signed page that anyone with the link can see, and publishing again updates the same link: tell the user that and which slides it shows, and call it only after a yes. Taking it down is done in the app.

A tool that is not listed is not available on this account or connection: say so. Changes need the "Manage your account" permission the user chose when connecting.

Write the review in this order:

- **What changed**: the two or three KPIs that moved most against the previous period, with the numbers.
- **What worked**: the top posts and the pattern behind them. Link each post with its `permalink`.
- **What to do next**: two or three specific actions, each tied to a number from the data.

Keep it short. Do not paste raw JSON.

If a tool answers `upgrade_required`, that part is not in the user's plan; say so once and review the rest. If the overview shows the data is still loading or the user says numbers look out of date, offer `trigger_data_refresh` (it needs the write permission the user chose when connecting); new data takes a few minutes to arrive.

If a tool answers `reconnect_required`, Instagram is not connected or its sign-in is no longer valid. Do not retry; ask the user to sign in with Instagram again in the Oktio.app app, then repeat the call. If it answers `permission_missing`, the user declined or removed an Instagram permission (`missingScopes`; the blocked features are in `features`: analytics, comments, inbox, publish). Do not retry; tell the user which feature this blocks, and that they reconnect Instagram in the Oktio.app app and allow that permission. `get_account_overview` shows the state at any time (`instagram.missingScopes`, `instagram.features`).
