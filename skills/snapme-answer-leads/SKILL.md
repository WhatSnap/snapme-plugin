---
name: snapme-answer-leads
description: Answer an account's leads from your own agent, through the SnapMe API or MCP server - hear each text a lead sends through a webhook, read the conversation, reply on the SnapMe line they texted, and stop on a conversation the moment a person from the team answers it. Use it when asked to let an agent, a bot or an assistant answer leads.
---

# Your agent answers your leads

A lead taps a page and texts the business's SnapMe line. With this recipe your agent hears that text,
reads the conversation and answers it, until a person from the team takes over. SnapMe tells your agent
when a person answers, and does not refuse your replies after that: stopping is your agent's job.

You need a key with All access (the webhook and the replies need it) and a live page, so leads are
texting. `getStarted` shows both.

Below, "tell the owner" means the account's owner, by the channel your agent already uses with them. If it has
none, agree on one with them before you start.

## 1. One bot per lead

Before your agent answers, make sure nothing else does, or the lead hears two voices:

- **The intake reply and the follow-up.** SnapMe answers a new lead once on its own, within seconds, and can
  follow up once if they go quiet. Turn both off with one `updateIntake` (`reply_enabled: false`,
  `followup_enabled: false`): your agent writes the first reply. If the account wants to keep the intake reply,
  your agent waits for its `message.sent` (`sender` `"automation"`) after the lead's first text, and only then
  answers. The skill snapme-intake explains both.
  If `updateIntake` answers 403 `intake_not_enabled` (and `getIntake` reads `available: false`), SnapMe has not
  turned the intake reply on for this account, so nothing answers a lead on its own: skip this call and go on.
- **GoHighLevel's Conversation AI.** If the account's GoHighLevel answers its leads with Conversation AI, the
  account owner turns it off there before your agent starts. SnapMe cannot read or change it.
- **SnapMe's AI in GoHighLevel.** On an account that runs its AI through GoHighLevel, `setConversationAi` with
  `"on": false` works one conversation at a time: it tags that contact `ai-off`, and the account's GoHighLevel
  workflow stops the bot on it. Call it on each conversation your agent takes, as soon as the first text arrives.
  It is a second lock, not the first: the owner turns the bot off for the account first, and confirms the
  workflow that reads `ai-off` exists.

## 2. Hear each text

Call `createWebhook` once:

- `name`: anything a person recognises.
- `url`: your agent's public https address.
- `events`: `["message.received", "message.sent", "message.failed", "lead.moved_in", "lead.moved_out"]`.
  The two `lead.` events only come when an agency moves a lead, and you may not know the account has one: "If your
  agency moves leads", below, has the rules.
- `scope`: `{ "all": true }`.

The answer carries the webhook's signing secret. Keep it with your agent. Then call `sendTestWebhook`
and check that it arrives. A test looks like a real text, with a valid signature and a new `id`: only its
made-up values tell it, such as the conversation `cnv_test`. Answer it 2xx and do nothing else. A create
that timed out may have worked: call `listWebhooks` before you try again.

The account's own tests of the page do not reach this webhook: SnapMe shows them in Conversations only, so your
agent hears nothing. The `webhooks` section of `/api/v1/openapi.json` says what a test is, under `message.received`.

To try the whole path, use a phone that no member signs in with or said was theirs, and that never tested a page. On
that phone, open the public link of a page that texts the account's SnapMe line, in a private window, tap the button
and send the text exactly as it is written. SnapMe counts it as a real lead.
If your agent looks for leads with `listConversations` too, leave out any with `first_inbound_at` null: it holds only
tests, though it reads as unanswered until something answers it.

Every delivery is a POST with a JSON body. Check it before you act on it: the `X-Webhook-Signature`
header is `sha256=` followed by the HMAC-SHA256 of the raw body, keyed with the secret. Save the event, then
answer 2xx within 10 seconds, before your agent thinks: SnapMe does not send an answered event again. With no answer
by then, a 5xx or a redirect, the delivery is sent again, three tries in total, a few seconds apart; a 4xx is final
and not sent again. The same event can arrive twice: skip an event whose same `id` you already handled. After a
restart, finish the events you had not finished, a wait of step 4 too. The same `webhooks` section has every event's
fields, a sample of each and the signature check, ready to copy.

