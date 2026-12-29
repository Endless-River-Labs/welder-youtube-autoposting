---
name: plan-youtube-posts
description: Plan YouTube posts with the user, schedule the approved ones up to 30 days ahead and cancel pending ones without duplicates.
---

Call `get_context`, `list_accounts` and `list_posts` before changing a schedule. A planning request produces a plan; it does not authorize posting. Ask about audience, content and frequency only where the person left them open. For a first post, suggest posting now and schedule when they ask for a time, so they see a live result first.

Every upload needs a finished video. Plan titles and thumbnails together with the dates.

For each approved post, turn the intended local time into an ISO-8601 timestamp with an offset, in the person's timezone and with daylight saving on that date. Clarify phrases such as 'tomorrow at 8' when the timezone or morning and evening are unclear. Welder accepts posts up to 30 days ahead.

Check the scheduled posts to avoid duplicates. Follow the post-to-youtube skill for media, options and validation, pass `schedule_at` in the approved `create_post` payload and use one stable `idempotency_key` per post. A saved post (`state: "saved_not_posted"`) is not scheduled: say so. If some items fail validation, say which can be scheduled and which need a change.

Confirm with `get_post` or `list_posts` and report each post's caption, account, local date, time and timezone, and actual state. A scheduled post is not live.

To stop a pending post, find its ID and call `cancel_post`. It affects only posts that have not started publishing and never removes a live one. To move a post, confirm the cancellation first, then validate and create the replacement with a new key.

A repeating routine uses the host's own scheduling feature, only when the person asks for it, and shows each post for approval unless they decided otherwise.
