# DealCloser for Claude

Run [DealCloser Autopilot](https://dealcloserautopilot.com) from Claude: your LinkedIn outreach campaigns, lead replies, the review queue, LinkedIn posts and comment-to-DM automations.

DealCloser finds and messages the right people on LinkedIn for you. This plugin lets Claude do that work with you: write and send your messages in your own voice, answer replies, book calls on your calendar, write and schedule posts, and tell you what is working.

## What you need

- A DealCloser Autopilot account (Basic is read-only; Pro lets Claude write and send messages).
- LinkedIn connected in DealCloser.

## Install

In Claude Code:

```
/plugin install dealcloser --marketplace JAHVIS-Ai/dealcloser-claude-plugin
```

In claude.ai or the Claude desktop app, add DealCloser from Connectors.

## Connect

The first time Claude uses DealCloser, click **Connect** and sign in with your DealCloser account, then click **Allow**. There is no key or link to copy. The connection shows in DealCloser under Settings > Claude, where you can remove it at any time.

The connector address is `https://mcp.dealcloserautopilot.com/mcp`.

## Safety

- DealCloser checks every message Claude writes against its hard limits (honesty, links, placeholders, length) and applies your daily limits, sending hours and opt-outs.
- Each campaign Claude writes for has its own approval setting. New ones start on "review every message": messages wait in your DealCloser review queue until you approve them. You can turn that off per campaign.
- `/dealcloser:run` does not ask about each message. It sends the messages that are due, except in campaigns that hold them for your review. Use `/dealcloser:draft` to keep every message for review.
- For other changes, such as starting a campaign or scheduling a post, the plugin tells Claude to get your OK first. Claude follows that as an instruction; DealCloser does not enforce it.

## Commands

- `/dealcloser:setup`: Checks the connection, write access, which campaigns your Claude writes, approvals, time zone and limits, then proposes the scheduled tasks to create. Changes nothing without a yes.
- `/dealcloser:run`: One messaging pass for campaigns your Claude writes: replies first, then check-ins and outreach. Your Claude writes each message in its own judgment; DealCloser only blocks what breaks its hard limits. Good as the whole prompt of a scheduled task.
- `/dealcloser:draft`: Same as run, but every message waits in your DealCloser review queue.
- `/dealcloser:today`: Replies waiting, drafts to review, meetings, what is due today, limits left and anything broken. Read only.
- `/dealcloser:inbox`: Answers lead replies one by one in your voice, with your OK.
- `/dealcloser:review`: Walks the review queue: approve, edit or reject each draft.
- `/dealcloser:enrich`: Runs DealCloser's lead research on leads that have none yet, within the daily allowance. Sends nothing.
- `/dealcloser:new-campaign`: Builds a campaign from one of your offers: who to target, the Sales Navigator filters, the sequence and the messaging brief. After your OK it creates the campaign as a draft, imports the leads, and starts it only when you say go.
- `/dealcloser:pause`: Pauses a campaign: nothing goes out for it until you resume it.
- `/dealcloser:resume`: Resumes a paused campaign.
- `/dealcloser:snooze`: Stops messaging a lead until a date, then picks the conversation back up.
- `/dealcloser:opt-out`: Marks a lead do-not-contact. No goodbye message is sent.
- `/dealcloser:post`: Drafts a LinkedIn post in your voice, with an optional comment keyword that DMs a link, and schedules it after your OK.
- `/dealcloser:engage`: Shows who liked and commented on your posts, which comment-to-DM automations ran, and what is waiting for you. Sets up an automation after your OK.
- `/dealcloser:content`: Which LinkedIn posts get engagement and leads, and why. Read only.
- `/dealcloser:what-works`: Which openers, follow-ups and campaigns get replies, with the numbers. Read only.
- `/dealcloser:top-openers`: Your first messages that got the most replies, side by side. Read only.
- `/dealcloser:why-no-reply`: Why a campaign is not getting replies, and what to change. Read only.
- `/dealcloser:who-responds`: Which job levels, industries and steps respond most, campaign by campaign. Read only.
- `/dealcloser:inbox-review`: What worked and what did not in the messages and replies of a window you pick. Read only.
- `/dealcloser:learn`: Proposes lessons from what got replies and saves the ones you keep. Every writer follows them.
- `/dealcloser:replay`: Replays a conversation that went well or badly and proposes a lesson from it.
- `/dealcloser:lessons`: Lists, edits or retires the lessons every writer follows.
- `/dealcloser:test`: Starts an opener A/B test on a campaign after your OK.
- `/dealcloser:test-results`: Reads a running or finished test and says which version wins.
- `/dealcloser:weekly`: Campaigns, inbox and content for the week, and lessons or tests to approve by number.
- `/dealcloser:export-skill`: Writes one campaign's offer, audience, FAQs and tone as a Claude skill file you can keep or share. Optional: your Claude already reads all of this from DealCloser.

You can also ask in plain words, for example "Do my DealCloser messaging" or "What got replies this week?".

## Support

support@dealcloserautopilot.com. Privacy policy: https://dealcloserautopilot.com/privacy.html

Version 1.3.2.