A webhook hears one workspace, and a delivery does not say which. An agency creates one webhook in each workspace
and puts the workspace in its `url`.

`message.received` is a lead's text:

- `data.message`: `id`, `direction` (`"inbound"`), `sender` (`"lead"`), `body`, `service` (iMessage or SMS).
- `data.conversation.id`: the conversation (`cnv_…`), for every call below.
- `data.contact`: their phone and name when SnapMe knows it.

## 3. Read the conversation, every time

Each text is its own event, so wait a few seconds. Never run two answers to one lead at once. When another event
of theirs arrives meanwhile, finish first and then read again: the `id` you saved says whether anything is left to
answer.

Before every reply, read where it stands, even when no webhook said a person answered. A delivery can be
missed and your agent can restart, so the conversation itself is the record:

- `getConversation`: `unreplyable_reason` or `reply_blocked` when nothing can be sent there. Tell the owner, once for
  that conversation, but not for `ghl_mirror`: those are answered in GoHighLevel, as the last section says. A
  conversation never closes, however old. The one limit in time: after 30 days of silence on a SnapMe line
  `sendMessage` answers 409 `binding_idle` until they write again.
- `listMessages`: the texts, oldest first, 25 at a time; pass `next_cursor` back as `cursor` for more. Each
  text has a `sender`, in the same words as the webhook, and a `direction` in shorter ones: listMessages says
  `"in"` and `"out"` where the webhook says `"inbound"` and `"outbound"`. Stop for good (step 5) if any
  text with `direction` `"out"` has a `sender` other than `"agent"` or `"automation"`: a person answered. The one
  exception is a text from before your agency moved the lead here ("If your agency moves leads", below).

Stop if the lead wrote nothing after the last text you answered, whose `id` you save in step 4: they can text
while your agent answers.

## 4. Reply

Send one answer for all their new texts. First save its words and the `id` of the last text it answers, your
`Idempotency-Key` (`idempotency_key` over MCP).

Call `sendMessage` on the conversation with `body` (up to 1,000 characters). It goes from the SnapMe line
the lead texted and answers 202 with the message queued.

- Answer while they are still on their phone. To a lead who has not texted in 24 hours or more, a text sent
  between 8 PM and 8 AM in their time zone waits until 8 AM.
- Two texts in a row reach their phone at least 3 seconds apart, in order.
- A 409 names why nothing was sent: `contact_stopped` (they texted STOP: see below),
  `unreplyable`, `locked`, `account_paused`, `revives_paused`, `binding_idle`, `binding_released`,
  `credit_empty`, `client_credit_empty`, `client_paused`, `no_reply_limit` or `line_campaign_not_approved`. Do not
  retry it as it is: the message says what has to change first. Tell the owner. Once it has changed, send with a
  new key, since the old one repeats the 409. `no_reply_limit` is 3 tries (texts within an hour count as one)
  on a SnapMe line with no answer: send nothing more until they write or book.
- **After a timeout, a 5xx, a 429, a crash or a 409 that starts with `idempotency_key_`**, wait and read the
  conversation again. After the text you answered:
  - Your words are there (without spaces or line breaks at either end), or a person's: stop.
  - They aren't: send the same words with the same key, which SnapMe remembers for 24 hours.
  - They aren't, and that 409 lasts over a minute: send them with a new key.

  A new key is that `id` plus `-2`, then `-3`. You need one to write again before they do.
- **After a STOP** every send answers 409 `contact_stopped`, even after they write again: then only a
  person can answer, by hand in SnapMe. Your agent can write again once the account's owner turns automations back
  on (`resumeAutomations`, which needs them to have written since). Ask the owner; never call it on your own.
