---
name: weekly-cleaning-report
description: Give the owner of a cleaning company a short weekly report with visits done and cancelled, requests waiting, quotes without an answer, and regular customers whose visits run out. Use when someone says how was the week, weekly report, what needs my attention, or plan next week.
---

# Weekly cleaning report

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading the numbers of your week is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

This skill only reads.

## The week

No week named: the last full Monday to Sunday in the location's time zone, and the coming seven days. Say the dates.

## Read

1. **Visits.** Every active team calendar for the week and for the next 6 weeks, as in [calendars and times](../../references/calendar-times.md). Count: took place (`showed`), could not get in (`noshow`), cancelled, and not marked, which is in the past and still `new` or `confirmed`. Do not count "not marked" as done. If there are any, one of the three steps is to mark them with the skill `change-the-schedule`: review requests and the date of the last cleaning depend on it.
2. **Requests that wait.** `ghl_conversations_get_searchconversations_4b1b2a69` with `lastMessageDirection: "inbound"`, `status: "all"`, `limit: 20`. This is today, not the week. Add the open deals in New request and Details needed where only an automatic email went out, or the customer wrote last; they are not in that list.
3. **Quotes.** `ghl_opportunities_get_getpipelines_5e945698`, then `ghl_opportunities_get_searchopportunity_467c06fa` with `pipelineId`, `status: "open"`, `limit: 100`. Deals in "Quote sent": days since `lastStageChangeAt`, and the sum of `monetaryValue`. Deals with 0 count as "no price".
4. **Regular customers who run out.** Customers with two or more visits that took place in the last 6 weeks or the tag `cleaning-regular`, and none in the next 14 days. For the tag: `ghl_contacts_post_searchcontacts_421bca85` with `filters: [{"field": "tags", "operator": "eq", "value": "cleaning-regular"}]`, `page: 1`, `pageLimit: 100`. If the filter is refused, use only the visits and say so.

One source is refused or missing: write "no data" and the reason, and go on. No data is not zero.

## Write

First line: the one thing that needs the owner today. Then:

- **Last week:** visits done, cancelled, could not get in, not marked, for each team.
- **Waiting:** requests by name with the time they wait, then quotes older than 2 days.
- **Next week:** visits per team and day, days that are empty, overlaps.
- **Run out soon:** regular customers without a next visit.
- **Three steps:** at most, each with the skill that does it.

Money: only the value of open quotes, and "Price per visit" if the person asks for it. That is agreed work, not income. What was really paid: [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Compare with the week before only if the person asks; under 20 visits show both counts and no percentage. No reason for a change unless the data shows it. Do not rank or judge single cleaners.

No addresses, phones, codes or times when a home is empty, see [access to a home](../../references/home-access.md). Page of ten names at most per part; say how many more.

Field names: [tools](../../references/tools.md). Not signed in: make it from the schedule and list the person pastes.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
