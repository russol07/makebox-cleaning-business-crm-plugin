---
name: answer-cleaning-requests
description: Read what cleaning customers wrote, show who waits, write the reply, and save what a customer said. Use when someone says new requests, who is waiting, a customer wrote back, draft my answer, save or note what they said, a customer asks for a cleaning or a price, or pastes a customer's message. Open it before any CRM tool, because customers send door and alarm codes, places of keys and times when nobody is home, and these are never saved, noted or repeated, even when the person asks.
---

# Answer cleaning requests

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading and answering your requests is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Save what a customer said

"Save it in a note" is also a request for a preview. Write it in your own words, never word for word: the wish, the day, rooms, pets, who arranges access. Leave out codes, places of keys and that nobody is home, and say that you left them out, [why](../../references/home-access.md). Show it and ask. After the yes save it as [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md) says.

## Who waits

`ghl_conversations_get_searchconversations_4b1b2a69` with `lastMessageDirection: "inbound"`, `status: "all"`, `sortBy: "last_message_date"`, `sort: "asc"`, `limit: 20`.

A request from the form often gets an automatic email, so it is not in that list. Read the open deals too, `ghl_opportunities_get_searchopportunity_467c06fa` with `status: "open"` and `pipelineStageId` matched to the stages New request and Details needed, see [what the setup holds](../../references/crm-setup.md). Look at the thread: an automatic email is not an answer. Leave out a deal where a person from the company wrote last. No such pipeline: say that form requests could be missing.

New requests first, then the oldest: name, what they want, how long they have waited. Leave out advertising. Only one waits: write the reply at once.

## What is known

Read the thread and the contact with `ghl_contacts_get_getcontact_4470314e`. For a price the owner's rules usually need: home size, bedrooms, bathrooms, type, how often, extras, the area of town, and a wished day. Look at [price rules](../../references/price-rules.md) and ask only for what the rules use and what is missing.

## The reply

- Everything is known: the price from the skill `quote-a-cleaning`.
- Something is missing: ask for it in one message, three questions at most. Size with rooms counts as one; do not join others with "and". What changes the price comes first, the area and the day can wait. No price "from" or "about".
- Outside the area, the value Service area, or work the company does not do: a kind no. Value empty: ask the owner, do not guess.
- They ask whether you do something the CRM does not say, such as apartments: never write "yes, we do". The text says you will confirm it; ask the owner under it.
- They ask for a date: only a time that passed the check in the skill `book-a-cleaning`, and as an offer, not as booked.
- They send a code or say where the key is: the reply asks them not to, and says that access is arranged by phone.
- A complaint, damage or an injury: no apology that admits a fault and no offer of money. Tell the owner first, and draft two calm sentences that say someone will call.

## Send

Show the full text, the customer with the last digits of the phone or the email, and the channel, as in [writing and sending](../../references/sending.md) and [before any change](../../references/approval.md). One question: send it? After the yes `ghl_conversations_post_sendanewmessage_87590caf` once.

Several drafts: number them, the person says which go out. Then offer, with its own yes: save the facts in the fields, and move the deal to "Details needed" or "Quote sent".

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the reply from the pasted message.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
