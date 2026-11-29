---
name: specialx
description: Use when the user wants to plan a marketing campaign or content calendar, create AI images, videos, voiceovers or sound effects, product photos, video ads, UGC-style ads, reels or thumbnails, animate a photo, post or schedule to Instagram, TikTok, YouTube or other social accounts, run Facebook or Instagram ad campaigns, build a website, app, quiz funnel or online store, run a saved workflow, or have a SpecialX agent do work on a schedule, through the SpecialX tools.
---

# Running marketing with SpecialX

SpecialX generates images, video and voiceovers with the latest AI models, posts to the user's social accounts, runs Facebook and Instagram ads, builds websites, apps and stores, runs saved workflows, and runs agents that work on a schedule. Work spends the user's SpecialX credits.

## Generating media

1. Pick a model only when the user cares. Otherwise use the tool's default. Call `list_models` to see the choices and their credit costs.
2. For video, call `quote_video` first and tell the user the credit cost before generating.
3. Call `generate_image`, `generate_video`, `generate_audio` (sound effects, voice changing) or `generate_speech` (text to speech; `list_voices` lists voices).
4. These return a `task_id`, not the media. Call `get_task` with it until the task is done. Images take seconds; video takes 1 to 5 minutes. Keep the user posted while you wait.
5. Show the result URLs exactly as `get_task` returns them. Never build or guess a URL.

To use the user's own photo as a reference, call `get_upload_url`, upload the file to the returned `upload_url`, then pass `public_url` to the generation tool.

## The user's library and credits

`list_generations` and `list_media` show past work. `get_credit_balance` shows the balance. If the balance is too low for a request, say so plainly and suggest a cheaper model or shorter clip. Do not try to sell credits or plans.

## Posting to social media

`list_social_accounts` shows the accounts the user has connected (Instagram, Facebook, TikTok, YouTube, X, LinkedIn, Threads). To add one, call `connect_social_account` and give the user the returned link to approve. `post_to_social` publishes or schedules a post with media from `get_task`; posts go out publicly under the user's name, so always show the caption, media and accounts and get a clear yes first. `list_social_posts` shows what was posted or scheduled, and `cancel_social_post` cancels a scheduled one.

## Workflows

`list_workflows` and `get_workflow` show saved multi-step canvases. `compose_workflow` builds a new one, for example a long video made of several clips. `run_workflow` starts a run and returns a `run_id`; call `get_workflow_run` until it finishes, because polling is what advances the run.

## Websites, apps and quiz funnels

`create_app` makes a live app at `{subdomain}.specialx.app` right away: type `store`, `course`, `quiz` or `advertorial` starts from a ready template, and type `custom` makes an empty site for code. Confirm the name and subdomain first. To build or change a site by chatting, call `create_orb_thread` with clear instructions that name the app's `app_id` and url; a SpecialX agent writes the code and publishes it. Follow it with `get_orb_thread`, send changes with `send_orb_message`, and show the user the live url when it's done. `add_domain` puts an app on a domain the user already owns.

## Agents on a schedule

`create_orb_thread` starts a SpecialX agent for longer work. `set_schedule` makes it repeat (for example every Monday at 9:00 with a cron and the user's timezone) and `delete_schedule` stops that. `list_orb_threads` shows the user's agents and `cancel_orb_run` stops one that is running. Confirm the instructions and timing with the user before you schedule anything, because each run spends credits.

## Stores

`create_store` makes a live store at `{subdomain}.specialx.app` right away, so confirm the name and subdomain with the user first. `get_store_template` and `update_store_template` change its copy and colors, and `update_store_template` overwrites what visitors see. `get_store_dashboard_link` opens the store's admin. `list_stores` and `list_apps` show what the user already has.

## Facebook and Instagram ads

Check `meta_connection_status` first. If Meta is not connected, give the user its `connect_url` and call it again once they have approved. `deploy_meta_ads_plan` creates a campaign with one ad set per group and one ad per image or video, all paused; run it with `dryRun: true` first. `list_meta_campaigns`, `list_meta_adsets` and `get_meta_ad_preview` show what exists. `manage_meta_status` activates, pauses or deletes ads and `update_meta_budget` changes budgets: both change what the user's ad account spends, so confirm the exact campaign, budget in the account's currency and countries with the user before calling them. `app_analytics` and `get_variant_funnel` report visitors, conversions and revenue per campaign for the user's sites and stores.

## Stop and ask when

- The request needs something these tools cannot do, such as making music or editing a video by hand. Say what SpecialX can do instead.
- A request would cost a lot of credits, such as several long videos. Give the cost first.
