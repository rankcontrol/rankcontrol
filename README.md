# RankControl

RankControl (https://rctrl.com) is an SEO and AI-search platform. It plans articles for the questions your buyers ask, writes them in your brand's voice, publishes them as native posts on your own site, and tracks your Google rankings, AI citations and backlinks.

This plugin connects Claude to your RankControl workspace through RankControl's MCP server, and adds a skill for the `rankcontrol` command-line tool.

## Setup

Install the plugin, then sign in with your RankControl account when Claude asks. The server is `https://api.rctrl.com/mcp` and signs in with OAuth. You need a RankControl account (7-day free trial at https://rctrl.com).

## What the server's tools can do

Most tools read your workspace: rankings, AI citations, traffic, backlinks, content and reports.

Tools that act outside RankControl run as a dry run first and act only when called with `confirm: true`:

- **Send email.** `queue_outreach_email` sends a link-building email to a website owner from your own connected mailbox, within its daily limit. `contact_support` sends a message to the RankControl team. `invite_team_member` emails an invitation to join your workspace.
- **Publish.** `publish_content`, and `write_articles` when you ask it to publish, publish articles to your connected CMS (WordPress, Webflow, Shopify, Ghost and others). `push_repurpose_draft` sends a social post to your connected Postiz or Buffer channels. `install_webflow_custom_code` and `install_framer_embed` add RankControl's visit tracking to your site; on Framer this also publishes the site.
- **Delete, remove or hide.** `archive_content`, `delete_planned_title`, `remove_batch_title`, `remove_tracked_query`, `remove_competitor`, `remove_site_page`, `remove_brand_guideline`, `delete_brand_fact`, `hide_insight`, `mark_insight_done` and `dismiss_objection` never run from Claude. They send the workspace owner an approval link, and only the owner's click in the RankControl dashboard carries them out. An edit that would drop saved entries (topics, brand details, products, buyer profiles, a competitor's other names) waits for the owner the same way. `cancel_outreach_email` cancels an email that hasn't been sent yet.
- **Change access.** `invite_team_member`, `remove_team_member` and `revoke_team_invite` also wait for the owner's click.
- **Pay.** No tool can pay, buy, or change your plan or billing. Billing is managed only in the RankControl dashboard.

## Outreach and opt-outs

Outreach emails go from your own mailbox. The first email tells the recipient they can reply to opt out. Any reply stops the follow-ups, and a reply that says no blocks that person and their site from your mailbox. Anyone can ask RankControl to remove their address at https://rctrl.com/contact.

## Command line

The bundled skill also teaches Claude the `rankcontrol` CLI (`npm install -g rankcontrol`, then `rankcontrol login`), for terminals and scripts.

## Privacy and support

Privacy policy: https://rctrl.com/privacy. Docs: https://rctrl.com/docs/mcp. Support: help@rctrl.com.
