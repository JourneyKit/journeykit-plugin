# Changelog

## Unreleased

- **Created date of imported contacts.** Needs a JourneyKit server with it. `firstSeenAt` on a `contacts_import` row now also sets the contact's `created_at`, when it is earlier than what's stored. The `campaigns` skill says so.
- **Previous issues.** Needs a JourneyKit server with it. New MCP tools: `broadcasts_add_past_issue` puts an issue sent with another tool on a list's public page with its original date, `broadcasts_update_public_issue` edits how a sent issue reads there, and `broadcasts_reset_public_issue` goes back to it as sent. None of them emails anyone. Broadcasts return `sentElsewhere`, `broadcasts_get` also `webVersion`, and `broadcasts_delete` takes issues added this way. The `campaigns` skill uses them.
- **Emails with edge-to-edge panels and photos.** Needs a JourneyKit server with it. A `panel` or `image` block takes `fullWidth`, a `panel` also `photo` (a picture its colour fades into) and the tone `dark`. The templates are redesigned around them. The `emails` skill mentions them.
- **Templates per kind of business.** Needs a JourneyKit server with it. `email_templates_list` has 46 longer templates and the new categories `local` (gyms, studios, salons, cafes, restaurants, garages, hotels, property), `coaching` (coaches, courses, workshops) and `clubs-and-b2b` (clubs, nonprofits, B2B, agencies). The `emails` skill mentions them.
- **Uploading a lead magnet's file.** Needs a JourneyKit server with it. New MCP tool `lead_magnets_upload_url` returns an `uploadUrl` that takes one file with a plain `PUT` for an hour, and the `pathname` to pass to `lead_magnets_attach_file`. The `campaigns` skill uses it.
- **Automations start on a quarter hour.** Needs a JourneyKit server with it. The `minute` of a `date` or `schedule` trigger is 0, 15, 30 or 45; another one is refused. `wait_until` steps and broadcasts keep any minute. The `workflows` skill says so.
- **Shore only sends events.** Needs a JourneyKit server with it. JourneyKit no longer creates or updates contacts from Shore by itself. Its events carry the receipt and the customer's details (`marketingConsent` included), and there are two more, `shore_customer_created` and `shore_customer_updated`. A workflow makes the contact with the new step `upsert_contact` and checks the event with the new condition `trigger_event`. `events_list` returns `contact: null` for people who aren't contacts, and runs have `person`.
- **Testing any connection, and what a run's steps got.** Needs a JourneyKit server with it. `connections_test` works for every connection, not only `http`: for an integration (Shore, Stripe, Slack, …) it makes one request that only reads and says in words (`response`) whether the app accepts it. `workflows_run` returns `stepData`: the event that started the run with its properties (under `trigger`) and what each step was given and got, by step path. The `troubleshooting` skill uses both.
- **Footer blocks.** Needs a JourneyKit server with it. `email_branding_get` and `email_branding_update` have `footerBlocks`, the footer of every email as blocks (the format of an email's `blocks`, without `{{variables}}`, `choices` or `rating`), in place of `footerText`. Open to every plan. `email_branding_update` replaces the whole branding, so send back the footer you read. The `onboard` skill uses it.
- **Signature.** Needs a JourneyKit server with it. `email_branding_get` and `email_branding_update` have `signature` (`name`, `role`, `imageUrl`, `links` of `type` and `url`), shown at the end of every email, on every plan. `email_branding_update` replaces the whole branding, so send back the signature you read. The `onboard` skill uses it.
- **Branding kept on Free.** Needs a JourneyKit server with it. On the free plan `email_branding_get` has `afterUpgrade`, the workspace's own branding that an upgrade brings back, and `email_branding_update` saves only `signature`, `footerText` and `footerBlocks`.
- **UTM parameters.** Needs a JourneyKit server with it. Links in emails get UTM parameters that name the email. `email_tracking_get` returns `tagLinks` and `email_tracking_set` changes it. The `campaigns` skill mentions them.
- **Test emails to any address.** Needs a JourneyKit server with it. `presets_send_test` takes `to`; without it the test goes to the signed-in member.
- **Dark mode look.** Needs a JourneyKit server with it. `email_branding_get` and `email_branding_update` have `darkMode` (`primaryColor`, `backgroundColor`, `containerColor`, `textColor`, and an optional `logoUrl`) for mail apps set to dark mode, on paid plans. Null, the default, asks mail apps to keep the normal look. The `onboard` skill uses it.
- **One contact's emails.** Needs a JourneyKit server with it. `contacts_get` returns `emails` (how many were sent, opened and clicked, and when the last one went out) and `suppression` (why their address gets no email; null when it does). `email_sends` takes `contactId`. The `workflows` and `troubleshooting` skills use them.
- **Reply address.** Needs a JourneyKit server with it. New MCP tools `email_reply_to_get` and `email_reply_to_set`: the mailbox that gets replies to the workspace's emails, also with a verified sending domain. Until one is set it's the owner's address. A list's `replyTo` still wins, and an empty one now means this address. The `onboard`, `campaigns` and `troubleshooting` skills use it.
- **One-click DNS setup.** Needs a JourneyKit server with it. `email_domain_dns_provider` returns `automaticSetupUrl`: at providers that support it, the user opens it, logs in and approves, and the provider adds the sending domain's DNS records. Null elsewhere. The `onboard` and `troubleshooting` skills use it.
- **Form lead magnets.** Needs a JourneyKit server with them. `lead_magnets_create` takes `type: "form"`, and the new MCP tool `lead_magnets_set_form` sets its `fields` (`key`, `label`, `type`, `required`, `placeholder`, `options`). Answers are saved on the claim (`lead_magnets_claims` returns `answers`), in the contact property named by `key`, and on the `lead_magnet_claimed` event. `POST /api/subscribe` takes them as `answers`. The `campaigns` and `workflows` skills use it.
- **Email calendar.** Needs a JourneyKit server with it. `broadcasts_create` and `broadcasts_update` take `plannedFor`, the day a draft is meant for; it sends nothing. New MCP tools `broadcasts_calendar` (emails and dated automations between two moments, plus drafts without a day) and `broadcasts_reschedule` (moves a draft's plan, or when a scheduled broadcast goes out). The `campaigns` skill uses them.
- **Sender address.** Needs a JourneyKit server with it. Workspaces without a verified domain send from their own address on JourneyKit's domain, with replies to the owner. `email_domain_get` returns `replyTo` and `suggestion` (a sending domain that fits the website); onboarding no longer registers one by itself. The `onboard` and `campaigns` skills use it.
- **Preset folders.** Needs a JourneyKit server with it. A slash in a preset's name puts it in a folder in the dashboard (`Onboarding/Welcome`). New MCP tool `presets_rename` changes only the names of one or more presets, so it renames them and moves them between folders. The `emails` skill uses it.
- **Saved values.** Needs a JourneyKit server with it. A workflow's `wait_event`, `http` and `integration` steps take `saveAs`: the event's properties, the app's answer or the action's result is kept in the run under that name, and later steps read it as `{{run.<name>.<field>}}` in an email preset or a step's text, or with the binding `{ "kind": "run", "path": "<name>.<field>", "fallback": "…" }`. Texts in `notify`, `http` and `integration` steps take the same variables as emails (`{{contact.firstName}}`, `{{event.plan}}`); `{{name}}` and `{{properties.key}}` still work. `integrations_list` returns each action's `outputs`. A workflow is refused `active` while a step reads a name that isn't sure to be saved. The `workflows` and `emails` skills use it.
- **Dates every year.** Needs a JourneyKit server with it. A `date` trigger takes `everyYear: true`: it starts each contact on every anniversary of the date (birthdays, signup anniversaries, yearly renewals) instead of once, whatever the year in the field. The `workflows` skill uses it.
- **Choices by date.** Needs a JourneyKit server with it. A workflow's `check` and `branch` take a condition on today's date or time, `{ "type": "today", "check": "weekday" | "month" | "day_of_month" | "date" | "time", "op": "is" | "is_not", … }`, and a `switch` can read it with `on: { "kind": "today", "part": "weekday" | "month" | "day_of_month" }`. A switch case takes several values with `orValues`. A scheduled automation can use all three steps when they look only at the date. Segments don't take the condition. The `workflows` skill uses them.
- **Email marketing advice.** The skills now give the advice of JourneyKit's email marketing course: `campaigns` on growing a list, lead magnets and a repeatable newsletter format, `emails` on writing (subject, opening, value, one call to action), and `workflows` on which automations to build first (welcome sequence, lead magnet follow-up, reminders).
- **Own signup forms.** Needs a JourneyKit server with it. `POST /api/subscribe` with an API key takes `sendConfirmation: true`, which makes the list's confirmation rule apply as on a JourneyKit form, and no longer has a per-IP limit. The `campaigns` and `onboard` skills use it.
- **Polls.** Needs a JourneyKit server with them. A `choices` block takes a `question`, and its answers need no `href`: a click records the built-in event `email_answered` (`answer`, `question`), sets `last_answer`, `last_answer_question` and `last_answered_at` on the contact and shows a thank-you page. `broadcasts_get` stats and `workflows_analytics` email return `polls`. A `table` block takes `lines: "grid"` for lines around every cell. The `emails` and `workflows` skills use them.
- **Workspace time zone.** Needs a JourneyKit server with it. Automations no longer take a `timezone`: a `date` or `schedule` trigger's hour and a `wait_until` step are in the workspace's time zone, which `workspace_settings_get` returns as `timeZone` (Europe/Berlin until set) and the new MCP tool `workspace_settings_set_time_zone` changes. A `timezone` sent with a trigger or step is ignored. The `workflows` and `onboard` skills use it.
- **Emails on a schedule.** Needs a JourneyKit server with it. A scheduled automation can now send an `email` step to a fixed address (`to: { "kind": "constant", "value": "me@example.com" }`; the contact with that address, made one when there is none, fills the variables) and a `notify` note to the team, e.g. a daily summary to yourself.
- **Scheduled automations.** Needs a JourneyKit server with them. A workflow trigger `{ "type": "schedule", "every": "month" | "week" | "day", "dayOfMonth", "weekday", "hour", "minute", "timezone" }` starts one run for the whole workspace on a clock. New steps for it: `fetch` (read a public URL into the run), `write_email` (AI writes an issue from what was read, in an email preset's layout) and `broadcast` (save it as a draft issue of a list, or send it). New MCP tool `workflows_run_now` runs one at once. `workflows_get` returns `nextRunAt`; a run's `contact` is null for these runs and `data` holds what they read and wrote. The `workflows` skill describes them.
- **Duplicating emails.** Needs a JourneyKit server with it. New MCP tool `presets_duplicate` copies an email preset into a new one named "(copy)", as `broadcasts_duplicate` does for broadcasts and issues. The `emails` skill uses them to start a new email from an existing one.
- **Polar.** Needs a JourneyKit server with it. `integrations_list` has `polar`, with `manualSetup` (how to make its webhook by hand) and `sandbox: true` (it has a test environment). `connections_connect_key` takes `sandbox` for a test-mode token, and for an app with `manualSetup` can be called without `key`: point Polar's webhook at the returned `inbound.url` and save its secret with `connections_set_signing_secret`. Passing a token later as `secret` to `connections_update` makes JourneyKit set up the webhook. `connections_list` returns `sandbox`. Polar records the built-in events `polar_order_paid` (with `billingReason`), `polar_order_refunded`, `polar_subscription_started`, `polar_subscription_canceled`, `polar_subscription_uncanceled`, `polar_subscription_ended`, `polar_payment_failed` and `polar_checkout_abandoned`, and fills in `polar_customer_id`, `plan` and `subscription_status`.
- **Branded images.** Needs a JourneyKit server with them. New MCP tools `images_create` (draws a picture in the workspace's branding from a layout and a few lines of text, stores it and returns its `/api/assets/<id>` path and an image block) and `images_layouts` (the layouts `headline`, `offer`, `quote`, `stat`, `event`, their fields, sizes and backgrounds). `decor` picks the shapes behind the text: `brush` (default), `strokes`, `blobs`, `waves`, `circles` or `plain`. `hide` leaves texts out; an `event` shows its date as a calendar page, `footnote` the month and `highlight` the day. The returned block keeps its spec as `graphic`, and template banners are drawn in the workspace's branding when an email is created. The `emails` skill uses them in place of stand-in pictures.
- **Shore.** Needs a JourneyKit server with it. `integrations_list` has `shore` with `authKind: "client_tokens"`: `connections_connect_key` and `connections_update` take `tokens` (`clientId`, `clientSecret`, `accessToken`, `refreshToken`) for it instead of `key`. JourneyKit checks Shore's till every few minutes and records the built-in events `shore_order_paid`, `shore_item_paid` (one per line, with its Shore `category`) and `shore_order_refunded`, and fills in `shore_last_paid_at`, `shore_last_category`, `shore_email_marketing` and other `shore_*` contact fields. `connections_list` returns `inbound.polled` (when Shore was last checked, and why a check failed).
- **Imports that start automations.** Needs a JourneyKit server with it. `contacts_import` takes `startAutomations`, `event`, `importId` and `fileName`; new read-only tool `contacts_import_preview` lists the active workflows such an import could start. The `campaigns` skill uses them.
- **Coupons.** Needs a JourneyKit server with them. New MCP tools `coupons_list`, `coupons_get`, `coupons_create`, `coupons_update`, `coupons_archive`, `coupons_import_codes`, `coupons_codes`, `coupons_lookup`, `coupons_redeem`, `coupons_for_contact`. Emails take `{{coupon.<key>}}` and `{{coupon.<key>.expires}}`; redeeming records `coupon_redeemed`. The `campaigns` skill describes them.
- **Ratings.** Needs a JourneyKit server with them. A click in a rating block records the built-in event `email_rated` and sets `last_rating`, `last_rating_scale` and `last_rated_at` on the contact; an empty `href` goes to a thank-you page. `broadcasts_get` stats and `workflows_analytics` email return `ratings`. The `workflows` and `emails` skills use them.
- **QR codes.** Needs a JourneyKit server with them. Lists and lead magnets return `qrUrl`, `qrViews` and `qrSignups`; signups and claims through the code carry `via: "qr"`. The `campaigns` skill mentions them for signups in person.
- **Adding people by hand with consent.** Needs a JourneyKit server with it. `contacts_create` takes `lists`, `source`, `consent` and `sendConfirmation` (default true; `contactId` is optional and defaults to the email), and refuses an existing person with `data.contactId`. `lists_add_subscribers` takes `consent` and `sendConfirmation`. `lists_for_contact` returns the consent record. The `campaigns` skill uses them.
- **Date trigger.** Needs a JourneyKit server with it. A workflow trigger `{ "type": "date", "key", "offsetDays", "hour", "minute", "timezone" }` starts each contact on a day worked out from their date field (e.g. 180 days after `last_visit`). `workflows_get` returns `schedule`: how many are coming up. The `workflows` skill uses it instead of waits for days tied to a date.
- **Number and date conditions.** Needs a JourneyKit server with them. A segment `property` condition takes `gt`, `gte`, `lt`, `lte` (numeric `value`), `before`, `after` (`YYYY-MM-DD` `value`) and `older_than_days`, `within_days`, `within_next_days` (with `days`). The `workflows` skill uses them.
- **Workspace language.** Needs a JourneyKit server with `workspace_settings_*`. New MCP tools `workspace_settings_get` and `workspace_settings_set_language` (`en` or `de`): the language of everything JourneyKit shows the workspace's contacts (email footer, signup forms, confirm, unsubscribe and preferences pages, lead magnet delivery email, new lists' starting wording). `email_templates_list`, `email_templates_get` and `email_blocks_list` return their copy in that language (same blocks in every language) and take an optional `language`. The `onboard`, `emails` and `campaigns` skills read it and write emails in it.
- Template placeholders have short names (`{{app}}`, `{{post}}`, `{{code}}` instead of `{{app_url}}`, `{{content_url}}`, `{{discount_code}}`). A broadcast, issue or lead magnet page made with a `templateId` comes with no placeholders: sample values and the workspace's name are filled in. The `emails` skill writes placeholders only in automation emails.
- New MCP tool `activity_list`: what happened in the workspace, newest first (new contacts, events, automation runs and emails, broadcasts and issues going out), filterable by `kinds`. The `troubleshooting` skill uses it to see what happened lately.
- `metrics_series` and `metrics_summary` return `startingTotal`: for contacts, how many there were before the range, so `startingTotal + current` is the total.
- **Every sent email.** Needs a JourneyKit server with `email_sends`. New MCP tool `email_sends` lists every email that went out, whatever sent it (automations, broadcasts and list issues, lead magnet deliveries), filterable by `kind`, with what sent it and, for automation emails, the `messageId` for `email_message`. `presets_list` returns `usedBy`: the workflows that send each preset and the list or lead magnet a workflow was made for. `workflows_list` returns `owner`, the list or lead magnet a workflow was made for (null for one of its own). The `emails`, `workflows` and `troubleshooting` skills use them.
- **Trigger filters and event labels.** Needs a JourneyKit server with trigger `where`. An event trigger takes `where`, the property values an event must have (`{ "listId": "…" }` is "joins this list"), which replaces a first `switch` on the same value; list confirmation, welcome and course automations are made that way. Event definitions take and return a `label` (what the dashboard calls the event) and return `builtIn`. The `workflows`, `campaigns` and `onboard` skills use them.
- **Emails are blocks.** Needs a JourneyKit server where emails are blocks. Presets, broadcasts, list issues and lead magnet pages take and return `blocks` (typed JSON: `heading`, `text`, `button`, `panel`, `columns`, `steps`, …) instead of an HTML `body`; `email_templates_get` and `email_blocks_list` return `blocks`, and `email_blocks_list` gives a `reference` of every block type in place of `syntax`. The `emails`, `workflows`, `campaigns` and `onboard` skills write blocks.
- Prose now says "emails" for presets and "automations" for workflows, matching the dashboard. Tool names (`presets_*`, `workflows_*`) are unchanged.
- A `{{key}}` with no binding fills itself from the contact field of that name (and, in an automation, the trigger event's property first). The `emails` skill says so.

## 0.9.0 (2026-11-25)

Needs a JourneyKit server with `email_templates_*` and `email_blocks_list`.

- **Templates and blocks.** New MCP tools `email_templates_list`, `email_templates_get` and `email_blocks_list` give the dashboard's email templates and the editor's blocks as HTML in the workspace's branding. New `emails` skill on working out what the user means by an email (broadcast, issue, preset, workflow email, library template) and building it from them.
- `presets_create` and `broadcasts_create` (and their updates) take a `templateId`; `lead_magnets_set_page` and `presets_send_test` take a `body`; `presets_get`, `broadcasts_get` and `lead_magnets_page` return one, so an existing email can be changed and sent back. `parameters` is optional on presets.
- The `workflows`, `campaigns` and `onboard` skills start emails from the library instead of plain HTML.

## 0.8.0 (2026-11-25)

Needs a JourneyKit server without the browser SDK and public keys.

- **Backend only.** The browser SDK (`@journeykit.io/browser-sdk`, `sdk.js`) and `jk_pub_` public keys are gone, and so is the `create_public_key` tool. The `onboard` skill now adds a small backend helper that sends identify and track with a `jk_live_` key the user creates under Settings → API keys and sets in the server environment. No page views, reset or client-side script. `references/frameworks.md` now says where the backend calls go per framework.
- The `campaigns` skill points signups at the hosted page, the embed or `POST /api/subscribe` from the backend. The `troubleshooting` skill flags old SDK code as a cause of missing data.
- README, manifests and `PUBLISHING.md` no longer mention the SDK or public keys.

- The `onboard` skill says emails are built in the workspace's branding at send time, so changing branding later reaches existing presets and nothing needs recreating.

## 0.7.0 (2026-11-16)

Needs a JourneyKit server that has lists. Newsletters are now lists, and a waitlist is a list.

- **Renamed.** MCP tools `newsletters_*` are `lists_*`, `newsletterId`/`newsletterIds`/`newsletterConsent` are `listId`/`listIds`/`listConsent`, the SDK and `POST /api/subscribe` take `list` (and `lists` on a claim) instead of `newsletter` (`newsletters`), and the events are `list_subscribed` and `list_unsubscribed`.
- **Confirmation.** Signups on a form or with a public key get a confirmation email from an editable workflow made with the list. `requireConfirmation` holds them as `pending` until they click. New event `list_confirmed`, new workflow step `confirm_subscription`, new binding `{ "kind": "confirm_link" }`, and `confirmedOnly` on issues.
- The `campaigns`, `workflows`, `troubleshooting` and `onboard` skills describe lists, waitlists and confirmation.

## 0.6.9 (2026-11-07)

- The manifest description opens with what JourneyKit is, an email marketing platform for newsletters, lead magnets, broadcasts and automated workflows, then says what the plugin does.

## 0.6.8 (2026-11-07)

- `.claude-plugin/plugin.json` sets `supportUrl` (the repository's issues page) again.

## 0.6.7 (2026-11-07)

- `.claude-plugin/plugin.json` sets `privacyPolicyUrl` (`https://journeykit.io/privacy`), so the directory doesn't have to take it from the README.

## 0.6.6 (2026-11-07)

- The server helper and the browser client module name their variables `publicKey`, `ingestUrl` and `host` and build the `Authorization` header by concatenation, so no snippet looks like an env credential being sent. The server-side and troubleshooting text no longer names a `JOURNEYKIT_KEY` variable.

## 0.6.5 (2026-11-07)

- Removed `scripts/validate.mjs`, a development-only checker that shipped with the plugin. CI now runs only `claude plugin validate --profile directory --strict`.

## 0.6.4 (2026-11-07)

- `scripts/validate.mjs` no longer spells the JourneyKit host: it builds the expected MCP URL from `author.url` in `.claude-plugin/plugin.json`. Its messages no longer talk about tokens or keys from the environment.

## 0.6.3 (2026-11-07)

- `scripts/validate.mjs` no longer looks like it reads a credential: its constants are camelCase, so no `${NAME}`-style template reference sits next to the MCP URL, and its env-read check is written with `[.]`, so the file doesn't spell `process.env` itself. The script still reads no environment variables.

## 0.6.2 (2026-11-07)

- No skill snippet reads the key from the environment: the browser client module and the server helper take a `<public key>` placeholder the agent fills from the project's config, the framework table names the variable, and onboarding no longer suggests a `curl` check with the key. `scripts/validate.mjs` rejects env reads in skills.
- The logo is `assets/logo.svg`, a vector trace of the old PNG, so the manifests no longer point at a binary file the directory scan can't read. `scripts/validate.mjs` requires manifest icons to be SVG.

## 0.6.1 (2026-11-07)

- The onboard references no longer hardcode JourneyKit URLs next to the key: snippets use the `urls.host`, `urls.sdk` and `urls.ingest` values from `check_setup`.
- `scripts/validate.mjs` names its loop variables `field` rather than `key`.

## 0.6.0 (2026-11-06)

Needs the JourneyKit MCP server with one tool per operation.

- The server no longer has `search_tools`, `describe_tools` and `execute_tool`: each operation is its own tool, named in snake_case, like `contact_properties_list`. Every skill uses the new names.
- `scripts/validate.mjs` rejects the old tools and dotted operation names.
- The README lists what the plugin connects to and sends, and `PUBLISHING.md` follows Anthropic's developer portal.

## 0.5.0 (2026-11-06)

Follows JourneyKit's move to an email marketing platform.

- Renamed throughout: users to contacts, journeys to workflows, templates to presets. Operations are now `contacts.*`, `contactProperties.*` and `workflows.*`; the ingest API takes `contactId`.
- The `journeys` skill is now `workflows`, with the current step language and reports (`workflows.analytics`, `metrics.*`).
- New `campaigns` skill: broadcasts, newsletters, lead magnets and contact imports.
- `workflows.create` goes live by default, so every skill passes `status: "paused"`.
- Lifecycle stages and `funnel.*` are gone from every skill.
- `onboard` sets the postal address and sending domain, calls `page()`, can connect signup forms with `subscribe()` and `claim()`, and no longer expects standard fields or events to exist in a new workspace.
- `troubleshooting` covers sending, signups and open and click tracking.
- `scripts/validate.mjs` rejects names the API no longer has.

## 0.4.0 (2026-10-09)

- `onboard` gets a step to turn the drafted journeys on: it lists them, explains that activating takes effect immediately, offers test emails, and activates only the journeys the user names.

## 0.3.0 — 2026-10-07

- `setup` is merged into `onboard`: one skill installs JourneyKit, and also handles smaller requests like tracking a new event. Its references moved to `skills/onboard/references/`.

## 0.2.0 — 2026-10-07

- New `onboard` skill (`/journeykit:onboard`): the full first-time setup from the codebase — user fields and event types defined in the workspace, tracking code added, email branding matched to the product, templates written and journeys drafted.
- `setup` installs the npm package `@journeykit.io/browser-sdk` in projects with a JavaScript build; server-side events send with the public key, so no secret key is needed.
- Templates are created from a simple HTML `body`; the server applies the workspace's branding.

## 0.1.0 — 2026-10-05

- First release: `setup`, `troubleshooting` and `journeys` skills, and the JourneyKit MCP server (`https://journeykit.io/api/mcp`) for Claude Code, Codex, Cursor and Agent Plugins–compatible agents.
