---
name: turn-one-time-into-regular
description: Find customers who had one cleaning and could become regular, or who have not booked for a while, and write each a personal offer. Use when someone says more regular customers, win back old customers, who has not booked again, offer weekly or every 2 weeks, or who stopped coming. Open it before the first CRM tool, also for a short complete order, because every change is shown and confirmed first.
---

# Turn one-time customers into regular ones

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so finding these customers and writing to them are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find them

1. The visits of the last 120 days, or the time the person names, in each team calendar, as in [calendars and times](../../references/calendar-times.md). Read them in parts of a month. Take visits that took place: `showed`, or in the past and not cancelled. The second kind is "not marked"; say how many.
2. Group by `contactId`. Keep people without a coming visit. For that read the next 90 days of the same calendars.
3. Two groups: **one cleaning** in this time, and **regular until lately**, two or more visits with a longer gap now than before.

People from before the period do not show up; say from which day you looked.

Leave out the tag `cleaning-no-marketing`, do-not-disturb, people who asked to stop, and anyone with an open complaint in the thread. Name how many and why. Read the thread of the ones you propose, at most 10 at a time, the newest cleaning first.

## Propose

A table: customer, last cleaning, type, what you would offer. The interval is a suggestion from what they told the company, such as pets or a large home, not from a guess about their life. If nothing speaks for one, let the customer choose.

A price only from the owner's rules, see [price rules](../../references/price-rules.md), with the frequency part if the rules have one. Any other discount is the owner's idea to have, not yours: do not suggest an amount.

## Write

One message per person, about their own cleaning, three to five short sentences: thanks, the offer to come regularly, one easy question such as "every 2 or every 4 weeks?". Exactly one question mark in the message. No false hurry, no "last spots", no invented praise from other customers. An email with an offer needs a way to say no: "If you'd rather not get offers, just reply no."

Somebody was not happy last time: no offer. Suggest a call from the owner.

## Send

Show every text with its customer and channel, and the number. One question. After the yes one after another as in [writing and sending](../../references/sending.md) and [before any change](../../references/approval.md), with `ghl_conversations_post_sendanewmessage_87590caf`. More than 10: a campaign in the CRM fits better; prepare the text and go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

If the automations "One time to regular" or "Win back" are on, `list_workflows` shows it: say that the same person could get two messages, and ask which way they want.

Answers no: offer to add `cleaning-no-marketing` with `ghl_contacts_post_addtags_da5c7870`. Answers yes: go on with the skill `book-a-cleaning`. Offer to move the deal to "Offered regular" or "Regular", see [what the setup holds](../../references/crm-setup.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: work with a pasted list of customers and dates.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
