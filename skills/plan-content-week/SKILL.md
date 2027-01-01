---
name: plan-content-week
description: Plan and schedule a week or a month of social media posts with Kreatoai, as a content calendar the user approves before anything is scheduled. Use when the user asks for a content plan, an editorial or content calendar, post ideas for the coming days, or to fill their social media schedule.
---

# Plan a week of posts

The user's explicit instructions take priority over this skill. Answer in the user's language.

## 1. Gather what is known

Call these together before asking anything:

- `get_workspace`: brand, tone of voice, topics
- `list_accounts`: the accounts and what each one requires
- `list_posts`: what is already scheduled, and what went out recently
- `get_analytics` with `sort: "views"`: what worked over the last 30 days

Then ask, in one message, only for what is missing: the goal of the week, anything to announce, how many posts, and the time zone. If the user wants you to decide, plan one post per weekday and say so.

With no connected account, still prepare the plan, and offer to connect the first network before scheduling.

## 2. Build the plan

- Start from what worked. Name the past post and its numbers when it guided an idea. With fewer than five measured posts, say there is not enough data to conclude.
- Mix the purposes over the week: teach something, show real work, answer a frequent question, present the offer. One direct promotion out of five posts at most, unless the user wants more.
- Leave the slots that already have a scheduled post on the same account.
- Give each idea a first line that makes sense on its own.
- Use only facts the user or their workspace gave. Never invent a price, a date, a result or a testimonial: leave a clear blank to fill.

Show the plan as a table:

| Day and time | Accounts | Idea and first line | File needed |
|---|---|---|---|

Kreatoai does not create images or videos. Say exactly which photo or video each post needs, in one line the user can act on.

## 3. Write and get approval

Once the user agrees with the plan, write every full text, with a version for each network where it should differ. Show them all at once and wait for approval. One approval covers every post shown.

## 4. Schedule

Create one post per row with `create_post`, each with its own `idempotencyKey` and `scheduledAt` with its offset.

- Text only, where the network allows it: schedule it directly.
- File needed and not there yet: `awaitMedia: true`. The post is on the calendar and goes out once the user has dropped the file. The link is valid for seven days: for later posts, tell the user to send the file before it expires.
- If one post is refused, carry on with the others and report it at the end.

## 5. Finish

Give one table: day, accounts, first line, and either "scheduled" or the link where the file is expected. Say how many posts are scheduled and how many wait for a file.
