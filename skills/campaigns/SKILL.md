---
name: campaigns
description: Run JourneyKit email campaigns from the conversation. Use when asked to send a broadcast or announcement, start or send a newsletter, start a waitlist or mailing list, grow subscribers with a signup form or lead magnet, or import a contact list.
---

# Broadcasts, lists, lead magnets and imports

Everything goes through the JourneyKit MCP server. Each operation is its own tool, and its input schema is the contract; this file only names them.

- A **broadcast** is one email, sent once to a segment or to every contact with an address.
- A **list** is people who agreed to hear from the user: a newsletter, a waitlist, product updates. They're all the same thing; `preset` (`newsletter`, `waitlist`, `blank`) only prefills the wording of the emails made for it. Being a contact doesn't make someone a member. An **issue** is a broadcast with a `listId`.
- A **lead magnet** is something given away for an email address.

Automated sequences belong to the `workflows` skill, and writing the email itself to the `emails` skill.

## Advise as you go

Bring these up where they matter to the request; the user decides.

- **Permission.** Everyone on a list opted in. Never help with bought, rented or scraped addresses: they bring spam complaints and hurt the sending domain.
- **A reason to sign up.** A form says what people get and how often, not just "Enter your email". Suggest promoting the list where the audience already is, with a reason tied to what they just read or watched.
- **A lead magnet** is usually the most effective way to grow. Check an idea against five tests before building it: it solves a real problem the audience has now, it is related to what the user sells, people would almost pay for it, its name says exactly what it is ("The 10-Minute Meal Prep Checklist", not "The Magic Kitchen Blueprint"), and it is quick to use. What someone claims shows what interests them, so offer a follow-up automation per topic (`workflows` skill).
- **A repeatable newsletter.** Before the first issue, agree on a format: the same few named sections every time (a tip, a resource, an update) and a rhythm the user can keep, weekly to monthly. For later issues, look at the last one with `broadcasts_list` and `broadcasts_get`, keep its format, and ask what they collected since. To plan several ahead, look at `broadcasts_calendar`, then save each as a draft with `plannedFor`: it shows on the calendar and goes out only once it is scheduled.
- **Quality over size.** Judge a list by engagement and customers. Two hundred readers who care beat ten thousand who don't.

## Read the workspace first

`email_postal_address_get`, `email_domain_get`, `email_branding_get`, `workspace_settings_get`, `contacts_count`, `segments_list`, `lists_list`, `lead_magnets_list`. Write in the workspace's language; signup forms and public pages already use it.

Sending needs a postal address in the footer, so collect a missing one from the user and save it with `email_postal_address_set`. `broadcasts_send` refuses without it. Without a verified sending domain, email goes out from an address on JourneyKit's domain; mention that when it matters to the user, and use the `onboard` skill's sending step to set one up. Replies go to the owner's mailbox until `email_reply_to_set` names another.

## Broadcasts

1. Propose the audience, subject, preview text, copy, and the template or blocks to build it from (`email_templates_list`, `email_blocks_list`).
2. `broadcasts_create` saves a draft. Write the email as `blocks` with the `emails` skill: a template's or the library's blocks with the copy rewritten; the server applies the branding. Only `{{contact.<field>}}` variables work in a broadcast. Don't add UTM parameters to links yourself: JourneyKit adds them (`utm_campaign` is the broadcast's name, so give it a clear one) unless `email_tracking_get` says `tagLinks: false`.
3. Give each variable a value in `fallbacks`, such as `{ "contact.firstName": "there" }` for `Hi {{contact.firstName}}`.
4. `broadcasts_audience` for the count; pass the fields the variables read as `fields` (e.g. `firstName,plan`) and `missingFields` says how many recipients have no value. `broadcasts_send` refuses while a variable without a fallback would be empty for anyone, so add the fallback first. Offer `presets_send_test` with the `blocks` so the user can read it first; it emails the signed-in member. Suggest they open it on their phone and click every link; the dashboard editor also previews light and dark mode and checks for spam habits.
5. `broadcasts_send`, now or with `at`, only after the user approves that audience count in this conversation. `broadcasts_cancel` stops one that is scheduled or sending; `broadcasts_reschedule` moves one to another time. One that stays `sending` with an `error` is waiting for the email provider's sending limit and carries on by itself: don't duplicate it, that emails people twice.

