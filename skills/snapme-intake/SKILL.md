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
- It goes out only where SnapMe receives the text: its own line or a connected one. On the owner's own number the text
  lands on their phone and they answer it themselves.
- It is not sent to a lead who wrote from an email address, while the account is paused, or while
  automatic replies are paused.

Write it like the owner would from their phone, and hold it to the four checks of "A page's own reply" below: who
writes, what they asked, one question, no promise of a price, a time or a booking.

## A page's own reply

A few seconds after a visitor's first text, SnapMe answers for the business on its own (the intake reply
above). Out of the box it is one generic line for every page ("got your text. Give me a minute").
Every page an agent builds gets its own, written with the page (snapme://skills/snapme-page-builder, step 7), because the visitor just asked for something specific and
the reply is the first thing they read back.

The reply passes four checks:

1. **It says who is writing**: the person's first name and the business ("Mike here from {{business}}"), or the
   business alone when the user gave no name. Never "we" with no name. Write the business as `{{business}}`, which
   is filled in with the account's name: on a SnapMe line, a first text that does not carry that exact name goes out
   with "<the account's name>: " glued to its front.
2. **It answers what the visitor asked**, in the page's message: the quote, the table, the tour. Read the message the
   page writes for them and answer that.
3. **It asks one question** that moves it forward: the one thing the owner needs to know first. One question mark,
   never two questions in one.
4. **It promises nothing the owner did not give you**: no price, no time ("in 5 minutes", "today", "same day"), no
   booking, no "free", and no step the owner has to take later ("I'll check Friday", "you're on the list", "we'll get
   back to you"): the reply goes out on its own, whether or not the owner ever reads the thread. "Got your text about
   Friday" is fine; "Friday works" and "I'll check Friday" are promises.

Write it as two texts: the first says who and answers what they asked, the second is the question alone. Each text
under 150 characters, one sentence, no full stop at the end, no exclamation mark, no colon, semicolon or dash, no emoji,
plain ASCII. Start with `{{first_name}}` ("Hey {{first_name}}, Mike here"): it is filled in, and dropped with the space
before it when the visitor gave no name ("Hey, Mike here").

To save it on the page:

1. `getIntake` with `page` (the page's `pg_` id: a draft has no address yet). If it answers `available: false`,
   automatic replies are not on for this account yet, and SnapMe turns them on: do not try to save (it answers 403
   `intake_not_enabled`). Show your user the two texts you wrote and tell them plainly: until automatic replies are
   on, a visitor's text gets no reply, so their own test will arrive with nothing back; once they are on, ask you to
   save this reply on the page, or the generic one goes out.
2. `updateIntake` with `page`, `reply_enabled: true`, `reply_body` (the first text) and `reply_more` (the question, as a
   one-item list). It is live at once, with no publish.
3. Show your user the page's message and the two texts of the reply together, as the visitor will see them, before you
   publish.

Five pages and their replies. Each one is the message the page writes for the visitor, then the two texts:

| The page | The visitor sends | The reply (first text) | The question (second text) |
|---|---|---|---|
| AC repair, account Cool Air Pros (Mike) | Hey, I need a quote for AC repair | Hey {{first_name}}, Mike here from {{business}}, happy to get you a quote on the AC | Is it not turning on at all, or running but not cooling? |
| Med spa, account Juniper Skin Studio (Dana) | Hi, I'd like to see if I qualify for laser hair removal | Hi {{first_name}}, this is Dana at {{business}}, I can help you see if laser is right for you | What area are you hoping to treat? |
| A bar, account The Copper Room | Can I book a table for Friday? | Hey {{first_name}}, {{business}} here, got your text about a table on Friday | How many will be in your group? |
| A realtor, account Sarah Kim Realty (Sarah) | Hi, I saw your page and wanted to talk | Hi {{first_name}}, it's Sarah from {{business}}, glad to talk | Are you thinking about buying, selling, or both? |
| A product launch, account Lumen (Ana) | I want to be first in line for the launch | Hey {{first_name}}, Ana from {{business}} here, glad you want in on the launch | How did you hear about it? |

What fails, and why: "Thanks for contacting us! A team member will reach out within 24 hours to discuss pricing."
Nobody says who they are, it ignores what was asked, it asks nothing, and it promises a time and a price talk. So does
"Hey, you're on the list, we'll text you when it launches": it promises a list and a text the owner never agreed to.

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
