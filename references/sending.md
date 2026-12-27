# Writing and sending a message

## Before

- Read the thread: `ghl_conversations_get_searchconversations_4b1b2a69` with `contactId`, then `ghl_conversations_get_getmessagesbyconversationid_e1747e1b`. Answer what the customer asked.
- `ghl_contacts_get_getcontact_4470314e`: leave out people with `dnd: true`, with the channel active or permanent in `dndSettings`, or who asked to stop. An offer or a review request also leaves out the tag `cleaning-no-marketing`. Name each one and the reason.
- Channel: the one the customer uses. In the first days a new location often has email only, because business texting in the US needs a registered number. If a text is refused, offer the email.

## The text

The customer's language, two to five short sentences, one question at the end. Say who writes: the value Company name. Not read yet: read it. Empty: ask for it or leave the name out. Never the name of the location. Only facts from the thread, the CRM or the person you work for. Never say that the company is insured, licensed or bonded, that products are safe for children or pets, or that a stain will go, unless the owner wrote it. Use the customer's name, not "he" or "she", also in notes and in your answer: a name does not tell. No codes, see [access to a home](home-access.md).

## After the yes

As in [before any change](approval.md). One call per person, `ghl_conversations_post_sendanewmessage_87590caf` with in `body`:

- SMS: `type: "SMS"`, `contactId`, `message`, `status: "pending"`
- Email: `type: "Email"`, `contactId`, `subject`, `html`, `status: "pending"`

Between 8 pm and 9 am where the customer is, say that it is late and offer to send it in the morning. Read the thread once afterwards. `delivered` arrived; `sent` or `pending` is on its way; `failed` did not arrive. Never send again because a status is unclear.
