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

## What Claude can do in your name

The Kreatoai server gives Claude tools that act on your connected accounts. These are all the ones that publish, send, change or delete something:

| Action | Tool | What happens | Can it be undone? |
|---|---|---|---|
| **Publish** | `create_post` | Publishes a post on the accounts you choose, now or at the time you set | A scheduled post can be cancelled. Once published, it can only be removed on the network itself |
| **Change** | `update_post` | Changes the text, files, options or time of a scheduled post | The previous version is not kept |
| **Cancel** | `cancel_post` | Cancels a scheduled post, which will not go out | No, the post has to be created again |
| **Send** | `reply_to_comment` | Publishes a public reply to a Facebook or Instagram comment, as your account | Not from Kreatoai |
| **Send** | `send_message` | Sends a private reply on Instagram or Messenger, as your account | No |
| **Hide** | `hide_comment` | Hides a comment on your Facebook or Instagram post, or shows it again | Yes |
| **Send automatically** | `create_comment_automation` | Sends your private message to each person who comments your keyword on Instagram, with a public reply if you want one. It is live as soon as it is created | It can be paused or deleted. Messages already sent stay sent |
| **Change** | `update_comment_automation` | Changes, pauses or resumes one of these automations | Yes, by changing it again |
| **Delete** | `delete_comment_automation` | Permanently deletes one of these automations and its message count | No |
| **Give access** | `request_connect_link` | Creates a link, valid for 30 minutes, to connect one more social account to your Kreatoai workspace. You open it and approve the access yourself, on the network's own page | Yes, disconnect the account in Kreatoai |
| **Upload** | `upload_media`, `create_upload_url` | Stores the image, video or PDF you chose in Kreatoai, to use it in a post | Not from Claude |

The other tools only read: your workspace, accounts, posts, statistics, comments, messages and automations.

No tool can pay or buy anything, change your plan, delete a published post, disconnect an account, or manage your team.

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
