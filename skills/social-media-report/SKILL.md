---
name: social-media-report
description: Report on how social media posts performed with Kreatoai, with views, likes, comments and shares, a comparison with the previous period, the best posts and what to do next. Use when the user asks for statistics, analytics, a weekly or monthly report, a client report, their best posts, or why their views went up or down.
---

# Report on social media results

The user's explicit instructions take priority over this skill. Write the report in the user's language.

## 1. Get the numbers

Call `get_analytics` for the period asked, or the last 30 days by default. Set `groupBy` to `day` for a week, `week` for a month and `month` for longer. For a client or a brand, filter with `accountId` or `workspaceId`.

`previousPeriod` is the same length of time just before: use it for every comparison.

## 2. Read them honestly

- `null` means the network does not give that number. Write "not available", never zero.
- `notMeasuredPlatforms` are published to but not measured. Name them so that nobody reads them as a failure.
- The figures cover posts made with Kreatoai only.
- Posts from the last two days are still growing. Leave them out of any conclusion.
- Views are not counted the same way everywhere. Compare a network with itself over time, rather than networks with each other.
- With fewer than five posts in a period, or when one post makes most of the views, say so before giving a percentage.
- Say what the numbers show, and mark any explanation as a hypothesis. They do not say why.

## 3. Write the report

Keep it to one page:

1. **The answer in two sentences:** better or worse than before, and what drove it.
2. **The totals:** views, likes, comments, shares, each with its change.
3. **By network:** posts, views, average views per post, change.
4. **The three best posts:** first line, network, views and link. Say what they have in common only if it is visible.
5. **What did not work:** one line, with the numbers.
6. **Next steps:** two or three actions, each tied to a number in the report.

For a client report, keep the same structure, leave out the tool's vocabulary, and do not mention other clients or workspaces.

## 4. Offer one follow-up

End with a single offer that follows from the results, such as planning next week around the format that worked. Do not schedule anything from this skill without approval.
