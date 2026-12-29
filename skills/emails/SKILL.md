---
name: emails
description: Write and design JourneyKit emails from ready-made templates and blocks. Use whenever the user asks to write, design, create, change or reuse an email, in whatever words (email, template, preset, newsletter, campaign, blast, drip), and it has to be worked out what that is in JourneyKit, or when asked what email templates or blocks there are.
---

# Writing an email

An email in JourneyKit is a list of **blocks**: JSON objects with a `type` (`heading`, `text`, `button`, `image`, `panel`, `columns`, `steps`, `table`, …) that say what something is, never how it looks. Emails, broadcasts, list issues and lead magnet pages all take the same `blocks`, the dashboard editor edits exactly those blocks, and the workspace's branding draws them when the email is sent. There is a library of designed templates (whole emails) and ready-made blocks to start from. A few `text` blocks are right for a personal note; for everything else, start from the library.

Everything goes through the JourneyKit MCP server. Each operation is its own tool, and its input schema is the contract; this file only names them.

## Work out what "email" means

JourneyKit has no record called an email. What to create depends on **who gets it and when**:

| The user wants | It is | Make it with |
| --- | --- | --- |
| Everyone, or a group, to get it once ("announce", "send an email to", "blast", "campaign") | A **broadcast** | `broadcasts_create` |
| The people who signed up to a list to get it ("this week's newsletter", "tell the waitlist") | An **issue**: a broadcast with a `listId` | `broadcasts_create` |
| Each person to get it when they do something, or some time after ("welcome email", "when their trial ends", "drip", "follow-up") | An **email** sent by an **automation** | `presets_create`, then the `workflows` skill |
| An email to keep and reuse, with no sending yet ("make me a template", "save this design") | An **email** | `presets_create` |
| A design to start from ("what templates do you have") | A library **template**, read-only | `email_templates_list` |
| To change the confirmation or welcome email of a list, or a course lesson | The **email** in that list's or course's automation | `workflows_get` for its `presetId`, then `presets_update` |
| To change the email that delivers a lead magnet | Two plain-text fields, no `blocks` | `lead_magnets_update` (`deliverySubject`, `deliveryMessage`) |
| Content people read after claiming a lead magnet | A `page` **lead magnet** | `lead_magnets_set_page` |
| To see an email that already went out | A sent message | `email_sends` (every email, whatever sent it: automations, broadcasts and issues, lead magnet deliveries; filter by `kind`), `email_message` for an automation email's body (`messageId`); `email_history` also lists automation emails skipped before sending |

