---
name: post-to-youtube
description: Upload an approved Short or video to YouTube through Welder with title, description, tags, thumbnail and visibility.
---

Start with `get_context` and find the YouTube account with `list_accounts`. Welder does not generate media; you or the host do. Get media IDs through the workflow in the get-started skill: a local path, chat attachment or remote URL is not a media ID.

Every YouTube post is one video. Photos, community posts and text alone are not possible.

- Video: MP4 or MOV, up to 500 MB. A vertical video of up to 3 minutes is published as a Short; anything else is a normal video. Tell the person which one it will be.
- Title: `title`, up to 100 characters. Say what the viewer gets; the first 50 to 60 characters matter most.
- Description: the caption, up to 5,000 characters. Put the main point and any link in the first two lines.
- Tags: `options.youtube.tags`, a few exact ones.

Settle visibility (`public`, `unlisted` or `private`) and, when it is not obvious, whether the video is made for kids (`made_for_kids`). Set `ai_generated` for realistic AI-made content.

Use the other options when the person wants them: `thumbnail_media_id` for an uploaded JPEG or PNG of up to 2 MB (YouTube allows custom thumbnails only on confirmed channels), `category_id`, `default_language`, `notify_subscribers`, `license`. For a later time use `schedule_at`. Use `publish_at` only when the person wants the video uploaded now and opened by YouTube itself later.

If the account has no channel, say so and offer to create one or to sign in with the Google account that owns it.

Show the post before it goes live: caption, account, options and time. An explicit request to post those exact details authorizes it; ask only about missing or conflicting details. Call `validate_post` with the exact payload and resolve blocking issues before `create_post`; warnings do not block. If `validate_post` returns `outcome: "save_only"`, say the post can be saved but not posted yet, and ask whether to save it. If `create_post` returns `state: "saved_not_posted"`, say it is saved in Welder and not posted.

Keep one stable, non-secret `idempotency_key` for the same post and reuse it after a timeout. If the payload changes, validate again and use a new key. Never create a new post to retry an unclear result: ask the person to check the account first.

Use `create_post`, then `get_post`, and report the actual status with the link when there is one. Queued, processing, scheduled and saved are not published. If no public link is returned, say so; never build one from an ID.

To send the same post to other networks as well, add their accounts as targets and adapt the text with `options.<network>.caption` when `create_post` accepts it.
