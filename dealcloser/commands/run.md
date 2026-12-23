---
description: "One messaging pass for campaigns your Claude writes: replies first, then check-ins and outreach. Your Claude writes each message in its own judgment; DealCloser only blocks what breaks its hard limits. Good as the whole prompt of a scheduled task."
argument-hint: "[max_messages] [campaign]"
---

Do my DealCloser messaging now. Use `list_due_messages`, answer replies first, then the due follow-ups and first DMs. Read each lead with `get_lead_brief`, write the message yourself for that person, and send it with `submit_message`. Finish with a short summary of what was sent and skipped.

Details from me: $ARGUMENTS
