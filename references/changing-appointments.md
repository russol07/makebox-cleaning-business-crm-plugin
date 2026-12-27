# Changing appointments

Follow [before any change](approval.md). One appointment at a time.

## Say before the yes

- **Messages to the customer.** `ghl_calendars_get_getnotifications_4ed30264` with `calendarId` and `isActive: true` lists what this calendar sends by itself. Rows with `receiverType: "contact"` go to the customer: name the channel and the moment, for example "the calendar emails Maya when it is booked". Take the rows whose `notificationType` fits the change: `booked`, `confirmation`, `reschedule` or `cancellation`. Show their `subject` and `body` if they are filled; if there is only a `templateId`, say that you have not seen the text.
- **Automations.** A new booking, a new time or a new status can also start workflows in GoHighLevel. You cannot see them from the appointment, so say it in one sentence.
- **A regular customer.** With the tag `cleaning-regular` the cleaning template sends no confirmation for each visit. In another setup every visit can send one: say how many messages may go out.
- **Quiet change.** If the person wants no automation, send `toNotify: false`. The documentation says only that automations do not run then. Do not promise that the calendar's own messages stop too.

## Words

Say the customer's name, not "he", "she" or "her", also in tables and in your own sentences, unless the person used the word. A message to a customer is signed with the value Company name from `ghl_locations_get_getcustomvalues_66c4104c`, not with the name of the location.

## Status

`new` is booked and not confirmed, `confirmed`, `showed` took place, `noshow` for a cleaning means that the team could not get in or nobody was there, `cancelled`, `invalid`. Show the plain words, not the codes. Do not set `completed` or `active`; what they do is not documented.

## Marking visits as done

GoHighLevel does not know by itself that a cleaning took place. Show the past visits that are still `new` or `confirmed` and ask which ones took place, which were called off and where the team could not get in. Never mark them by guess. After the yes set `showed`, `cancelled` or `noshow`, one by one. Say before: the automations "After the cleaning" and "Could not get in" start with it, so a customer can get a message about a visit from days ago. For old visits offer `toNotify: false`. Then nothing goes out, but the date in `Last cleaning` and the stage Cleaned are not set either: offer to set both in the same preview.

## What to send

What GoHighLevel does with a field you leave out is not documented. So read the appointment right before the change and compare all of it afterwards.

- **New time:** the new `startTime` and `endTime`, and `calendarId`, `title`, `assignedUserId` and `appointmentStatus` as you read them.
- **New status:** only `appointmentStatus`.
- Leave out `address`: sending it can turn the meeting place into a custom address. If the visit has a place or a video link, check that it is still there after the change.

Cancelling is a status, not a deletion: the appointment stays in the history. If they still want it deleted, go on with [more GoHighLevel tools](../skills/more-gohighlevel-tools/SKILL.md).

## Times

`startTime` and `endTime` are ISO dates with the offset of the location on that day, for example `2026-12-29T11:00:00-05:00`. Mind the change to summer time. The end is the start plus the length of the job, from the price rules or from the person, not the standard length of the calendar.

A time that is not free is not offered, see [calendars and times](calendar-times.md). Only if the person says plainly that they want to book over it, name what is in the way and, after the yes, send `ignoreFreeSlotValidation: true`.

## Regular visits

These skills book a regular customer as separate visits, not as a series, for three reasons from the HighLevel documentation: a custom series does not look whether the time is free, automations start only for its first visit, and a change through the customer's link moves the whole series.

A series can still be there from before. When `isRecurring` is true or there is a `masterEventId`, ask: only this visit or all of them? The event ID changes one visit, `masterEventId` the series. Never send `rrule`.

## Check

Read it back with `ghl_calendars_get_getappointment_3a2ddf89` and compare date, time and status with what was approved, and the title, team member and place with what was there before. Keep the old time in the chat. Going back is a new change with its own yes and does not take back a message that was sent.
