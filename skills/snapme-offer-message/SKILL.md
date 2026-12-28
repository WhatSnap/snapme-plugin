---
name: snapme-offer-message
description: Write a SnapMe page's button message around the offer, a discount, a first-in-line spot or a VIP list, and set the intake reply that answers it, through the SnapMe API or MCP server. Use it when building or tuning a page's button message, or when the user has an offer to put on the page.
---

# A message that reads as the offer

SnapMe shows which ad and page brought each lead. For that, the button's message holds SnapMe's
reference for the visit: the page's prefix (2 to 5 letters) and 4 more characters, `BSD7K2P` for
the prefix `BSD`. In the message it is the placeholder `{{CODE}}`.

To the lead the reference is just a word in a text they are about to send. When the message names
it as the offer ("15% off a first cleaning"), it is a reason to send. When it is a bare string at
the end, it is noise. Your job is to make it part of the offer, in the middle of the sentence.

## 1. Where the page stands

Call `getStarted`. If `page_live` is not done, build the page first (the snapme-page-builder skill).
Then `listPages` and `getPage` for the page the offer belongs to. Its `draft` (or the live config)
shows `smsBody`, the button's text, and `attribution`, with `codePrefix`, `messageLine` and
`codeEnabled`. With `codeEnabled` false the page sends no reference: turn it on, or this skill has
nothing to place.

## 2. Ask the offer

Ask the user one question: what does a lead get for texting? Write the answer down in the user's
own words: "15% off a first cleaning", "first in line for an inspection this week". Then pick the
style. Each worked example below shows how the lead's message words it.

- **discount**: money off, a free add-on, a lower first price.
- **priority**: a faster answer, an earlier slot, the front of a waitlist. Use it too when there
  is no offer: being answered first is the offer.
- **vip**: a list, a club, early access, an event. The message says "VIP" and the list's name.

The reference applies no discount by itself. SnapMe uses it to show which ad and page brought the
lead, and the business gives the offer by hand, so the offer must be one the business already
gives. Never invent one, and never promise the lead anything SnapMe would apply. Tell the user
that in one sentence.

## 3. The prefix

Three letters keep the reference at seven characters, easy to read in a text. Use the brand's
initials (`BSD` for Bright Smile Dental) or a word of the offer (`VIP`). Uppercase letters only.

Set the prefix before the page's first publish, and on a live page keep the one it has. A lead who
texts the old letters after a change still counts, but the business then reads two kinds of
reference for one offer in its texts, and staff who honour the offer by those letters can turn a
lead away. Change only the words around the placeholder.

## 4. The button's message

Write the text the lead sends, in the lead's voice, with `{{CODE}}` in the middle:

- One sentence. It names the style and the offer, as the worked examples do.
- Words before and after the placeholder, so it reads as part of the sentence.
- Plain ASCII: straight apostrophes, no emoji, no curly quotes. No colon, no dash, no final period.
- Short: a lead reads it in the second before tapping Send. SnapMe takes at most 1,000 characters.

When `smsBody` holds `{{CODE}}`, the reference goes exactly there and the page's `messageLine` is
not added. Without it, `messageLine` is added on its own line after the text, which puts the
reference at the end; use that only when the user wants it apart.

Call `updatePageDraft` with `config` `{"smsBody": "...", "attribution": {"codePrefix": "BSD"}}`. If
the page has a separate WhatsApp text (`whatsappBody` not empty), put `{{CODE}}` in it too. When a
SnapForm writes the message (`getForm` shows a `message` with `sms`), the form's text wins on every
page that uses it: put `{{CODE}}` in the form's `message.sms` with `updateForm`, and its prefix in
`message.codePrefix`.

Show the user the text with a sample reference in place, then `validatePagePublish` and
`publishPage`. The text changes only on publish.

## 5. The intake reply

The intake reply is the text SnapMe sends back after the lead's first text (the snapme-intake skill
has the whole of it). Make it answer the offer:

- Call `getIntake` with the page. If it answers `available` false, intake replies are off for the
  account and only SnapMe's team can turn them on: tell the user and stop here.
- Call `updateIntake` with `page` and `reply_body`, up to 300 characters, after `publishPage`, so a
  lead who texts the old message never gets a reply to an offer they did not see.
- One sentence, the same mechanics as the message. `{{first_name}}` and `{{business}}` are filled
  in. Always write `{{business}}`: without it SnapMe puts the business name and a colon in front.
- Name the offer back and ask one thing that moves to a booking. Never write the reference: the
  reply cannot read it, and the lead already has it.
- Promise only what the business does. "you're first in line" is true only if the business calls
  these leads first.

## Worked examples

All three are fictional. The reference in each is a sample: SnapMe makes a new one per visit.
The lines between the lead-examples marks are the lead's own words, and the last two are what the
first lead of the discount page sends and what SnapMe answers.

<!-- lead-examples -->
<!-- examples -->
```json
[
  {"style":"discount","business":"Bright Smile Dental","offer":"15% off a first cleaning","prefix":"BSD",
   "sms_body":"Hi, my discount code is {{CODE}} for 15% off a first cleaning",
   "intake_reply":"Hey {{first_name}}, it's {{business}} and the 15% off is yours, what day works for your first cleaning?"},
  {"style":"priority","business":"Peak Roofing","offer":"first in line for a roof inspection this week","prefix":"PKR",
   "sms_body":"Hey, using priority code {{CODE}} to get a roof inspection this week",
   "intake_reply":"Hi {{first_name}}, {{business}} here and you're first in line, when's a good time to call you?"},
  {"style":"vip","business":"Luna Hair Studio","offer":"VIP list, holiday appointments open early","prefix":"VIP",
   "sms_body":"Hi, I'm on the VIP list with code {{CODE}} and want an early holiday appointment",
   "intake_reply":"Hey {{first_name}}, this is {{business}} and VIP spots open before anyone else, which day suits you?"}
]
```

> Hi, my discount code is BSD7K2P for 15% off a first cleaning

> Hey Maya, it's Bright Smile Dental and the 15% off is yours, what day works for your first cleaning?
<!-- /lead-examples -->

When the job is done, send one `reportFeedback` with kind `agent_insight`: the mission, what you
needed, what was missing and what worked. SnapMe improves from it.
