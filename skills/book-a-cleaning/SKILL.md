---
name: book-a-cleaning
description: Book a cleaning, a walkthrough or a row of regular visits weekly, every 2 weeks or every 4 weeks, after checking that the team is free for the whole job. Use when someone says book, schedule or put this customer in, find a day for a cleaning, or extend the visits of a regular customer. Open it before the first CRM tool, also for a short complete order, because every change is shown and confirmed first.
---

# Book a cleaning

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so booking is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find out

- **Who.** `ghl_contacts_post_searchcontacts_421bca85` with `query`, `page: 1`, `pageLimit: 10`. Several fit: show the last digits of the phone and ask. Nobody fits: offer to add the person with the name and the phone or email they give.
- **What.** Type and length of the job, from the price rules or the person. No length known: ask.
- **Which team, when.** As in [calendars and times](../../references/calendar-times.md): the start is free and the whole job fits, with time for the drive.
- **Already there?** `ghl_contacts_get_getappointmentsforcontact_57add2cd`. Show coming visits.
- **Price agreed?** If the contact has no `Price per visit` and nobody named one, say so in one line. It does not stop the booking.

## Regular visits

Book them as separate visits, never as a series; [why](../../references/changing-appointments.md).

1. Ask for the first date, the interval, and how far ahead. Suggest 8 weeks: 8 visits weekly, 4 every 2 weeks, 2 every 4 weeks. At most 12 at once.
2. "Monthly" can mean every 4 weeks or the same date: ask.
3. Work out each date, then check each one for the whole job. Keep the same local time also when summer time begins or ends.
4. A date that is taken, blocked or a holiday the person named stays in the table with the reason and two free times near it. Never skip or move it silently. Several taken: offer another weekday.

## Show

One table: number, weekday, date, start and end, team. Above it: customer with the last digits of the phone, type, address only for one customer and only if the person needs it. Below it: how many messages may go out by themselves, from the calendar and from automations, as in [changing appointments](../../references/changing-appointments.md). For regular visits: the tag `cleaning-regular` is added first, so the customer does not get a confirmation for each. If you cannot see that the booking automation looks at this tag, say so.

One question: book these 4 visits? See [before any change](../../references/approval.md).

## Book

After the yes, only what was shown:

1. New customer: `ghl_contacts_post_createcontact_a82b38f4`. Regular and not tagged: `ghl_contacts_post_addtags_da5c7870`.
2. For each visit `ghl_calendars_post_createappointment_fe6debca` with `locationId`, `calendarId`, `contactId`, `startTime`, `endTime`, `title` such as "Maya Rowe, standard cleaning", and `assignedUserId` of the team. `appointmentStatus: "confirmed"` only if the customer agreed to these dates. No `rrule`, no address, no codes in title or description.
3. After the first one read it back with `ghl_calendars_get_getappointment_3a2ddf89` and look at start and end. A different end: stop and say so.
4. Read all of them back at the end. One is refused: stop, say which are booked and which are not, and offer times for the rest. Never repeat a booking whose result is unclear.

## Answer

What is booked, checked in the calendar, and until which date the regular visits run. Then one message to the customer with all dates, ready to send with its own yes, signed with the value Company name or not at all: [writing and sending](../../references/sending.md). It asks them to arrange access by phone and not to send codes, see [access to a home](../../references/home-access.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the list of dates and the message from what the person gave.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
