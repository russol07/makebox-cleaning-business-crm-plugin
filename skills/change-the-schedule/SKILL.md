---
name: change-the-schedule
description: Move or cancel a cleaning, pause a regular customer, or hand visits to another team when a cleaner is sick or away. Use when someone says reschedule, cancel, skip this week, pause, swap teams, someone called in sick, find a substitute, mark visits as done, or what is on the schedule for a day or a week. Open it before the first CRM tool, also for a short complete order, because every change is shown and confirmed first.
---

# Change the schedule

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading and changing the schedule are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Show the schedule

Active team calendars for the day or week, as in [calendars and times](../../references/calendar-times.md): time, customer, team, status. No addresses in a list of several customers. Name overlaps and visits without a team. To mark past visits as done: [changing appointments](../../references/changing-appointments.md).

## Find the right visit

By customer: `ghl_contacts_post_searchcontacts_421bca85`, then `ghl_contacts_get_getappointmentsforcontact_57add2cd`. More than one coming visit: show them and ask which one. For a regular customer always ask or say plainly: only this visit, or all later ones too. Then read it with `ghl_calendars_get_getappointment_3a2ddf89`.

## Move or cancel

1. **Move:** the new time has to fit the whole job for the same team. No time given: offer three. The other regular visits stay where they are.
2. **Cancel:** the visit gets the status cancelled and stays in the history. Offer a new time once.
3. **Pause:** list every coming visit in the pause and cancel that list after one yes. Show with it that the deal moves to Paused, see [what the setup holds](../../references/crm-setup.md). Ask when to start again. A reminder with `ghl_contacts_post_createtask_7a13d5a7` says only "Ask about restarting" and the date, never that they are away.
4. **Stop for good:** the same with all coming visits. In the same preview: the deal moves to Stopped first, then the tag `cleaning-regular` comes off with `ghl_contacts_delete_removetags_d721bf40`. Without that stage the customer could get a win-back email; no such stage: offer `cleaning-no-marketing`.

Name a cancellation fee only by the owner's rule.

## A cleaner is away

1. All visits of that team for the time away, with length. Say the number.
2. For each, in this order: another team that is free for the whole job at the same time; the same team on the next day that works; ask the customer. Two visits must not go to the same free team at once: count a visit you have just placed.
3. Show one plan: visit, now, after, does the customer have to agree. Tell customers who asked for their usual team.
4. A new time is not moved before the customer agreed, unless the person says that they did.

Do not write why the cleaner is away, also not in messages; "a change in our team" is enough.

## Do

Follow [changing appointments](../../references/changing-appointments.md) and [before any change](../../references/approval.md). One call at a time with `ghl_calendars_put_updateappointment_b570d3c9`:

- new time: `startTime` and `endTime`, with `calendarId`, `title`, `assignedUserId` and `appointmentStatus` as you read them
- other team: `calendarId` and `assignedUserId` of that team, with the times, `title` and `appointmentStatus` as you read them
- cancel: only `appointmentStatus: "cancelled"`

Never `address`, never `rrule`. Read each back. If the team did not change after the update, say so, leave the visit as it is and give the person the change to make by hand; do not cancel and book anew without a new yes.

## Answer

What changed, old next to new, and what is still open. Then the messages to customers, each ready to send with its own yes: [writing and sending](../../references/sending.md). A message to the team names time and customer; no codes, see [access to a home](../../references/home-access.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: plan it from the schedule the person pastes.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