- **A text can fail after the 202**: `message.failed` tells you, and it is your agent's reply when its `sender` is
  `"agent"`. Never write it again with `sendMessage`: it can still reach them, and they would get it twice. Try again
  only with `retryMessage`, by the `error_code` the text has in `listMessages`:
  - `send_unconfirmed`: SnapMe cannot tell whether it went. Its `retry_at` says what to do. Already past: call
    `retryMessage` now, no second copy goes out. Still ahead, up to 3 days: tell the owner now and leave it to them: a
    person can send it from the Inbox. `null`: the same, since only a person can send it (nobody can if the lead asked
    to stop since).
  - Anything else: `retry_at` is always `null` and says nothing. Wait 10 minutes, then call `retryMessage`: the text
    can still go as an SMS, and before then they could get it twice.

  One retry for each text, whatever its `error_code`. Just before it, read `listMessages` again and follow the
  `error_code` it has now: it can have changed to `send_unconfirmed` with no new event. Then go on only if the text's
  `status` is still `"failed"`, nobody has answered and the lead has not written since (if they wrote, answer that at
  once, from step 3). Save that you made it, and use a new key. If it fails again, or `retryMessage` gets no 2xx,
  tell the owner. When the text went after all, `retryMessage` sends nothing and answers `retried: false`.

Write like a person at the business would, from their phone: short, warm and plain. Never promise a price,
a time or a booking the business did not give you.

## 5. Stop when a person answers

`message.sent` comes for each text that leaves to a lead. Read its `sender`, and keep going only on two values:

- `"agent"`: your agent's own reply.
- `"automation"`: the intake reply, the follow-up or a workflow.

Stop on anything else: `sender` `"team"` (a person, in SnapMe's Inbox, from the line's phone or from
GoHighLevel, and also a GoHighLevel bot or app SnapMe cannot tell apart from a person), `"crm"` (another
system's text copied in) or a value you do not know. From then on, your agent sends nothing more on that
conversation. For a lead that moved in, first check the text's `at` in `listMessages`: one from before the move does
not stop your agent.

Keep the stopped conversations, by workspace and `data.conversation.id`, and check them before every reply, with the
read in step 3.

## If your agency moves leads

- **`lead.moved_in`: your agency gave this workspace a lead.** When `data.conversation` is not null, save the event's
  `createdAt` with that conversation's `id`, the latest one if it moves again. If it is on your stopped list for this
  workspace (step 5), do not answer it: tell the owner. If not, do step 3 now, and answer only if the lead is waiting:
  in `getConversation`, `last_inbound_at` is later than `last_outbound_at`, or `last_outbound_at` is `null`. No
  `message.received` comes for the texts it brought. If `listMessages` does not have that last text of theirs, another
  workspace has it: tell the owner.
- **Texts whose `at` is before the move do not stop your agent, whoever wrote them.** Read them; a person's text after
  the move still stops it for good. The time of the move is `moved_from.moved_at` in `getContact`, with the
  conversation's `contact_id`. `moved_from` can be `null` after a move, as for a lead back in the workspace it first
  arrived in: then use the `createdAt` you saved from `lead.moved_in`.
- **`lead.moved_out`: the lead is in another workspace now.** Stop answering it here. Do not add it to the stopped list
  for this, since it can come back, and leave it there if it already was. Treat a 404 from `getConversation` or
  `sendMessage` on a conversation you knew the same way.

## What this recipe does not cover

- **A conversation SnapMe shows from GoHighLevel.** Its `unreplyable_reason` is `ghl_mirror`, and
  `sendMessage` refuses it. Those are answered in GoHighLevel.
- **Writing first.** Starting a conversation with someone who never texted is `startConversation`, on the
  account's own line only, and it is another job.

If something here does not behave as described, say so with `reportFeedback`.

When the job is done, send one `reportFeedback` with kind `agent_insight`: the mission, what you needed,
what was missing and what worked. SnapMe improves from it. Over MCP, `reportFeedback` needs an
`idempotency_key`: a new one per report, the same one only to retry it.
