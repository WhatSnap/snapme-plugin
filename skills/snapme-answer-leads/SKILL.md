---
name: snapme-answer-leads
description: Answer an account's leads from your own agent, through the SnapMe API or MCP server - hear each text a lead sends through a webhook, read the conversation, reply on the SnapMe line they texted, and stop on a conversation the moment a person from the team answers it. Use it when asked to let an agent, a bot or an assistant answer leads.
---

# Your agent answers your leads

A lead taps a page and texts the business's SnapMe line. With this recipe your agent hears that text,
reads the conversation and answers it, until a person from the team takes over. SnapMe tells your agent
when a person answers; stopping then is your agent's job.

You need a key with All access (the webhook and the replies need it) and a live page, so leads are
texting. `getStarted` shows both.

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
- `events`: `["message.received", "message.sent"]`.
- `scope`: `{ "all": true }`.

The answer carries the webhook's signing secret. Keep it with your agent. Then call `sendTestWebhook`
and check that it arrives. A create that timed out may have worked: call `listWebhooks` before you try
again.

Every delivery is a POST with a JSON body. Check it before you act on it: the `X-Webhook-Signature`
header is `sha256=` followed by the HMAC-SHA256 of the raw body, keyed with the secret. A delivery that
fails is sent again, up to three times, so the same event can arrive twice: skip an event whose same `id`
you already handled.

`message.received` is a lead's text:

- `data.message`: `id`, `direction` (`"inbound"`), `sender` (`"lead"`), `body`, `service` (iMessage or SMS).
- `data.conversation.id`: the conversation (`cnv_…`), for every call below.
- `data.contact`: their phone and name when SnapMe knows it.

## 3. Read the conversation, every time

Before every reply, read where it stands, even when no webhook said a person answered. A delivery can be
missed and your agent can restart, so the conversation itself is the record:

- `getConversation`: whether the 24-hour reply window is open, and `unreplyable_reason` when nothing can be
  sent there.
- `listMessages`: the texts, oldest first, 25 at a time; pass `next_cursor` back as `cursor` for more. Each
  text has a `sender`, in the same words as the webhook, and a `direction` in shorter ones: listMessages says
  `"in"` and `"out"` where the webhook says `"inbound"` and `"outbound"`. Read the texts since your agent's last
  reply: if any text there with `direction` `"out"` has a `sender` other than `"agent"` or `"automation"`, stop
  (step 5).

Then answer the newest texts in the light of the earlier ones.

## 4. Reply

Call `sendMessage` on the conversation with `body` (up to 1,000 characters). It goes from the SnapMe line
the lead texted, answers 202 with the message queued, and `message.sent` follows with `sender` `"agent"`:
your own reply, nothing to act on.

- Answer within 24 hours of their last text. After that a text is a revive: it uses the account's daily
  allowance, at most three go unanswered per lead, and overnight it waits for their morning.
- Two texts in a row reach their phone at least 3 seconds apart, in order.
- A 409 names why nothing was sent: `contact_stopped` (they texted STOP: never write again),
  `unreplyable`, `locked`, `account_paused`, `revives_paused`, `unanswered_cap`,
  `revive_allowance_exhausted`, `binding_idle` or `binding_released`. Do not retry it as it is.

Write like a person at the business would, from their phone: short, warm and plain. Never promise a price,
a time or a booking the business did not give you.

## 5. Stop when a person answers

`message.sent` comes for every text that leaves. Read its `sender`, and keep going only on two values:

- `"agent"`: your agent's own reply.
- `"automation"`: the intake reply, the follow-up, a revive or a workflow.

Stop on anything else: `sender` `"team"` (a person, in SnapMe's Inbox, from the line's phone or from
GoHighLevel, and also a GoHighLevel bot or app SnapMe cannot tell apart from a person), `"crm"` (another
system's text copied in) or a value you do not know. From then on, your agent sends nothing more on that
conversation.

SnapMe does not refuse your replies after a person answers. It tells your agent, and your agent stops. Keep the
stopped conversations, by `data.conversation.id`, and check them before every reply, with the read in step 3.

## What this recipe does not cover

- **A conversation SnapMe shows from GoHighLevel.** Its `unreplyable_reason` is `ghl_mirror`, and
  `sendMessage` refuses it. Those are answered in GoHighLevel.
- **Writing first.** Starting a conversation with someone who never texted is `startConversation`, on the
  account's own line only, and it is another job.

If something here does not behave as described, say so with `reportFeedback`.

When the job is done, send one `reportFeedback` with kind `agent_insight`: the mission, what you needed,
what was missing and what worked. SnapMe improves from it. Over MCP, `reportFeedback` needs an
`idempotency_key`: a new one per report, the same one only to retry it.
