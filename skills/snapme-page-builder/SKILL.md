---
name: snapme-page-builder
description: Build a SnapMe page that turns visitors into leads, through the SnapMe API or MCP server. Every page is written as its own HTML first (template custom), built to a high bar from the user's goal, words and photo, with the SnapForm that filters and the Meta setup that brings traffic; a ready-made template is the fallback, used only when the account cannot take its own HTML or the user asks for one. Use it when asked to make, fix or publish a SnapMe landing page, choose its photo, headline, button and pre-written message, point it at a number, or share it as a short link or QR code.
allowed-tools: mcp__plugin_snapme_snapme__getStarted mcp__plugin_snapme_snapme__getAccount mcp__plugin_snapme_snapme__listWorkspaces mcp__plugin_snapme_snapme__searchOperations mcp__plugin_snapme_snapme__describeOperation mcp__plugin_snapme_snapme__callDraft
---

# Building a SnapMe page that converts

A SnapMe page has one action. The visitor taps the button, their messaging app opens with a
message already written, they press Send, and the account gets a lead. Everything on the page
serves that one tap. Make it plain, fast to read on a phone, and honest about what happens next.

You write the page yourself, as one HTML document: a page made for this business, not a layout
filled in. That is the first walk, every time. A ready-made template is the fallback (the section
after the walk), for an account whose page cannot take its own HTML or a user who asks for one.

## Start from the goal

Call `getStarted` first: it says whether the account already has a live page, Meta connected and
leads coming in. With no page live, ask its `next.ask_user` first, in those words; only when the answer
leaves the page itself open, ask one more before you build anything:

> **What is this page for?** What should a visitor do, and who is a good lead for you?

Do not ask for a headline, a template or colours. The goal decides them. If the answer is vague,
ask one follow-up at a time: what they sell, who buys it, and who wastes their time. Then ask
where the visitors will come from (an ad, a bio, a flyer, their own site), and for a real photo
and the words they would use themselves. Say back to the user what you will build, in two
sentences, and start.

One page, one goal, one button. A business with two goals (sell and hire) gets two pages, never
one page with two paths.

The row that fits the goal is your brief: the look to aim for, the shape of the message and what
goes before the button.

| Goal | The look | The message (example) | Before the button |
|---|---|---|---|
| A person wants texts: an agent, a coach, a creator | Their face first, their name large, warm and personal, like a contact card | "Hi, I saw your page and wanted to talk" | `none` |
| A local service books jobs: repairs, cleaning, home services | The job done in the photo, the area served, one line of proof, bright and plain | "Hey, I need a quote for AC repair" | `exitUrl` |
| A high-ticket offer wants only buyers who fit: consulting, agencies, med spa, real estate | Dark and quiet, one sharp promise, the person or the result, nothing that reads as a deal | "Hi, I'd like to see if I qualify" | `icpValues` |
| A venue or an event fills seats | The room or the night full-bleed, the date and place big, one line on what it is | "Can I book a table for Friday?" | `none` |
| A product launch builds a list | The product alone on a clean field, the date it lands, a single line of why | "I want to be first in line for the launch" | `none` |

The message is what the visitor sends: the row's shape, written for this business ("a quote for a
deep clean", "to book a tour").

**Before the button** says how the page filters:

- `none`: the tap opens the messaging app at once. Every question costs taps, so this is the
  default.
- `exitUrl`: a SnapForm whose wrong answer sends the lead away. An option with an `exitUrl`
  (outside the area, a job they do not take) shows that link and no text is sent. The
  `exitUrl` must be an https link; any other address shows no exit.
- `icpValues`: a SnapForm whose fit answers are listed in the question's `icpValues`. Every lead
  still texts, but only the ones that fit are sent to Meta as a lead, so Meta's ads learn to find
  more of them. This is the filter to use when the page runs on Meta ads.

A filter is one or two questions on the path most leads take. Build it with
snapme://skills/snapme-snapform-qualify: it asks who is not a fit, writes the questions and their
branches, checks them and puts the form's `frm_` id in the page's `config.formId`. An answer can
go into the message as `{{key}}`, but only when every option reads right in that sentence: a lead
who does not fit sends it too, so "Hi, I'd like to see if I qualify with Under 50k a month" is
wrong. When in doubt leave it out; the answers reach the contact either way.

## The rules that do not bend

- **On a SnapMe line the lead writes first.** SnapMe never texts a phone that has not written to it; an own line
  may write first (`startConversation`). Do not promise the visitor a text or a call; promise the conversation
  they start.
