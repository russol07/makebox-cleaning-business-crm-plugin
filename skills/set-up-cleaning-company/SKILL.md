---
name: set-up-cleaning-company
description: Set up or check the CRM of a cleaning company, with teams and calendars, price rules, fields, tags, links and which automations are on. Use when someone says set up my cleaning business, what is still missing, save or change my price list, add a team, or is my CRM ready to start. Open it before the first CRM tool, also for a short complete order, because every change is shown and confirmed first.
---

# Set up the cleaning company

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so checking and setting up your CRM is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Look first

Read, one or two calls at a time, and compare with [what the setup holds](../../references/crm-setup.md):

1. `get_location_summary`: name and time zone.
2. `ghl_calendars_get_getcalendars_8039c35a`: which team calendars are active, their hours and members. Active is not ready: a new account has sample hours. Until the owner confirms hours and teams, the answer to "can we book?" is "not yet".
3. `ghl_locations_get_getcustomvalues_66c4104c`: price rules, company name, links.
4. `ghl_locations_get_getcustomfields_60f91da9`, `ghl_locations_get_gettags_296aa530`, `ghl_opportunities_get_getpipelines_5e945698`.
5. `list_workflows`: what is switched on.

Answer with one short list: ready, missing, and the one step to do next. First what the first customer needs, in this order: time zone and hours, one team, price rules, request form, a test on themselves, then automations. Ask three questions at most.

## Price rules

This is the part only the owner can give. Ask for their price list as they have it, also as a photo or old message. Put it in the order of [price rules](../../references/price-rules.md), mark every gap "not given", never a usual price.

Then test it: three homes from their own memory, small, middle and large. Work each out step by step and ask whether the number is right. If not, find the rule that is wrong. Do not bend the sum.

When they agree, show the full text and ask to save it. After the yes `ghl_locations_put_updatecustomvalue_c0d1f56b` with `id`, the present `name` and the new `value`, or `ghl_locations_post_createcustomvalue_b8d9df49` if there is none. Read the values again and compare the text to the last line: a long text could have been cut. Keep the old text in the chat.

## What you can add here

After a yes, each as in [before any change](../../references/approval.md):

- business values such as company name, review link and hours for changes: the same two tools
- tags: `ghl_locations_post_createtag_d47f9d4b`
- fields that hold a number, a date, money or text: `ghl_locations_post_createcustomfield_39b17a1a` with `name`, `dataType` `NUMERICAL`, `DATE`, `MONETORY` (spelled like this) or `TEXT`, and `model: "contact"`. Check first that no field holds the same fact.

## What the owner does by hand

Say where, with exact names or texts to enter:

- calendars, team members, hours and lengths: Settings, Calendars
- fields with a list of choices: Settings, Custom Fields; the tools have no place for the choices
- stages, the request form and the page
- before any automation: Business Email, a person in each Add Task, all business values, an own sending domain, see [automations](../../references/crm-setup.md). A gap gives no error
- switching automations on: Automation, helpers first, then one at a time after a test. First the ones about a request, a booking, the reminder and access. Offers to past customers last, and not before an import of old contacts is finished

Business texting in the US needs a registered number, which takes time. Email works from the first day. Money for texts, calls and AI minutes is separate; the account shows it.

Do not create a field, tag or note for door codes, alarm codes or keys, see [access to a home](../../references/home-access.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the price rules, the list of fields and the texts, ready to enter by hand.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
