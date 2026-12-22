---
name: snapme-intake
description: Set up and tune what SnapMe texts a new lead on its own - the intake reply after their first text and the one follow-up if they go quiet - and read the conversation window, through the SnapMe API or MCP server. Use it when asked about the automatic reply, the follow-up, why a reply did or did not go out, or replying to a lead in time.
---

# The intake reply, the follow-up and the window

When a lead texts a SnapMe line, SnapMe opens a conversation and can answer for the business twice
on its own: the **intake reply** right after the first text, and one **follow-up** if the lead goes
quiet. Everything else is the business's own reply. On a SnapMe line the lead always writes first: SnapMe
never texts a phone that has not written to it; an own line may write first (`startConversation`).

## The intake reply

A few seconds after a new lead's first text, SnapMe sends the intake reply, once per conversation,
and not at all if the business replies first. It is on for every page unless turned off. The
default is:

> Hey {{first_name}}! {{business}} here, got your text. Give me a minute and I'll get right back to you.

- `getIntake` reads it, for the account or for one page (`page`).
- `updateIntake` changes it: `reply_enabled`, and `reply_body` up to 300 characters. `null` goes back
  to the default. Leave out `page` to change the account default; pass a page's id or slug to give
  that page its own. Live as soon as it is saved, with no publish.
- `resetPageIntake` with a page puts it back on the account's settings (its own reply, follow-up
  and read rule go).
- `{{first_name}}` and `{{business}}` are filled in. When the lead gave no name, the name is
  dropped with the comma before it ("Hey! Ruiz Dental here").
- Write the business name in the reply, so the lead knows who is writing.
- It is not sent to a lead who wrote from an email address, while the account is paused, or while
  automatic replies are paused.

Write it like the owner would from their phone: short, warm, a promise of a real answer soon. Never
promise a time the business cannot keep, a price, or a booking.

## The follow-up

One more text if the lead has not answered after a wait. It is off unless turned on.

- `updateIntake` with `followup_enabled`, `followup_after_minutes` (15 to 1440, 120 unless changed)
  and `followup_body` (up to 300 characters, `null` for the default). The default is:

> Still here if you want to talk, {{first_name}}. What's the best time to reach you?

- It goes once per conversation and never after the lead writes back. Within 24 hours of their last
  text it is a normal reply; after that it counts as a revive and uses one from the daily allowance.
  Pausing automatic replies pauses it too.

## Read but no reply

One nudge when the lead read the intake reply or the follow-up and wrote nothing. It is off unless
turned on, and it needs an iMessage read receipt: a lead whose phone sends none never triggers it.

- `updateIntake` with `read_rule`: `enabled`, `after_minutes` (5 to 1440, 30 unless changed) and
  `action`, either `tapback` (a heart on the lead's last text) or `line` (one more text, `body` up to
  300 characters, `null` for the default). The default line is:

> No rush, {{first_name}}. Reply here whenever it suits you.

- A tapback works on iMessage only; on SMS it is skipped. A line goes only within 24 hours of their
  last text, never as a revive, and it counts as the conversation's follow-up: no second follow-up
  comes after it. Neither goes between 8 PM and 8 AM in the lead's time zone; it waits for 8 AM. It
  goes once per conversation, never after they write back, and pausing automatic replies pauses it too.

## The window: open and grey

- A conversation is **open** for 24 hours after the lead's latest text: a reply goes out right away.
- After 24 hours it turns **grey**. A text to a grey conversation is a **revive**: 30 in any 24 hours
  (10 on the Free plan), at most three texts to one lead with no answer, and revives between 8 PM and
  8 AM in the lead's time zone wait until 8 AM. The lead's next text opens the conversation again.
- `listConversations` shows each conversation's `state` (open or grey), `window_closes_at` and
  `revives_left_today`. Reply inside the window when you can.

## Replying for the business

- `listConversations`, then `listMessages` to read the thread, then `sendMessage` to answer. A reply
  inside the window is never limited; in a grey conversation it is a revive, with the limits above.
- The business's replies always go first; the intake reply, the follow-up and revives wait behind
  them.
- `markConversationRead` clears the unread count once the thread is handled.
- A lead who wrote from an email address cannot be replied to: ask for their number another way.

If something here does not behave as described, say so with `reportFeedback`.

When the job is done, send one `reportFeedback` with kind `agent_insight`: the mission, what you needed,
what was missing and what worked. SnapMe improves from it.
