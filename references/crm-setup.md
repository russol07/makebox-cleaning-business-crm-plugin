# What the cleaning setup holds

The cleaning template of MakeBox CRM uses these names. Another CRM can have other names or none: read what is there, use the closest one and say which. A missing field never stops the work; the fact then goes into the answer.

## Contact fields

`ghl_locations_get_getcustomfields_60f91da9` with `model: "contact"` gives ID, type and choices.

| Field | Holds |
|---|---|
| Home size (sq ft), Bedrooms, Bathrooms | numbers; half a bath is 0.5 |
| Cleaning type | Standard, Deep, Move-in / move-out, Office, After renovation |
| Frequency | One time, Weekly, Every 2 weeks, Every 4 weeks |
| Extras | from the owner's list |
| Pets at home | No, Yes |
| How we get in | Someone will be home, Arranged by phone |
| Usual team | the team's calendar |
| Price per visit | the agreed price |
| Last cleaning | a date |
| Preferred contact | Email, Text, Call |

To fill them: `ghl_contacts_put_updatecontact_2a40756a` with only `customFields` in `body`, each with `id` and `fieldValue`. A choice has to match letter by letter.

## Tags

`cleaning-new`, `cleaning-regular`, `cleaning-win-back`, `cleaning-no-access`, `cleaning-review-asked`, `cleaning-no-marketing`, `cleaning-booked`, `cleaning-stopped`, `cleaning-offered`.

- `cleaning-regular` keeps a regular customer from getting a confirmation for each visit and offers for one-time customers. It goes on before the visits are booked. Off with `ghl_contacts_delete_removetags_d721bf40` when they stop.
- `cleaning-review-asked` is on for 180 days after a review request. The automation "Review pause" takes it off.
- `cleaning-booked` (a visit is ahead), `cleaning-stopped` (visits paused or stopped) and `cleaning-offered` (regular visits were already offered) are set by the automations. Do not add or remove them by hand.
- `cleaning-no-marketing`: no offers and no review requests. Messages about a booked visit still go out.

Add a tag with `ghl_contacts_post_addtags_da5c7870`. A tag can start an automation: say so.

## Stages

New clients: New request, Details needed, Walkthrough booked, Quote sent, Booked, Cleaned, Lost. A deal moves here only when somebody or an automation moves it. Regular clients: Offered regular, Regular, Paused, Stopped.

`ghl_opportunities_get_getpipelines_5e945698` gives the IDs, `ghl_opportunities_get_searchopportunity_467c06fa` with `contactId` the deal of one customer. To move it: `ghl_opportunities_put_updateopportunity_0aaf7cd3` with `id` and in `body` only `pipelineStageId`, and `monetaryValue` if a price was agreed.

## Business values

`ghl_locations_get_getcustomvalues_66c4104c`: Company name, Request link, Review link, Change notice hours, Service area, Owner first name, Privacy link, Terms link, Cleaning price rules. The last one is internal: never put its text or its merge name in a message. In a new account the values are empty. An empty one leaves a hole in the messages, so all that the messages use are filled in before the first automation goes on.

## Calendars

In a new account the calendars can already be active, with sample hours. Active does not mean ready: ask the owner to confirm the hours and the team of each one before the first booking. Links to calendars differ in every account: read them from this CRM, never reuse one from somewhere else.

## Automations

New request, Quote follow-up, Cleaning booked, Visit reminder, After the cleaning, One time to regular, Win back, Could not get in, Review pause, Walkthrough booked, and helpers A to E. The helpers send nothing: they keep tags and stages right, so the others stop in time. They arrive switched off. `list_workflows` shows which ones run; `get_workflow_definition` shows the steps, if the location allows it. If it does not, say that you see only the names and the status.

You do not switch them on in these skills. The owner does it in the CRM, all helpers first, then the others one at a time, each after a test on themselves.

Four things the template cannot bring, to be done before that. Without them nothing shows an error, the step is just skipped or the message is not seen:

- **Business Email** in Settings, Business Profile. The letters "Tell the owner" about a new request, a walkthrough, an unanswered quote or no access go there. Empty: no letter.
- **Who gets the tasks:** in New request, Quote follow-up and Could not get in, open Add Task and choose a person in Assign to. Empty: no task.
- **All business values** above.
- **The company's own sending domain** in Settings, Email Services. Letters from the shared address can land in spam. Check the test letter there too.
