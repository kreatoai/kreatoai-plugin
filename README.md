# Kreatoai: social media scheduler for Claude

Plan, schedule and publish your social media posts by asking Claude. [Kreatoai](https://kreatoai.com) connects Claude to your own accounts on **Instagram, TikTok, Facebook, LinkedIn, YouTube, Threads, Pinterest, Bluesky and Google Business**.

## What you can ask

- "Plan next week's posts for my bakery, show me everything, then schedule it."
- "Post this video as a Reel, a TikTok and a YouTube Short tomorrow at 6 pm."
- "Turn this article into posts for LinkedIn, Threads and Facebook."
- "Who is waiting for an answer on Instagram? Draft the replies."
- "How did my posts do this month compared with last month?"

## What the plugin contains

| Skill | What it does |
|---|---|
| `social-media-scheduler` | Publishes or schedules a post on one or several accounts, moves it, cancels it, explains a failure |
| `plan-content-week` | Builds a content calendar from your brand and your best posts, then schedules it once you approve |
| `repurpose-content` | Turns an article, a newsletter or a transcript into posts written for each network |
| `reply-to-comments-and-dms` | Finds who is waiting, drafts the replies, sends the ones you approve |
| `social-media-report` | Writes a clear report with a comparison to the previous period |

It also connects Claude to the Kreatoai server at `https://api.kreatoai.com/mcp/social`. The plugin contains only text files: no script, no hook, no package to install. When you ask Claude to post a file from your computer, Claude sends that one file to Kreatoai's storage with a `curl` command written in the `social-media-scheduler` skill. Nothing the server returns is ever run.

## Get started

1. Add the plugin, then connect Kreatoai from the plugin's page. In Claude Code:

   ```text
   /plugin install kreatoai --marketplace kreatoai/kreatoai-plugin
   ```

   Then run `/mcp` and choose kreatoai to sign in.
2. Sign in to Kreatoai, or create your account, and approve the access.
3. Ask Claude for your first post. If no social account is connected yet, Claude gives you a link to connect one.

Creating posts and sending replies need a Kreatoai plan or trial. See the [pricing page](https://kreatoai.com/en/pricing).

## Good to know

- Claude shows you the posts and the replies it wrote before they go out.
- Kreatoai publishes your own images and videos. It does not create any.
- Comments and messages work with Instagram and Facebook.

## Your data

When you use this plugin, Claude sends Kreatoai what each request needs: the text of your posts, the files you choose, and the replies you approve. Kreatoai returns your accounts, posts, statistics, comments and messages. Your social media passwords are never shared with Claude. You can remove the access at any time in Kreatoai, under Settings. Read the [privacy policy](https://kreatoai.com/en/privacy-policy).

## Help

[Documentation](https://kreatoai.com/developers/mcp) · [contact@kreatoai.com](mailto:contact@kreatoai.com)
