---
name: quote-a-cleaning
description: Work out the price of a cleaning step by step from the owner's own price rules, and write the quote for the customer. Use when someone asks how much for a home, office, deep, move-out or regular cleaning, gives square feet, rooms, extras or a frequency, or says make a quote. Also for a rough guess or a ballpark, because a price comes only from the owner's rules, never from the market.
---

# Quote a cleaning

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your price rules and saving the quote are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## The rules come first

Read the owner's rules as in [price rules](../../references/price-rules.md). No rules: do not name any number. Say what is missing, offer to set the rules up together with the skill `set-up-cleaning-company`, and write the customer a message with the open questions.

## Facts

Take size, bedrooms, bathrooms, type, frequency and extras from the person, the thread or the contact's fields. Two sources differ: ask. A fact that the rules use and nobody gave: ask, three questions at most in one list. Do not guess a size from the number of rooms.

## Work it out

In the order of the rules, every step on its own line with its number. Then the length of the visit, if the rules give hours. Then what is not in the price: tax, parking, whatever the owner's rules name.

A regular customer: the price of the first visit and of the later ones, and the interval. Do not add the visits up to a month unless the person asks: every 2 weeks is not twice a month in every month.

Show it in [the window](../../references/window.md) if this app can: `base` holds the lines for size and rooms, `types` the types with their multiplier, `extras` with prices, `frequency` with the percent taken off. Only what the rules hold; an extra or a frequency without a rule stays out. The window works out one order: base times type, plus extras, minus the frequency part, minimum, rounding to `roundTo`, or up to it with `roundUp: true`. `discountExtras` says whether the frequency part covers extras, `firstVisitFull: true` shows the first visit without it. Rules with another order, or a type with its own price list, do not fit: use a table. The number in the window and yours have to be the same.

Ask the owner to look at the number before a customer sees it when it is the first quote with these rules, or when a rule was given in this chat.

## The message to the customer

Short: what is included, the price per visit, what would change it, one question about the day. "The price is for the size and rooms you gave us" is honest; "final price" is not, unless the owner says so. No codes, see [access to a home](../../references/home-access.md).

## Save and send

Each with its own yes, as in [before any change](../../references/approval.md):

1. Send the message: [writing and sending](../../references/sending.md).
2. Save the facts and `Price per visit` in the contact with `ghl_contacts_put_updatecontact_2a40756a`, see [what the setup holds](../../references/crm-setup.md).
3. The deal: move it to "Quote sent" with the price as `monetaryValue`. No deal yet: `ghl_opportunities_post_createopportunity_fd51538f` with `pipelineId`, `pipelineStageId`, `locationId`, `contactId`, `name` and `status: "open"`.

1 can be asked together with 3 if both are shown. Say that the stage can start the follow-up messages.

A formal estimate with a number, to accept online, or an invoice: [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: work from the price rules the person pastes.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
