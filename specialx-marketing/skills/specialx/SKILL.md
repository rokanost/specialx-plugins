---
name: specialx
description: Use when the user wants to plan a marketing campaign or content calendar, post or schedule to Instagram, TikTok, YouTube, X, LinkedIn, Facebook or Threads, run Facebook or Instagram ad campaigns, build a website, app, landing page, quiz funnel or online store, see visitors and sales, or have a SpecialX agent do work on a schedule, through the SpecialX tools.
---

# Running marketing with SpecialX

SpecialX publishes to the user's social accounts, runs Facebook and Instagram ads, builds websites, apps and stores, reports visitors and sales, and runs agents that work on a schedule. Work spends the user's SpecialX credits. This connector does not generate images, video or audio: for posts and ads, use media the user uploads or already has in their library.

## The user's media and credits

`list_media` shows the user's photos and videos. To add a new file, call `get_upload_url`, upload it to the returned `upload_url`, and use its `public_url`. `get_credit_balance` shows the balance. If it is too low, say so plainly. Do not try to sell credits or plans.

## Posting to social media

`list_social_accounts` shows the accounts the user has connected (Instagram, Facebook, TikTok, YouTube, X, LinkedIn, Threads). To add one, call `connect_social_account` and give the user the returned link to approve. `post_to_social` publishes or schedules a post with media from `list_media` or `get_upload_url`; posts go out publicly under the user's name, so always show the caption, media and accounts and get a clear yes first. `list_social_posts` shows what was posted or scheduled, and `cancel_social_post` cancels a scheduled one.

## Facebook and Instagram ads

Check `meta_connection_status` first. If Meta is not connected, give the user its `connect_url` and call it again once they have approved. `deploy_meta_ads_plan` creates a campaign with one ad set per group and one ad per image or video, all paused; run it with `dryRun: true` first. `list_meta_campaigns`, `list_meta_adsets` and `get_meta_ad_preview` show what exists. `manage_meta_status` activates, pauses or deletes ads and `update_meta_budget` changes budgets: both change what the user's ad account spends, so confirm the exact campaign, budget in the account's currency and countries with the user before calling them. `app_analytics` and `get_variant_funnel` report visitors, conversions and revenue per campaign for the user's sites and stores.

## Websites, apps and quiz funnels

`create_app` makes a live app at `{subdomain}.specialx.app` right away: type `store`, `course`, `quiz` or `advertorial` starts from a ready template, and type `custom` makes an empty site for code. Confirm the name and subdomain first. To build or change a site by chatting, call `create_orb_thread` with clear instructions that name the app's `app_id` and url; a SpecialX agent writes the code and publishes it. Follow it with `get_orb_thread`, send changes with `send_orb_message`, and show the user the live url when it's done. `add_domain` puts an app on a domain the user already owns.

## Agents on a schedule

`create_orb_thread` starts a SpecialX agent for longer work. `set_schedule` makes it repeat (for example every Monday at 9:00 with a cron and the user's timezone) and `delete_schedule` stops that. `list_orb_threads` shows the user's agents and `cancel_orb_run` stops one that is running. Confirm the instructions and timing with the user before you schedule anything, because each run spends credits.

## Stores

`create_store` makes a live store at `{subdomain}.specialx.app` right away, so confirm the name and subdomain with the user first. `get_store_template` and `update_store_template` change its copy and colors, and `update_store_template` overwrites what visitors see. `get_store_dashboard_link` opens the store's admin. `list_stores` and `list_apps` show what the user already has.

## Stop and ask when

- The user wants new images, video, voiceovers or music made. This connector does not generate media; say so and offer to post or advertise media they already have.
- Activating ads or changing a budget: confirm the campaign, amount and countries first.