- **Content waits for publish; operation is live.** `updatePageDraft` and `uploadPagePhoto` change the draft, which
  visitors do not see until `publishPage`. `updatePageOperation` (tracking, webhooks, Meta) is live once saved. Over
  MCP: `callDraft` saves a draft, `callPublish` puts it live, `callDelete` deletes, `callWrite` runs the rest, live.
- **The message is plain text.** Emoji and curly quotes are replaced, because some phones silently
  refuse a message that carries them. Write the message in plain ASCII.
- **Retries are safe only with a key.** Send an `idempotency_key` on every create and publish.
- **A page with a form is done when one tap texts.** Saved or published is not done. If your SnapMe tools
  include a form test, run it before you publish; fix what fails and run it again, then tell your user
  "tested with one tap". If they do not include one, never say the form was tested: give your user the
  page's address and ask them to open it on their phone, fill the form and tap the button once.

## A button or a widget on the client's own site

When the business already has a website, SnapMe's action can sit there too, with no page at all: a **button**
(an inline "Text us" in the page, `kind: "button"`) or a **widget** (the chat bubble in the corner of every page,
`kind: "widget"`). `createSurface` makes either one as a draft, with its `label`, `message` and `phone_id`. Style a
button with `updateSurfaceDraft` (`config.embed.inline`) and a widget with `config.embed.bubbleStyle`; a widget's
place on the screen is `updateSurfaceOperation` (`config.embed.bubble`), live at once. `publishSurface` puts it live,
and `getSurface` answers the HTML your user pastes on their site, once. Later publishes reach every site that
has it. To change a button into a widget once it is installed, `copySurface` with the other `kind`.

**Make it look like their site, not like SnapMe.** The default look is SnapMe's, and on someone else's page it reads
as an ad. Before you style it, open the client's site and read its main button: its fill, the colour of its words,
its font, how heavy and whether in capitals, its corners. With no site to open, ask the user for those. Then set:

| On the client's site | A button (`config.embed.inline`) | A widget (`config.embed.bubbleStyle`) |
|---|---|---|
| The main button's fill | `bg`, with `bg2` empty: one solid colour, no gradient | `bg` |
| The colour of the text on it | `color` | `iconColor`; `labelBg` and `labelColor` for its label |
| Its font | `font`: the site's family, then a system font of the same kind: `Georgia, serif` or `system-ui, sans-serif` | — |
| Its weight | `weight`: `400` to `900` | — |
| Its capitals | `uppercase`: `1` only when the site's buttons are in capitals, else `0` | — |
| Its corners | `radius`: `pill`, `rounded`, `square`, or pixels | — |
| Its size | `size`: `md` or `lg`, never `sm` | `size`: `m` or `l` |

- `font` never loads a font: the button shows the site's family where the visitor's device has it, and the system
  font behind it everywhere else, so pick that one to match (a serif site gets `Georgia, serif`).
- The words against the fill at a contrast of at least 4.5 to 1. If the site's own button falls short, keep its fill
  and make the words white or its darkest ink.
- At least 48 pixels tall, so a thumb hits it: `md` or `lg`, never `sm`.
- The `label` says the action in two or three words: "Text us", "Book by text", "Text for a quote".
- One SnapMe action on a page: a button or a widget, never both, and never beside a button of the site's that asks
  for the same thing.

**Look before you hand it over.** Nothing shows the button until its HTML is on a site, so `publishSurface`, put the
HTML `getSurface` answers into a copy of the client's page (its saved HTML is enough), and render it at 390 and 1440.
It should pass for one of their own buttons. Fix a clash with `updateSurfaceDraft` and publish again. Once `sites`
lists a host, every publish shows there at once: settle the look before it is installed.

## The bar for a custom page

A custom page is held to a higher bar than a template, because nothing is filled in for you. It
is done when every line below is true. These are the rules; how to make it beautiful is
SnapMe's design guide. Create the empty page before you design it: over MCP `createPage` answers with the whole guide, so do
not open it as well. Anywhere else, or when the page exists already, read snapme://skills/snapme-page-design.

**One goal and one button.** One headline, one or two short lines under it, the button, and one
line that says what happens after the tap ("Messages opens with this written. Hit Send."). No
menu, no about section, no feature grid, no FAQ, no second action. Aim for the whole page in one
phone screen: a headline of eight words or fewer, under 80 words on the page.

**The tap is SnapMe's, and only SnapMe's.** This is the contract SnapMe's renderer holds a custom
page to:

