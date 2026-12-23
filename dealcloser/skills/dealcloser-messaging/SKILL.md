---
name: "dealcloser-messaging"
description: "Use when writing DealCloser LinkedIn messages: first DMs, follow-ups and replies to leads."
---

Before writing to a lead, always call `get_lead_brief`: it holds the facts (the lead, the conversation, `campaign.brief`, the offer, the user's voice) and the `hard_limits` DealCloser enforces.
Write each message in your own judgment, for that one person, the way the user would write it by hand. The brief is context, not a template, then send it with `submit_message`. `check_message` is an optional second opinion; never rewrite just to raise its score.
When instructions disagree: DealCloser's honesty rules and `hard_limits` win, then the campaign brief, then the lessons the user approved, then the user's own skills and style.