- **"Template" is ambiguous.** Users mostly mean a saved email of their own: a preset. Check `presets_list` (each preset's `usedBy` says which workflow sends it, and the list or course that workflow was made for) before the library when they say "our" or "my" template, or name one.
- **"Newsletter"** is the list, or one issue of it. "Start a newsletter" creates a list (`campaigns` skill); "write the newsletter" creates an issue, so check `lists_list`.
- **An email sends nothing by itself.** When the user expects people to receive it, say what will send it and offer to set that up. A broadcast doesn't use emails: to send one as a broadcast, copy the `blocks` from `presets_get`.
- **Changing something existing** comes first: look in `presets_list`, `broadcasts_list` (with the `listId` for issues) and the automations for an email the request could mean.
- If who gets it and when are still unclear, ask that one question in the user's words ("Is this going out once, or to each person when something happens?"), not "email or broadcast?". With no one to ask, make an email: it reaches nobody.

Say which one you chose when you propose the email.

## Pick a starting point

Templates and blocks come in the workspace's language (`workspace_settings_get`; German is formal, "Sie"), with the same design in every language. Write your own copy in that language too.

1. `email_templates_list`, with a `query` (one or two words: "trial", "newsletter", "sale") or a `category`. Read `description`: it says when each one is sent. Prefer a template when one matches the job, even loosely. The categories `local`, `coaching` and `clubs-and-b2b` are written for a kind of business (a gym, a salon, a course, a club); their designs fit others too. Templates are long on purpose: leave out the sections the user has nothing true to put in.
2. `email_templates_get` for the one that fits. It returns its `blocks` and `fallbacks`, ready to pass to a preset.
3. Nothing fits, or a section is missing: `email_blocks_list` without filters for the names, then with `ids` (or a `group`) for the `blocks` of the ones you need. Its `reference` lists every block type and its fields, for blocks written by hand.

Text fields take a string with a little Markdown (`**bold**`, `*italic*`, `[label](https://…)`, a newline for a line break) or spans. A minimal email:

```json
[
  { "type": "heading", "level": 1, "text": "Welcome, {{contact.firstName}}" },
  { "type": "text", "text": "Here is how to start. Questions? [Read the guide](https://example.com/guide)." },
  { "type": "button", "label": "Open the app", "href": "https://app.example.com" }
]
```

If the user is choosing, offer two or three templates by name with one line each.

## Write it well

Propose copy that does these four things, in order:

1. **Gets attention in the inbox.** A specific, honest subject of 10 to 40 characters with the key words first, and a preview text of 30 to 90 characters that gives another reason to open instead of repeating it. No clickbait, capitals, "FREE!!!" or fake "Re:". The dashboard's checks use the same lengths. JourneyKit has no A/B test; don't offer one.
2. **Earns interest.** Open with a strong statement, a question the reader relates to, a surprising observation, a problem they know, or a short true story. No generic introduction. Write like one person talking to another, in everyday words and short paragraphs: "We've just launched something new", not "We are pleased to announce".
3. **Delivers the value** the subject promised. Use pictures, quotes, lists, columns and panels where they help someone skimming on a phone. Every part earns its place.
4. **Asks for one thing.** One clear call to action that follows from the email. With nothing to click, invite a reply (when replies reach the user) or point to something worth reading. A P.S. is optional, for repeating the ask or adding a related tip.

## Make it theirs

The template's structure and styles are the design; its words and pictures are samples.

- Rewrite every sample sentence, heading, table row, quote, price, code and name for the user's product. Ship no sample copy and invent no facts, numbers or customer quotes: take them from the user or the product, or cut that block.
- Keep the block types and options (`tone`, `size`, `level`, `variant`, `fullWidth`) of what you keep. Delete, repeat or reorder whole blocks freely.
- Replace `https://example.com` links with real ones.
- Variables say where their value comes from (see "Variables" below). A lead magnet page has none: it isn't sent to anyone. Links and other details that are the same for everyone are written out, not variables.
- Images under `/api/assets/placeholder-…` are stand-ins, also in a panel's `photo` (the picture its colour fades into). Use a public image URL from the user's product, make a branded image (below), or remove the image. If one stays for the user to replace in the editor, say so.
- For a banner, a sale, a customer quote, a milestone number or an event, `images_create` draws a picture in the workspace's branding (colour, font, corners, logo) from a `layout` (`headline`, `offer`, `quote`, `stat`, `event`) and a few lines of text, and returns an image `block` to put in `blocks`. `images_layouts` lists the layouts and which text fields each uses. Use the user's real words: no invented discounts, dates, numbers or quotes. Repeat what matters (the code, the date) in a text block too, since many inboxes hide pictures at first. Keep the block's `graphic` (what the picture was made from) when you pass the blocks back, so the picture can be made again with the same texts; to change a picture, call `images_create` with that `graphic` changed. An image block with a `graphic` and a stand-in picture is one still to be drawn: JourneyKit draws it in the workspace's branding when the email is created, so leave it as it is or change the `graphic`'s texts. An image block the user cropped in the editor has a `crop` (the uncropped picture and the part kept); keep it when you pass the blocks back, and leave it out when you change the picture.
- Leave out the logo, footer, postal address, unsubscribe link and "Sent via" line. They are added to every email.
- Blocks have no colours or fonts; the branding supplies them. Don't put HTML in text: it is shown as written.

## Save it

Pass the result as `blocks`:

| For | Tool |
| --- | --- |
| An email (automation emails, course lessons) | `presets_create`, `presets_update` |
| A broadcast or a list issue | `broadcasts_create`, `broadcasts_update` |
| A new email that starts from an existing one ("like last week's", "a copy of the welcome email") | `presets_duplicate` or `broadcasts_duplicate`, then the update tool on the copy |
| Presets sorted into folders, or given other names | `presets_rename`: a slash in the name is the folder (`Onboarding/Welcome`) |
| A `page` lead magnet | `lead_magnets_set_page` |

## Variables

The same in every email:

- `{{contact.firstName}}`: a field of the contact it goes to. `firstName`, `name`, `email`, `externalId`, or a custom field by its key (`{{contact.plan}}`; `contact_properties_list` lists them). Works in presets, broadcasts and issues.
- `{{event.orderId}}`: a property of the event that started the automation. Only in a preset, sent by a workflow that starts on an event.
- `{{run.order.total}}`: something an earlier step of the automation saved, here with `saveAs: "order"` (see the `workflows` skill). Only in a preset, sent by a workflow with a step that saves it.
- `{{confirm_url}}`: built in, for a list's confirmation email only.

Give a variable a fallback in `fallbacks`, by its name without braces, e.g. `{ "contact.firstName": "there" }`. A variable with no value and no fallback is left empty. A broadcast refuses to send while that would happen for anyone (`broadcasts_audience` with `fields` counts them), and a workflow refuses to turn on while one of its emails uses a variable it can't fill. `{{firstName}}` without `contact.`, `event.` or `run.` is refused.

`templateId` on the create tools uses a template untouched, sample copy included (for a broadcast or an issue, `{{event.…}}` variables become sample text; for a page, all of them do; the workspace's name goes in). Use it only when the user wants to edit the copy in the dashboard themselves, and say the sample copy is still in it.

## Change an existing email

`presets_get`, `broadcasts_get` or `lead_magnets_page` returns the email's `blocks`, including ones made in the dashboard. Change what was asked, keep the rest, and send the whole email back: updates replace it, so include the name, subject, preview text and fallbacks as they were. If `blocks` is null, the email can't be read; point the user at the dashboard editor instead of overwriting it.

A block that isn't right is refused with the block and the field (`blocks[2].items[0].title: …`); fix that one and send again.

## Check it

`presets_send_test` takes the `blocks` and emails them to the signed-in member, variables filled from `values`, their fallbacks or sample values. It sends a real email, so ask first.

Done when: the email is saved, reads as the user's own with no sample copy left, every variable can be filled where it is sent, and you've told the user which template or blocks it uses and which images are still stand-ins.

A `rating` block with an empty `href` sends clicks to JourneyKit's thank-you page, and every click is recorded as `email_rated` and the contact's `last_rating`. Prefer an empty `href` for ratings followed up by an automation (the `workflows` skill), so only happy contacts are sent on to a public review.

A `choices` block is a one-click poll: give it a `question` and its answers' labels, and leave out `href`, so JourneyKit records each answer (`email_answered`, the contact's `last_answer`) and reports the results. An answer with an `href` goes there and isn't counted as an answer.