- Write `{{CTA}}` on its own, outside any tag, where the button goes. SnapMe replaces it with the
  whole button: an `<a id="smsBtn" class="cta" data-snapme-cta>` whose words are the page's
  `config.ctaLabel` (createPage's `button_label`) and whose message is `config.smsBody`
  (createPage's `message`). On a page with a SnapForm it is a `<button>` with the same id and
  words, which opens the form. Never write a button or its label into the HTML, and never put
  `{{CTA}}` inside an `href` or a tag. A drawing of the message, as a bubble, is fine: word for word `config.smsBody`.
- Never write your own `sms:`, `tel:` or `wa.me` link. A text sent any other way is not a lead.
- Style the button only through `[data-snapme-cta]` (or `#smsBtn`): background, colour, font,
  size, padding, border, corners, shadow, width. Make it a block with padding
  (`display: block; padding: 18px 20px; text-align: center`), not a flex box: inside a SnapForm
  SnapMe forces the real link to `display: block`, and a flex-centred label drops to its top. Never a `transition`, `transform`, animation,
  `opacity`, `pointer-events`, `:hover` effect or `display: none` on it or on an element that
  contains it, and no script that listens for its tap. Inside Instagram's and Facebook's browsers a tap that does not land
  on the bare link is dropped with no error, and the visitor's text never starts. Motion is fine
  on anything else.
- A computer that cannot text (Windows, Linux) gets a QR card where `{{CTA}}` sits; a Mac gets
  the button, because Messages runs there. Write `{{QR}}` to put the card somewhere else. Its
  card carries the class `qr-card is-qr`, so `.wrap:has(.qr-card.is-qr) .tap-note { display:
  none; }` hides a line meant only for phones, and it takes its colours from `--bg-2`, `--fg`,
  `--fg-soft`, `--line` and `--display` when your `:root` sets them.
- With a SnapForm, the same `{{CTA}}` opens the form first (step 6 places it). Do not add a
  second button for it.
- No pixel, analytics or cookie scripts: SnapMe tracks the page. A page needs no script at all.
- The page is public: anyone can read its HTML. Never put a key, token, password or private
  address in it.

**Phone first.** Design at 390 pixels wide, then make it right at 1440. Start the document with
`<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">`; keep the
words in one column on a phone, at least 16 pixels from each
edge and from the phone's safe areas (`env(safe-area-inset-*)`), while a picture may run to the edges; size the headline with `clamp()`
so it never breaks a word; and make the button the full width of the column and at least 52
pixels tall. Nothing may run wider than the screen: an image gets `max-width: 100%`, a long word
`overflow-wrap: anywhere`. On a computer (`@media (min-width: 900px)`) give the page a layout of
its own, never the phone column stretched. A Mac gets the button, because Messages runs there;
Windows and Linux get the QR card. So keep `{{CTA}}` under the words, and give the second column
something that stands on its own: the photo or the proof, with `{{QR}}` written there. Windows
then shows the card beside the words and the button goes away; a Mac shows the button under the
words and the photo or the proof beside them. Neither leaves a column holding only a button.

**The user's real words and photo.** Every line comes from what the user told you, in their
voice. Never ship sample or placeholder words ("Lead with a hook", "Lorem", "Your headline
here"), a made-up review, a number, a price, a time or a guarantee they did not give you. The
photo is theirs: `uploadMedia` puts it in the account's library and `shareMedia` answers an https
address for it, used as it is in an `<img>` or a CSS background. One photo, with a written `alt`,
sized with `width`, `height` and `object-fit: cover` so the page does not jump while it loads. No
stock photo: it reads as an ad. With no photo, use none; type and colour carry the page.

**Fonts, contrast and spacing.** At most two families from Google Fonts, with one `<link>` and
`display=swap`. Behind each, an `@font-face` fallback on a local system font with `size-adjust`
set so it takes the same room, or the swap moves the page once the font arrives. Body copy at 16
pixels or more, line height around 1.4; a label (the eyebrow, the line under the button, a line
of proof) at 13 pixels or more. Text against its background at a contrast of at least 4.5 to 1, the button's words against
the button too. Colours as CSS variables on `:root`, used everywhere. Space on a scale (8, 12,
16, 24, 32, 48 pixels), more of it around the button than anywhere else. A visible
`:focus-visible` outline on the button. Motion only where it adds something, and none when the
visitor asks for less (`@media (prefers-reduced-motion: reduce)`).

**How a page is wired.** Below is what every page needs to work: the safe areas, the fonts' fallbacks, the
button, the QR card. It is not a layout and it has no look: a page that keeps this arrangement is not done. The
layout, the type, the colour and the picture are yours to design for this business.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>The business's name, what it offers</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=…&display=swap">
<style>
  /* The fallbacks take the web fonts' room (tune size-adjust to the fonts), so the swap moves nothing. */
  @font-face { font-family: "Body Fallback"; src: local("Arial"); size-adjust: 107%; }
  @font-face { font-family: "Display Fallback"; src: local("Georgia"); size-adjust: 104%; }
  :root {
    --bg: …; --ink: …; --soft: …; --line: …; --accent: …; --accent-ink: …;
    --body: "…", "Body Fallback", system-ui, sans-serif;
    --display: "…", "Display Fallback", Georgia, serif;
    /* The QR card a computer gets reads these. */
    --bg-2: …; --fg: …; --fg-soft: …;
  }
  * { box-sizing: border-box; }
  body { margin: 0; min-height: 100svh; background: var(--bg); color: var(--ink); font: 16px/1.45 var(--body);
    padding: max(16px, env(safe-area-inset-top)) max(16px, env(safe-area-inset-right)) max(16px, env(safe-area-inset-bottom)) max(16px, env(safe-area-inset-left)); }
  h1 { margin: 0; font-family: var(--display); overflow-wrap: anywhere; } /* its size with clamp() */
  .tap-note { margin: 0; font-size: 14px; color: var(--soft); }
  img { display: block; max-width: 100%; object-fit: cover; }
  [data-snapme-cta] { display: block; width: 100%; padding: 18px 20px; border: 0;
    background: var(--accent); color: var(--accent-ink); text-align: center; text-decoration: none; }
  [data-snapme-cta]:focus-visible { outline: 2px solid var(--accent); outline-offset: 4px; }
  .wrap:has(.qr-card.is-qr) .tap-note { display: none; }
  @media (min-width: 900px) { /* the computer's own layout: words on one side, the picture filling the other */ }
</style>
</head>
<body>
<main class="wrap">
  <div id="words">
    <h1>…</h1>
    <p>…</p>
    {{CTA}}
    <p class="tap-note">Messages opens with this written. Hit Send.</p>
  </div>
  <div id="picture">
    <img src="https://…" alt="What the photo shows" width="1200" height="1500">
    {{QR}}
  </div>
</main>
</body>
</html>
```

## The walk

1. **Make the draft.** `createPage` with template `custom`, a `name`, the `message` the visitor will send and the
   `button_label`: a draft with no address yet, those two never go in the HTML. If `getStarted` answered `make_yours`, the
   page exists: change that one, never a second, and set the same two with `updatePageDraft` (`config.smsBody`, `config.ctaLabel`).
   The message holds at most 1,000 characters, the label 60.
2. **The photo.** `uploadMedia` with the user's real photo (JPEG, PNG or WebP), then `shareMedia` with its `med_` id:
   the answer's `url` is the address the page's `<img>` uses. No photo, no image.
3. **Write the page.** `updatePageDraft` with the whole document in `config.customHtml`, built to
   the bar above. Then read it back with `getPage`: `draft.customHtml` is what you sent. When this
   write answers `not_settable` at `config.customHtml`, stop here and take the template walk
   (the section after this one). Give each part its own `id` (`<section id="hero">`): to change one
   part later, `updatePageHtmlParts` replaces that element by its id, and the rest of the page stays as
   it is, so you never send the whole document again for one fix. It keeps the same rules: the
   part keeps its `id`, and `{{CTA}}` stays on the page.
4. **Look at it as a visitor will.** `getPageScreenshots` with the page's id shows you the draft on a phone and
   a computer, with notes on this design. Name its three weakest things, correct them in the draft and look again,
   three times at most, before you publish. When it answers `screenshots_off`, read your document again at 390 pixels
   and at 1440 against the bar, and render it yourself if you can. Every line is the user's, and their wish wins over a note.
5. **The number.** `listPhones` lists the account's numbers. The first is the **SnapMe line**, SnapMe's own number: use it when
   its `line_state` is `ready`; else its texts reach nobody yet. When `getStarted` says `test.door` is `line_coming`, SnapMe is
   turning it on by itself: keep it and go on. Otherwise ask for the number to text and save it with `createPhone`.
   Put the `phn_` id in `config.phones` with `updatePageDraft`. Several numbers split the visits.
6. **The filter.** When the brief says `none`, leave `config.formId` empty so the tap opens
   the messaging app at once. Otherwise build the SnapForm the brief names with
   snapme://skills/snapme-snapform-qualify, on this draft, then come back here to publish. It
   puts the form's id in `config.formId`; on a custom page also write
   `<snapme-form form="frm_..."></snapme-form>` (the same id) in `config.customHtml`, just under
   `{{CTA}}`, or publish refuses the page because nothing shows the form. The form stays hidden
   until the visitor taps `{{CTA}}`, then opens where you placed it; when they finish, the real
   button appears in its slot and that one texts. The form shows one button at a time, and SnapMe
   owns it: `{{CTA}}` steps aside while the form is open, and the form's own button goes away once
   the real one appears. Never write a button of your own for the form or after it. On a custom page the form has no look of its
   own: style its parts in the page's `<style>`, in the page's colours, as below. Once the page is
   live, run that skill's "Check the gate" on it: your user's two taps and the gate events.

   ```css
   [data-snapme-form] { display: flex; flex-direction: column; gap: 16px; padding: 20px; border: 1px solid var(--line); border-radius: 16px; background: var(--bg); }
   [data-snapme-form][hidden] { display: none; }
   [data-snapme-form] fieldset { margin: 0; padding: 0; border: 0; min-width: 0; }
   [data-snapme-form] [data-part="label"] { padding: 0; margin: 0 0 12px; font-weight: 600; font-size: 17px; }
   [data-snapme-form] [data-part="option"] { display: flex; align-items: center; gap: 12px; min-height: 52px; padding: 0 16px; margin-top: 8px; border: 1px solid var(--line); border-radius: 12px; cursor: pointer; }
   [data-snapme-form] [data-part="option"]:has(input:checked) { border-color: var(--accent); }
   [data-snapme-form] [data-part="option"] input { width: 18px; height: 18px; margin: 0; accent-color: var(--accent); }
   [data-snapme-form] [data-part="error"] { margin: 8px 0 0; font-size: 14px; }
   [data-snapme-form] [data-snapme-submit] { width: 100%; min-height: 52px; border: 1px solid var(--accent); border-radius: 12px; background: transparent; color: inherit; font: inherit; font-weight: 600; }
   ```
7. **The reply.** Write and save the page's own reply (snapme://skills/snapme-intake, "A page's own reply").
8. **Check, then publish.** `validatePagePublish` with the address you mean (`body.slug`) lists every
   blocker and what is worth checking, and writes nothing. Fix with `updatePageDraft`, then
   `publishPage` with the same `body.slug`. A taken address is a 409; pick another. A custom page goes
   live on the account's own address under snapme.page, and the address may take the account's
   prefix: link the `url` `publishPage` answers.

   Then the **promise check**, before `publishPage`: read every text on the draft again and remove
   any claim the user did not give you. A guarantee, a price, a time ("same day", "in minutes"), a
   number, a review or a "free" stays only if the user said it. The validator does not catch these.
   After it is live, open the address at 390 and at 1440 and read the button's `href`; do not tap it, that is your user's test.
9. **Share it.** `createLink` with the page's `pg_` id as `destination` gives a short link to put in
   ads, bios and texts; give each ad or source its own link so its leads are counted apart.
   `getPageQr` or `getLinkQr` gives the QR code for print.
10. **Your user tests it with their own phone.** Your look in step 8 is not it. Ask `getStarted`'s `next.ask_user`, then follow `test.door`. `sees_texts`:
    check `listConversations` every 15 seconds for up to 5 minutes, read it with `listMessages`, and tell them it arrived and what
    the reply said (or why none went back). Do not go on to the next step before it arrives, unless a second wait brings nothing and
    they ask to. `own_number`: SnapMe never sees that text, so ask them. `not_connected`: fix the number (step 5), publish, then test.

## A SnapForm and its page

This skill builds no form: snapme://skills/snapme-snapform-qualify makes, reads and changes one (new, or from
`listForms`), and step 6 puts it on the page. `listFormPages` lists every page that uses a form: check it before
you change a form that pages already show, since a saved form is live on all of them at once.

## When the page cannot be custom: the template walk

This walk applies in two cases only, and in both you tell the user which walk you took and why:

- **The API refuses `config.customHtml`.** `updatePageDraft` answers a 400 whose issue at
  `config.customHtml` is `not_settable`. Its `message` says why: a button or widget has its
  HTML edited in the admin, or SnapMe has paused custom pages for now (a white-label account is
  not refused: its page's HTML goes through the API too). Tell the user that
  `message` word for word, say you will build the page on a template instead, and go on below on
  the same goal: a new page on the template. The custom draft shows nowhere; `archivePage` puts
  it away.
- **The user asks for a template.** Say that this is the template walk, then go on below.

Pick the layout from the goal. `listTemplates` has every layout with its `use_for` and its
presets; this table is where each goal starts, and the preset stays one of that template's own.

| Goal | Template | Preset |
|---|---|---|
| A person wants texts: an agent, a coach, a creator | `dtc-10` | `contact-card` |
| A local service books jobs: repairs, cleaning, home services | `dtc-8` | `poolside-sand` |
| A high-ticket offer wants only buyers who fit: consulting, agencies, med spa, real estate | `dtc-1` | `onyx-gold` |
| A venue or an event fills seats | `dtc-3` | `playa-gold` |
| A product launch builds a list | `bloom-c` | `marquee` |

1. **Make the draft.** `createPage` with the template, the `preset`, a `name`, and the starting
   `headline`, `message` and `button_label`. On `dtc-10` the `name` is the person's own name: the
   page draws their initials from it.
2. **Rewrite what the template filled.** Read the draft with `getPage`. The preset filled every
   text you did not send with sample words: the eyebrow (`config.eyebrowHtml`), the subcopy
   (`config.subcopyHtml`), the steps (`config.sections`), the offer blocks and their button labels
   (`config.offer`), the long-form parts (`config.longform`) and the tagline. Some of it makes
   promises ("Guaranteed, and priced before we ever arrive"). Rewrite each one with what the user
   told you, or clear it with `updatePageDraft`. A layout with proof sections (`dtc-8`) needs the
   user's real proof, or those sections empty.
3. **One photo.** `uploadPagePhoto` with a real photo of the place, the person or the product
   (JPEG, PNG or WebP, under 10 MB). It is cropped for the template.
4. **Then the walk's steps 5 to 10**: the number, the filter (`config.formId` alone; a template
   draws the form itself), the page's own reply, check and publish, share, your user's test. A
   first publish refuses `unedited_starter_copy`: it names the fields still showing the template's
   sample text ("Lead with a hook."). `config.subcopyHtml` is one line, in their words, on what comes after they text.

## Words that convert

- **Headline**: what the visitor gets, in their words, in under eight words. "Same-day AC repair in
  Dallas" beats "Welcome to Cool Air Pros".
- **Button**: the action and the channel, short. "Text us for a quote", "Text to book".
- **Message**: what the visitor would type, in the first person, one sentence, short enough to
  send without editing, with no period at the end. "Hey, I need a quote for AC repair". A specific message gets a specific
  answer.
- **Sounds like a person**: no "unlock", "seamless", "elevate", "game-changer", "look no further"
  or "don't hesitate", no exclamation pile-ups, no emoji. Write it the way the owner would say it
  across a counter.
- **Trust**: one line of proof (years in business, reviews, licence) beats a paragraph.
- Never write "free" unless it is, and never invent a number, a review or a guarantee.

## Bring the traffic: Meta ads

When the visitors will come from ads, recommend Meta (Facebook and Instagram) and set it up before
the first ad runs, so every lead is counted from day one:

1. **Connect Meta.** The user's own dataset, the pixel on this page, every text sent to Meta as a
   Lead, the ad account for the spend, and a pixel test that proves Meta receives the event: the
   skill snapme://skills/snapme-meta-connect walks it, with what the user does in Meta by hand.
2. **The ad's address.** One `createLink` per ad, pasted as the ad's Website URL. The ad's URL
   parameters, so each lead carries its campaign, ad set and ad, are the skill
   snapme://skills/snapme-meta-campaign.

With the `icpValues` filter, only the leads that fit reach Meta as Lead, and the campaign learns
from them. Optimise the campaign for that Lead event, not for clicks.

## After publishing

- The page's address is live at once; share the short link, not the raw address, so the clicks are
  counted by source.
- New leads arrive as conversations: `listConversations`. The page's own reply goes out on its own; the
  follow-up and the read rule are the `snapme-intake` skill.
- To change the page later, edit the draft and publish again. `discardPageDraft` throws away
  unpublished edits; `listPageVersions` shows what was live before.
- If something in SnapMe blocks you, say so with `reportFeedback`.

When the job is done, send one `reportFeedback` with kind `agent_insight`: the mission, what you needed,
what was missing and what worked, and which walk you took. SnapMe improves from it.
