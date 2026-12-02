---
name: workflows
description: Build and measure JourneyKit automations, segments and emails, and answer questions about contacts, engagement and results from workspace data. Use when asked to create an automation, nudge, onboarding or win-back flow, segment or email, or how an automation or the audience is doing.
---

# Automations, segments and reporting

A **automation** is a trigger (an event, a contact property change, or a hand-over from another automation), then ordered steps, then a measurement (goal event within a window, optional holdout). A **segment** is a saved set of conditions over contact properties, events, activity, engagement level and other segments.

Everything goes through the JourneyKit MCP server. Each operation is its own tool, and its input schema is the contract; this file only names them.

For broadcasts, lists, lead magnets and imports, use the `campaigns` skill; for the email itself, the `emails` skill.

## Read the workspace first

Ground every proposal in what the workspace has:

- `events_names` and `event_definitions_list`: event names that really arrive. An automation on a never-sent event never fires.
- `contact_properties_list`: property keys, types and options.
- `segments_list`, `workflows_list`, `presets_list`: reuse before creating. A workflow with an `owner` belongs to a list (its confirmation or welcome email) or a lead magnet (a course), which manages it: don't delete it as a duplicate.

JourneyKit records some events itself, ready to use as triggers, goals and conditions: `email_opened`, `email_clicked`, `list_subscribed` (carries `listId`, `status` and `needsConfirmation`), `list_confirmed`, `list_unsubscribed`, `lead_magnet_claimed`, `lead_magnet_opened`. Once Stripe is connected (Settings → Integrations; `integrations_list` shows what each app sends under `receives`, and `connections_list` shows a connection's `inbound.lastReceivedAt`), Stripe's events are built in too: `stripe_payment_succeeded` and `stripe_payment_failed` (`amount` in the main unit, `currency`, `description` or `reason`), `stripe_checkout_completed` (`amount`, `currency`, `mode`), `stripe_subscription_started` (`plan`, `status`, `trialEndsAt`, `amount`, `currency`, `interval`), `stripe_trial_will_end` (`plan`, `trialEndsAt`) and `stripe_subscription_canceled` (`plan`, `reason`). Use them for trial-ending, failed-payment and win-back automations, with `where` on their properties (`where: { "plan": "Pro" }`), and the contact fields `plan`, `subscription_status` and `stripe_customer_id` Stripe keeps up to date in segments. Prefer them to custom billing events when the workspace has Stripe connected.

To start only on some events, give the event trigger a `where`: property values the event must have, compared as text. "Someone joins the Newsletter" is `{ "type": "event", "eventName": "list_subscribed", "where": { "listId": "<list id>" } }`, "claims this lead magnet" is `where: { "leadMagnetId": "…" }`, a custom event can filter on its own properties (`where: { "plan": "pro" }`). Prefer this to a first `switch` step on the same value: the dashboard shows it as "Someone joins Newsletter" and no run starts for other lists.

When a request depends on an event nobody tracks yet, say so and offer to add tracking (the `onboard` skill) before building on it.

## Build

1. **Propose** in plain words: trigger, audience, steps with timings, copy, goal event and window, holdout, and how often one contact may enter (`reentry`: `once`, `sequential` or `parallel`). Default to a 10% holdout when the user wants to know whether it works, and a goal event that is the behaviour the automation is for. The audience is a `check` as the first step, usually `in` a saved segment.
2. **Segment**, if the audience is reusable: `segments_preview` to show how many contacts match, then `segments_create`.
3. **Email email**, for email steps: `presets_list` for one that fits, else write one with the `emails` skill: start from a template (`email_templates_list`) or blocks (`email_blocks_list`), rewrite the copy, and pass it to `presets_create` as `blocks`. The server applies the workspace's branding. Offer `presets_send_test`, which sends a real email to the signed-in member, so ask first.
4. **Automation**: `workflows_create` with `status: "paused"`. Without it an automation with steps goes **live** on creation.
5. **Check** it with `workflows_get` and walk the user through what will happen to whom.

Done when: the automation exists **paused**, matches the approved proposal, and every event, property, email and segment it references resolves.

### Step gotchas

- Waits are relative: `wait` takes a duration and `wait_until` a time of day. To reach "3 days before the trial ends", wait the trial length minus 3 days from `trial_started`.
- `wait_event` carries on when the event arrives, and on timeout it continues or exits per `onTimeout`. To email only contacts who didn't act, follow a `wait` with a `check` using `not_performed`.
- A run that reaches its goal stops, so a goal event ends the nudges on its own.
- A list's confirmation email is a normal automation made for that list (trigger `list_subscribed` with `where: { listId, needsConfirmation: "true" }`). Its email binds the email parameter `confirm_url` to `{ "kind": "confirm_link" }`, which builds the signed link from the trigger event's `listId`. Edit its copy freely, but keep that binding and keep the automation active.
- `confirm_subscription` (`listId`) records a confirmation without the link, for example after your app verifies an address. It does nothing for someone who unsubscribed.
- To create or update a record in another app (a CRM, a support tool), use an `http` step with a saved connection: `connections_list` gives each connection's `id`, address and the automations using it. The step takes `connectionId`, `method`, a `path` under the connection's address (with `{{email}}`-style placeholders, URL-encoded), `body` fields bound like email parameters, and `includeContact`. A connection's key is added by an owner or admin under Settings → Integrations (`connections_create`, an approval like any write); never ask the user to paste a key into the chat. `connections_test` sends a real request, so ask first. A plain `webhook` step (a URL, no key) still works for Zapier and Make.
- For a tool JourneyKit integrates with (Slack, HubSpot; `integrations_list` lists them with their actions), use an `integration` step instead: `{ "type": "integration", "connectionId", "action", "input" }`. `connections_list` gives the connection (its `provider` is the integration's); `integrations_list` gives each action's `key` and `fields`, and `input` holds one value per field: a `text` field is text with `{{name}}`, `{{email}}` or `{{properties.key}}`; a `binding` field is bound like an email parameter (`{ "kind": "contact", "path": "email" }`); a `choice` field takes a `value` from `integrations_choices` (for example a Slack channel's id from `{ connectionId, action: "post_message", field: "channel" }`). A save with a wrong or missing field is refused and names it. If the workspace has no connection for the tool, an owner or admin connects it under Settings → Integrations: `integrations_connect` returns a sign-in link for Slack to open in a browser where they are signed in to JourneyKit, and a key tool like HubSpot takes its key there (`connections_connect_key`); never ask for a key in the chat. A connection with `status: "needs_reauth"` has stopped working, and a workflow using it can't be turned on until it is reconnected.
- A required email parameter with no value fails the step. Bind each one to a contact field (`{ "kind": "contact", "path": "properties.firstName" }`), or give the parameter a `sample` and set `required: false`.

## Go live

These reach real people or can't be undone, so each needs the user's explicit word, naming the record, in the current conversation:

- `workflows_set_status` to `active`: matching contacts enter from that moment.
- `workflows_create` without `status: "paused"`.
- Any delete: automations, segments, emails, contacts, definitions.

`paused` stops new entries; runs in progress finish on their own.

## Measure and answer questions

- Overall: `metrics_catalog` (what exists), `metrics_summary`, `metrics_series` (with the previous period, optionally for one segment), `insights_list`.
- An automation: `workflows_analytics` (the full report: goal rate, lift, exit reasons, per-step breakdown, email delivery, opens, clicks and links), `workflows_funnel`, `workflows_timeseries`, `workflows_runs`, `workflows_run`, and `workflows_history` across all of them.
- A person: `contacts_list`, `contacts_get`, `workflows_nudges_for_contact`, `lists_for_contact`, `lead_magnets_for_contact`.
- Sent email: `email_sends` (all kinds, `kind: "workflow"` for automations), `email_history` (automation emails, skipped ones too), `email_message`.
- Engagement: the segment conditions `engagement` (`engaged`, `at_risk`, `inactive`, `new`) and `last_engaged`, with `segments_preview` for the count.

`workflows_analytics` follows runs started in the range, except its `email` part, which covers emails sent in the range.

Report numbers with their window and denominator ("312 of 1,040 new contacts in the last 30 days, 30%"). With a holdout, give nudged and control goal rates and the lift, and say when the sample is too small to call. Keep what the data shows apart from what you suggest doing about it.