Report with `broadcasts_get`, `broadcasts_messages` and `broadcasts_links`; `broadcasts_list` with `kind: "all"` lists broadcasts and every list's issues together.

Done when: the broadcast is a draft the user has reviewed, or it is sent or scheduled on their word, and you've stated the audience count.

## Lists

1. `lists_create` needs only a `name`; `preset` is optional, and `replyTo` is optional (empty means the workspace's reply address, `email_reply_to_get`). It always creates a **live** confirmation automation (the email with the confirm link, editable with `workflows_update`). `welcomeEmail: true` adds a second **live** automation that greets people once they confirm, so say so before passing it. `requireConfirmation: true` holds signups back until they click; leave it off for single opt-in, where they join at once and show as not confirmed until they click.
2. Add members: `lists_add_segment` for a segment, `lists_add_subscribers` by contact id, or `contacts_import` with `listId` for a file. These count as confirmed already and send no confirmation email. Only `addSubscribers` starts automations; the bulk routes start none (an import only with `startAutomations`). For someone who agreed in person, on paper or by phone, ask the user how, then pass `consent` (`method`: `in_person`, `paper`, `phone`, `email`, `other`; optional `note`) and, when the list's confirmation email is on, `sendConfirmation: true` (double opt-in). `contacts_create` does it in one call for a new person: `email`, `name`, `source`, `lists`, `consent` (required with `lists`) and `sendConfirmation` (default true); an existing person comes back as a conflict with `data.contactId`.
   For signups in a physical place (a front desk, a flyer), point the user to the list's or lead magnet's QR code on its Share tab: `lists_get` / `lead_magnets_get` return `qrUrl` (the public page with `?via=qr`, needs `public` on), `qrViews` and `qrSignups`; signups through it carry `via: "qr"` on their event, so a trigger or segment can single them out.
3. Collect signups: `lists_set_public` turns on the page at `publicUrl`, and `embedUrl` is an iframe form that works either way. The product's own form can instead post to `POST /api/subscribe` from its backend with an API key (`{ "list": slug, "email", "name"?, "sendConfirmation"? }`); there is no browser client. The form must say what people are signing up for, because the call records their consent. A form signup always creates the contact and sends the confirmation email; with `requireConfirmation` on, the person is `pending` and gets nothing until they click the link. A backend call with a key counts as the product vouching for the address, so the person joins at once with no confirmation email, unless it sends `sendConfirmation: true`, which makes the list's confirmation rule apply as on a JourneyKit form. Send it for every form where people type in an address.
4. Send an issue: `broadcasts_create` with `listId` (or `broadcasts_update` a draft with it: a draft can switch between contacts and a list until it is sent) (`segmentId` narrows it to part of the members, `subscribersOnly` keeps it off the public page, `confirmedOnly` skips people who never clicked), then the broadcast steps above. `broadcasts_set_subscribers_only` changes that after sending. A waitlist's launch announcement is an issue sent to the list.
5. Previous issues on the public page: `broadcasts_add_past_issue` adds one that was sent with another tool (`listId`, `subject`, `sentAt` in the past, `blocks`), for someone moving their newsletter over; nobody is emailed. `broadcasts_update_public_issue` corrects how a sent issue reads there (only the fields passed change); the email as sent stays on record, and `broadcasts_reset_public_issue` goes back to it. `broadcasts_delete` removes only drafts and issues added this way. All of it shows publicly at once when the list's page is on, so show the user the change first.

`requireConfirmation` can only be turned on while the confirmation automation is running: `lists_get` reports `confirmationReady`, and if it's false, activate the automation named in `confirmationWorkflowId` first. To confirm someone yourself, for example when the product verifies their email, use the automation step `confirm_subscription` (`listId`); it never undoes an opt-out. `lists_remove_unconfirmed` clears out signups who never confirmed and deletes a contact only when the signup was all there was to it; ask the user first.

Report with `lists_report`, `lists_subscribers` (`status: "pending"` for people waiting, `unconfirmed: true` for members who never clicked) and the broadcast reports for each issue.

Opt-outs are permanent from our side: nobody who unsubscribed can be added back by a member, an import or an automation; only they can return. `lists_remove_subscriber` is a member's removal, not an opt-out. `lists_archive` can't be undone and stops signups and sends, so it needs the user's word.

## Lead magnets

The `type` is fixed at creation:

| Type | Needs before it takes claims |
| --- | --- |
| `link` | `linkUrl` at creation |
| `page` | `lead_magnets_set_page` with `blocks`, written like an email (`emails` skill) |
| `file` | Its file, up to 25 MB: `lead_magnets_upload_url` with the `fileName`, then `curl -T <file> "<uploadUrl>"`, then `lead_magnets_attach_file` with the returned `pathname`. Without a shell, the user uploads it on the lead magnet's Overview tab |
| `course` | Nothing. Creating it also creates a **live** automation with three lesson emails, one a day, to edit with `workflows_update`; write the lessons with `presets_update` (`emails` skill) |
| `form` | Nothing. It starts with an optional name; set its questions with `lead_magnets_set_form` |

A `form` is for a quote request, an application, a survey or a contact form. `lead_magnets_set_form` takes every field in order (`key`, `label`, `type`, `required`, `placeholder`, `options` for a `select`) and replaces the earlier ones; the email address is always asked and isn't a field. A `key` names the contact property the answer fills when it is empty, so look at `contact_properties_list` first and reuse a fitting one; a new one is created. Keep it short: every question costs signups. `lead_magnets_claims` returns the `answers`.

Attach `listIds` (a claim that joins a list follows that list's confirmation rule) with `listConsent`: `included` says it plainly on the form, `checkbox` is an unticked box and the choice for EU audiences. Collect claims through `lead_magnets_set_public` (`publicUrl`), `embedUrl`, or the backend posting `{ "leadMagnet": slug, "email", "name"?, "lists"?, "answers"? }` to `POST /api/subscribe` with an API key, passing `lists: true` only when the box was ticked. Preview the delivery email with `lead_magnets_delivery_preview`, and report with `lead_magnets_get` and `lead_magnets_claims`.

`lead_magnets_archive` can't be undone, and it needs the user's word. To follow up, trigger an automation on `lead_magnet_claimed` or `lead_magnet_opened` with `where: { "leadMagnetId": "…" }`.

## Importing contacts

Only import people who agreed to hear from the user; ask where a list came from, and decline purchased or scraped ones. `contacts_import` takes up to 500 rows per call and is safe to repeat. Pass a row's original signup or created date as `firstSeenAt`, which also sets the contact's `created_at`; `created_at` in `properties` is ignored. For a large file, send the user to `/contacts/import`, which parses it in the browser. Import starts no automations and doesn't move `lastSeenAt`, unless `startAutomations: true`: then set fields count as changes, joining `listId` is published, and an optional `event` (e.g. `imported_from_shore`) is recorded per contact; pass the same `importId` on every batch. Check `contacts_import_preview` first and tell the user which automations would start and for how many contacts before turning it on. Mark opt-outs from the old tool with `unsubscribed: true`, so they stay off the list. Report the `failed` rows.

## Coupons

A coupon campaign (`coupons_create`: `name`, optional `key`, `source` `generated` with a `prefix` or `list` with codes uploaded by `coupons_import_codes`, `validDays` or `validUntil`, a `note` for whoever redeems it) gives each contact their own code. Put `{{coupon.<key>}}` (and `{{coupon.<key>.expires}}`) in an automation email, broadcast or issue, best in a `code` block; the code is handed out at send and repeated until used. `coupons_lookup` and `coupons_redeem` check and redeem a code; redeeming records `coupon_redeemed`, a good goal event for a win-back. Discounts on medical treatments can be restricted (in Germany, HWG §7): for a clinic, ask the user to confirm the offer is allowed before creating it.

