---
name: workflows
description: Build and measure JourneyKit automations, segments and emails, and answer questions about contacts, engagement and results from workspace data. Use when asked to create an automation, nudge, onboarding or win-back flow, segment or email, or how an automation or the audience is doing.
---

# Automations, segments and reporting

A **automation** is a trigger (an event, a contact property change, a date, a hand-over from another automation, or a schedule), then ordered steps, then a measurement (goal event within a window, optional holdout). A **segment** is a saved set of conditions over contact properties, events, activity, engagement level and other segments.

Everything goes through the JourneyKit MCP server. Each operation is its own tool, and its input schema is the contract; this file only names them.

For broadcasts, lists, lead magnets and imports, use the `campaigns` skill; for the email itself, the `emails` skill.

## Read the workspace first

Ground every proposal in what the workspace has:

- `events_names` and `event_definitions_list`: event names that really arrive. An automation on a never-sent event never fires.
- `contact_properties_list`: property keys, types and options.
- `segments_list`, `workflows_list`, `presets_list`: reuse before creating. A workflow with an `owner` belongs to a list (its confirmation or welcome email) or a lead magnet (a course), which manages it: don't delete it as a duplicate.

JourneyKit records some events itself, ready to use as triggers, goals and conditions: `email_opened`, `email_clicked`, `list_subscribed` (carries `listId`, `status` and `needsConfirmation`), `list_confirmed`, `list_unsubscribed`, `lead_magnet_claimed` (with `type: "form"`, also the answers, each under its field's key: `{{event.company}}`, or `"company"` in a `where` or `switch`), `lead_magnet_opened`.

To start only on some events, give the event trigger a `where`: property values the event must have, compared as text. "Someone joins the Newsletter" is `{ "type": "event", "eventName": "list_subscribed", "where": { "listId": "<list id>" } }`, "claims this lead magnet" is `where: { "leadMagnetId": "…" }`, a custom event can filter on its own properties (`where: { "plan": "pro" }`). Prefer this to a first `switch` step on the same value: the dashboard shows it as "Someone joins Newsletter" and no run starts for other lists.

When a request depends on an event nobody tracks yet, say so and offer to add tracking (the `onboard` skill) before building on it.

## What to suggest

When the user asks what to automate, or has nothing yet, suggest these in order, and start with one:

1. **Welcome sequence**, for everybody, about three emails. At once: thanks, what was promised, what to expect and how often. Two days later: the most useful content, a practical tip, or the story behind the business. Two or three days after that: the offer, with one clear next step. For a list, trigger on `list_confirmed` when it requires confirmation, else on `list_subscribed`, with `where: { "listId": "…" }`. A list may already have a welcome automation (`owner` in `workflows_list`): extend that one, so nobody is welcomed twice.
2. **Lead magnet follow-up**, one per topic, on `lead_magnet_claimed` with its `leadMagnetId`. JourneyKit already delivers the resource, so start with a tip on using it a day or two later, then a true success story if the user has one, then an offer that fits the interest.
3. **Reminders** that follow what people did, such as product onboarding. Before each email, a `check` that the step is still not done, so finished steps are skipped, and at least a day between emails. Lead people to the product's value, not through a list of features.

Give something useful before asking for anything.

## Build

1. **Propose** in plain words: trigger, audience, steps with timings, copy, goal event and window, holdout, and how often one contact may enter (`reentry`: `once`, `sequential` or `parallel`). Default to a 10% holdout when the user wants to know whether it works, and a goal event that is the behaviour the automation is for. The audience is a `check` as the first step, usually `in` a saved segment.
2. **Segment**, if the audience is reusable: `segments_preview` to show how many contacts match, then `segments_create`.
   A `property` condition also compares numbers (`gt`, `gte`, `lt`, `lte` with a numeric `value`) and dates by day in UTC (`before`/`after` with a `YYYY-MM-DD` `value`; `older_than_days`, `within_days`, `within_next_days` with `days`): last visit `older_than_days` 180 for a win-back, `trialEndsAt` `within_next_days` 3 for a reminder.
3. **Email email**, for email steps: `presets_list` for one that fits, else write one with the `emails` skill: start from a template (`email_templates_list`) or blocks (`email_blocks_list`), rewrite the copy, and pass it to `presets_create` as `blocks`. The server applies the workspace's branding. Offer `presets_send_test`, which sends a real email to the signed-in member, so ask first.
4. **Automation**: `workflows_create` with `status: "paused"`. Without it an automation with steps goes **live** on creation.
5. **Check** it with `workflows_get` and walk the user through what will happen to whom.

Done when: the automation exists **paused**, matches the approved proposal, and every event, property, email and segment it references resolves.

### Step gotchas

- For a day tied to a contact's date, use a `date` trigger, not waits: `{ "type": "date", "key": "trialEndsAt", "offsetDays": -3, "hour": 9, "minute": 0 }` is "3 days before the trial ends, at 09:00" (`minute` is 0, 15, 30 or 45), `offsetDays: 180` on `last_visit` a win-back. The field must be a contact property of type `date` (`contact_properties_list`). Each contact is scheduled from their own value and moved when it changes; turning the automation on skips days already past, so suggest a one-time broadcast to a segment for contacts already overdue. `workflows_get` returns `schedule` (`soon`, `total`, `next`). Event variables (`{{event.*}}`) don't work with it.
- For a birthday, a signup anniversary or a yearly renewal, add `"everyYear": true` to the `date` trigger: `{ "type": "date", "key": "birthday", "offsetDays": 0, "everyYear": true, "hour": 9 }`. The year in the field doesn't matter, 29 February falls on the 28th in other years, and each contact enters once a year whether `reentry` is `once` or `sequential`. A signup anniversary first comes a year after the signup.
- For a newsletter built from somewhere else (coming events, new products, a feed), use a `schedule` trigger: `{ "type": "schedule", "every": "month", "dayOfMonth": 25, "hour": 9, "minute": 0 }` (`every` is `month`, `week` or `day`; `weekday` 0 to 6 for `week`; `minute` 0, 15, 30 or 45). Each moment starts one run for the whole workspace, with no contact, so it walks only workspace steps, emails to a fixed address, waits, and `check`, `branch` and `switch` on today's date: `fetch` (`url`, optional `headers`, `as`: GETs a JSON API, feed or web page and keeps it in the run), `write_email` (`presetId` of an email preset whose layout to follow, `instructions` saying what to pick: "every concert next month, in date order, with picture, time and ticket link"; AI writes the issue from what was fetched, using only links from it, and ends the run when nothing qualifies), then `broadcast` (`listId`, `mode` `draft` with optional `notify` address, or `send`). Prefer `draft` so someone reads each issue first. `workflows_run_now` runs it once at once to see the issue it writes (it sends for real in `send` mode); `workflows_get` returns `nextRunAt`. The run's `data` (`/workflow-runs/{runId}`) holds what was fetched, the email (`_email`) and the issue (`_broadcastId`). To email someone on a clock ("send me a summary at 5 pm every day"), use an `email` step with `to: { "kind": "constant", "value": "me@example.com" }`: it goes to that address (the contact with it fills the variables; one is made if there is none). `notify` sends a plain note to the team. Other contact steps can't go in a scheduled automation, and `fetch`, `write_email` and `broadcast` can't go anywhere else.
- To choose by the event that started the run, give a `check` or `branch` a `trigger_event` condition: `{ "type": "trigger_event", "key": "marketingConsent", "op": "eq", "value": "true" }`, with the ops of a `property` condition. A detail the event doesn't have matches only `not_exists`.
- Shore (`shore_order_paid`, `shore_item_paid`, `shore_order_refunded`, `shore_customer_created`, `shore_customer_updated`) never creates or changes contacts, so its workflows also run for people who aren't contacts. Check `marketingConsent` first, then add `{ "type": "upsert_contact", "email": { "kind": "event", "key": "customerEmail" }, "name": { "kind": "event", "key": "customerName" }, "properties": { "shore_last_paid_at": { "kind": "event", "key": "paidAt" } } }` before any step about the contact (email, tag, list, …); without it the run ends there for people who aren't contacts yet.
- To choose by the calendar, give a `check` or `branch` a `today` condition: `{ "type": "today", "check": "weekday", "weekdays": [1] }` (0 = Sunday), `"check": "month"` with `months` (1 to 12), `"day_of_month"` with `from`/`to` (1 to 31 or `"last"`), `"date"` with `from`/`to` (`MM-DD` every year, `YYYY-MM-DD` once), `"time"` with `from`/`to` (`HH:MM`); `op: "is_not"` turns it around. The first Monday of the month is `weekday` and `day_of_month` 1 to 7 together. For one path per day or month, use a `switch` with `on: { "kind": "today", "part": "weekday" }` (values `monday` … `sunday`), `month` (`january` …) or `day_of_month` (`1` … `31`, `last`); `orValues` adds more values to a case (`{ "value": "december", "orValues": ["january", "february"], "steps": […] }`), for any switch. It is the date when the run reaches the step, after any waits. To wait for a weekday instead of choosing by it, use `wait_until` with `weekdays`. Not for a date on the contact: that is a `property` condition or a `date` trigger.
- Times of day (date and schedule triggers, `wait_until`) are in the workspace's time zone: `workspace_settings_get` returns `timeZone`. There is no `timezone` per automation; if the user names another zone, tell them it is set for the whole workspace and change it with `workspace_settings_set_time_zone` only on their word.
- Ratings: a click in an email's rating block records `email_rated` (`score`, `scale`) and sets the contact's `last_rating` (number), `last_rating_scale` and `last_rated_at`. To act on it: send the email, `wait_event` `email_rated` with a timeout, then a `branch` on `{ "type": "property", "key": "last_rating", "op": "gte", "value": "4" }`. Leave the rating block's `href` empty so nobody unhappy lands on a public review page.
- Polls: a click on an answer in a `choices` block records `email_answered` (`answer`, `question`) and sets the contact's `last_answer`, `last_answer_question` and `last_answered_at`. Act on it the same way, with `wait_event` `email_answered` and a `branch` on `last_answer`.
- Waits are relative: `wait` takes a duration and `wait_until` a time of day.
- To use what a step got in a later one, save it: `wait_event` (the event's properties), `http` (the app's answer) and `integration` (the action's `outputs` in `integrations_list`) take `saveAs`, a short name such as `order`. Later steps read it as `{{run.order.total}}` (lists by position, `{{run.order.items.0.name}}`) in an email preset or any step text, or with `{ "kind": "run", "path": "order.total", "fallback": "0" }` where a step takes a binding. Prefer this to writing a temporary value to the contact with `set`. It lasts for that run only and isn't handed over by `enter_workflow`. `active` is refused while a step reads a name that isn't saved on every path to it: after a `wait_event` with `onTimeout: "continue"`, give the value a fallback (an email's `fallbacks`, a binding's `fallback`), or use `onTimeout: "exit"`. A step text has no fallback.
- Step texts (`notify`, an `http` path, an integration's `text` fields) take the variables emails have: `{{contact.firstName}}`, `{{event.plan}}`, `{{run.order.total}}`.
- `wait_event` carries on when the event arrives, and on timeout it continues or exits per `onTimeout`. To email only contacts who didn't act, follow a `wait` with a `check` using `not_performed`.
- A run that reaches its goal stops, so a goal event ends the nudges on its own.
- A list's confirmation email is a normal automation made for that list (trigger `list_subscribed` with `where: { listId, needsConfirmation: "true" }`). Its email binds the email parameter `confirm_url` to `{ "kind": "confirm_link" }`, which builds the signed link from the trigger event's `listId`. Edit its copy freely, but keep that binding and keep the automation active.
- `confirm_subscription` (`listId`) records a confirmation without the link, for example after your app verifies an address. It does nothing for someone who unsubscribed.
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
- A person: `contacts_list`, `contacts_get` (also their email totals and whether their address is suppressed), `email_sends` with `contactId`, `workflows_messages_for_contact`, `lists_for_contact`, `lead_magnets_for_contact`.
- Sent email: `email_sends` (all kinds, `kind: "workflow"` for automations), `email_history` (automation emails, skipped ones too), `email_message`.
- Engagement: the segment conditions `engagement` (`engaged`, `at_risk`, `inactive`, `new`) and `last_engaged`, with `segments_preview` for the count.

`workflows_analytics` follows runs started in the range, except its `email` part, which covers emails sent in the range.

Report numbers with their window and denominator ("312 of 1,040 new contacts in the last 30 days, 30%"). With a holdout, give nudged and control goal rates and the lift, and say when the sample is too small to call. Keep what the data shows apart from what you suggest doing about it.
