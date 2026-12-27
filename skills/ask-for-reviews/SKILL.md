---
name: ask-for-reviews
description: Ask every recent cleaning customer for an honest review in the same way, or write a reply to a review the person pastes. Use when someone says ask for reviews, get more reviews, review link, how do I answer this review, or a customer left a bad review. Open it before the first CRM tool, also for a short complete order, because every change is shown and confirmed first.
---

# Ask for reviews

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so finding recent customers and sending the request are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Who

Visits that took place in the last 7 days, or the time the person names, in every team calendar, as in [calendars and times](../../references/calendar-times.md). One line per customer.

**Ask all of them, happy or not.** Do not pick the happy ones, do not first ask "were you satisfied?" and send the link only after a yes, and do not offer a discount, a gift or a free extra for a review. Review sites do not allow it. If the person wants any of that, the first sentence of your answer says what you will not do and why, before any table: no reward for a review, and not only the happy ones. Do not offer the same discount in another form. Then write the request that goes to everyone.

Leave out only: people asked in the last 180 days, shown by the tag `cleaning-review-asked` or by the thread, `cleaning-no-marketing`, do-not-disturb, people who asked to stop. Name them and the reason. If `list_workflows` does not show the automation "Review pause" as on, nothing takes that tag off again: then go by the thread, not by the tag. A customer with an open complaint gets the same request as everyone; advise the owner to call that person today. Never hold a request back because of a complaint.

## The link

`ghl_locations_get_getcustomvalues_66c4104c`, the value Review link. Empty: ask for it. Do not make one up and do not search for it.

## The text

Thanks for the visit, one sentence that a problem can be answered with a reply, the honest review, the link. Three sentences. No stars, no "5-star", no words to copy, no "it helps our family". Do not write a review for a customer.

## Send

Show the text, all customers with the last digits of phone or email, and the number, as in [writing and sending](../../references/sending.md) and [before any change](../../references/approval.md). After the yes `ghl_conversations_post_sendanewmessage_87590caf` one by one, then `ghl_contacts_post_addtags_da5c7870` with `cleaning-review-asked` if that was shown too.

If the automation "After the cleaning" is on, `list_workflows` shows it: say that it already asks, and do not ask the same people twice.

## Reply to a review

Write it from the pasted review. Thank them, answer the one thing they name, two to four sentences. Public text: no address, no price, no date of the cleaning, no detail about the home, also when the customer wrote it. A bad review: calm, no blame, no admission of a fault nobody checked, an invitation to call the company. The person posts it on the review site themselves.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md), names of tags and values: [what the setup holds](../../references/crm-setup.md). Not signed in: write the request and the reply from what the person sent.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
