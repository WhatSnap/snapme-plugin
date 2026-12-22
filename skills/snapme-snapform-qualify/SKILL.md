---
name: snapme-snapform-qualify
description: Build a SnapForm, the short questions before a SnapMe page's button, that keeps out the leads the business does not want, through the SnapMe API or MCP server. It asks who is not a fit, turns each no into an exit (the lead leaves before texting) or a fit condition (the lead texts, but Meta does not count them as a lead), builds the questions and their branches, attaches the form to the page and reads the gate events. Use it when the user gets leads they cannot serve, wants to qualify leads before they text, or asks for questions before the button.
---

# A SnapForm that filters

A SnapForm is one to three taps between the page's button and the messaging app. The visitor
answers, and then the text they send is written for them. Each question costs taps, so a SnapForm
earns its place only by keeping out leads the business does not want. Your job is to find those
leads and stop them in the fewest questions.

## 1. Where the account stands

Call `getStarted`. The `form_page_text` step is done once a live page with a SnapForm gets a text.
The form goes on a page: if the account has none, build it first (snapme://skills/snapme-page-builder).
A draft is enough; page-builder sends you here at its step 6 and publishes at its step 7.

Then `listPages` and `getPage` for the page. `live` is what visitors see, and `draft` is there only
when the page has unpublished edits: read `config.formId` in `draft` when there is one, else in
`live`. With a `formId`, the page already has a SnapForm: `getForm` shows it, and you change it
rather than build a second one. `listForms` shows
the account's other forms; reuse one that already asks the right questions.

## 2. Ask who is not a fit

Ask the user one question before you build anything:

> **Who is not a fit?** Which leads text you now that you cannot help, or would rather not get?

Typical answers are a place they do not serve, a job they do not take, a budget too small, or
someone who is "just looking". Ask one follow-up at a time until each no is concrete. Then sort
each no into one of two kinds:

- **A hard no** (the business cannot serve them): an exit. The option carries an `exitUrl`. A
  lead who picks it sees a short panel with that link and leaves; no text is sent and no lead is
  made. Use it for a place outside the area or a job they never do.
- **A soft no** (the business can serve them, it just prefers others): a fit condition. The
  question lists its fit answers in `icpValues`. Every lead still texts, but only a lead whose
  answers are all fit answers is sent to Meta as a lead, so Meta's ads learn to find more of them.
  Use it for budget, size and timing, on a page that runs Meta ads.

If there is no no at all, the page needs no SnapForm. Say so and stop: a form with nothing to
filter only costs leads.

Say back to the user, in two sentences, which questions you will ask and what each wrong answer
does. Then build.

## 3. The questions

- One question per no, and no more than two on the path most leads take. Three only when a skip
  keeps most leads at two.
- Each filtering question is a `choice` with two to six `options`. Free text (`text`) filters
  nothing; leave it out.
- Write the question as the business would ask it out loud, short and plain: "Where is the house?",
  not "Please select your service location". Options are the lead's own words.
- `key` is a short lowercase name (`area`, `budget`). Call `listFields` first: if the account
  already has a field for the question, use its key, so the CRM gets the answer under the name it
  knows.
- `required` true on every filtering question, or a lead can pass it blank.
- Set `layout` to `steps`: one question per screen, with Back. Skips work only in `steps`.

Each option does exactly one thing:

- **continue** to the next question (the default);
- **skip** with `skipTo`, the `key` of a later question, so an answer jumps past a question that
  does not apply to it. A skip only goes forward;
- **exit** with `exitUrl`, an https link. `exitLabel` is the link's words ("Find a pro near
  you"), and `exitHeadline` and `exitIntro` say why in one line each, for every exit of the
  form. The link is a page the user names: a partner, a list of other providers, a page that
  explains what they do not take. Never invent one. Their own home page is the last resort: it
  carries their number, so a lead sent there can still call. Say so, and ask for a better link.
  An `exitUrl` that is not https is dropped, and the option continues instead. A business with no
  https page at all cannot have an exit: make that no a fit condition instead.

An exit option is never a fit answer, and every value in `icpValues` is one of that question's
option values, exactly as written. A fit answer keeps 40 characters, so keep the values of a
question with `icpValues` to 40 characters or fewer.

`finalHeadline` and `finalIntro` are the last screen, where the text is ready and the button
opens the messaging app. Keep them to a few words.

The button's message is the page's (snapme://skills/snapme-page-builder). An answer can go into it
as `{{key}}` only when every option reads right in that sentence: a lead who does not fit sends it
too. When in doubt leave it out; the answers reach the contact either way.

## 4. Build and attach

1. `validateForm` with the `config`. Fix every error, and fix these warnings too, because the
   form saves with them and its fit condition can never pass, so Meta gets no lead at all:
   `FORM_ICP_NOT_AN_OPTION` (a fit answer that is none of the options) and
   `FORM_OPTION_TOO_LONG_FOR_FIT` (an option longer than a fit answer keeps).
2. `createForm` with `name` and `config`, and an `Idempotency-Key`. The rules tidy rather than
   refuse, so read the answer's `config`: every `exitUrl` and `skipTo` you sent must still be
   there. One that is gone was wrong (not https, a skip backwards or to a missing question). The
   answer's `warnings` must not hold either warning above.
3. `updatePageDraft` with `config` `{"formId": "frm_..."}`. To change a form the page already has,
   `updateForm` instead: pages that use it show the change at once, so check `listFormPages` first.
   When another page uses it and the change is for this page only, `duplicateForm` and point this
   page at the copy. On a custom page (template `custom`) `config.formId` alone is not enough:
   publish refuses the page, because its own HTML shows nothing of the form. Also write
   `<snapme-form form="frm_..."></snapme-form>` (the same id) in its `config.customHtml`, just under
   `{{CTA}}`, and style the form there, as snapme://skills/snapme-page-builder says at its step 6.
4. `validatePagePublish`, then `publishPage`. The page's `formId` changes only on publish. When
   page-builder sent you, go back to its step 7 instead: it publishes, and then you come back here
   for step 5 and section 5 on the live page.
5. `listFormPages` shows the page. `getPage` shows the `formId` in the live config.

**A SnapForm as HTML.** `getFormCode` answers a whole SnapForm as HTML. What only the canvas runs (a
branch, an exit, a fit answer, a screen's own words) shows there as a read-only comment, and
`canvas_only` lists it. Edit the text, the options and the order, check with `validateForm`, then
save with `updateForm` (`config.html`, with `form_id` on the check). A save that would remove a
question or an answer holding one of those rules is refused (409 `form_code_drops_rules`), naming
each. Ask the user first; only then send `dropRules: true`. To change a rule itself, send the whole
`config` to `updateForm`.

## 5. Check the gate

Ask the user to open the page on their phone and tap through twice: once with a wrong answer and
once with a right one. The wrong one must end on the exit panel, with no messaging app. The right
one must end on the final screen and open the app with the text written.

Then read the gate events with `listEvents` and the page's `page_id`:

- `gate_open`: the questions were opened.
- `gate_pass`: every question was answered and the button was reached.

An exit shows a `gate_open` with no `gate_pass` and no text after it. Over time,
`getEventsSummary` with `type` `gate_open` and then `gate_pass` gives the share that passes: if
almost nobody passes, a question is too hard or an exit catches good leads, and you tell the user.
Bots and test events are left out of both.

A fit condition shows nowhere in the gate events: every lead passes and texts. Its effect is in
Meta, where only fit leads arrive as leads. For that the page needs its Meta pixel and the lead
event (snapme://skills/snapme-page-builder, Bring the traffic).

## Worked examples

All three are fictional. The links are placeholders: use the ones the user names.

<!-- examples -->
```json
[
  {"filter":"exit","business":"Harbor Lawn Care","said":"We mow lawns in Tampa and St. Pete. People from Orlando keep texting us.",
   "form":{"layout":"steps","fields":[
     {"key":"area","label":"Where is the lawn?","type":"choice","required":true,"options":[
       {"value":"Tampa"},{"value":"St. Petersburg"},
       {"value":"Somewhere else","exitUrl":"https://harborlawn.example.com/other-areas","exitLabel":"See lawn pros near you"}]}],
    "exitHeadline":"We only mow lawns in Tampa and St. Pete","exitIntro":"This list has good people in other areas",
    "finalHeadline":"Your text is ready"}},
  {"filter":"icp","business":"Northstar Advisory","said":"We sell a growth program to founders. Under 20k a month it is too early for them, and we run Meta ads.",
   "form":{"layout":"steps","fields":[
     {"key":"revenue","label":"What does the business bring in a month?","type":"choice","required":true,
      "options":[{"value":"Under $20k"},{"value":"$20k to $100k"},{"value":"Over $100k"}],"icpValues":["$20k to $100k","Over $100k"]},
     {"key":"start","label":"When would you want to start?","type":"choice","required":true,
      "options":[{"value":"This month"},{"value":"In 1 to 3 months"},{"value":"Just looking"}],"icpValues":["This month","In 1 to 3 months"]}],
    "finalHeadline":"Your text is ready"}},
  {"filter":"skip","business":"Ridgeline Roofing","said":"We fix leaks and replace roofs. We do not do gutters. For a new roof we need to know how old it is.",
   "form":{"layout":"steps","fields":[
     {"key":"job","label":"What do you need?","type":"choice","required":true,"options":[
       {"value":"A leak fixed","skipTo":"when"},{"value":"A new roof"},
       {"value":"Gutters only","exitUrl":"https://ridgeline.example.com/gutters","exitLabel":"Gutter pros we trust"}]},
     {"key":"roofage","label":"How old is the roof?","type":"choice","required":true,
      "options":[{"value":"Under 10 years"},{"value":"10 to 20 years"},{"value":"Over 20 years"},{"value":"Not sure"}]},
     {"key":"when","label":"When do you need it done?","type":"choice","required":true,
      "options":[{"value":"This week"},{"value":"This month"},{"value":"Just getting prices"}]}],
    "exitHeadline":"We don't do gutter work","exitIntro":"These folks do and they're good",
    "finalHeadline":"Your text is ready"}}
]
```

In the roofing form, a leak skips the roof's age, a new roof asks it, and gutters leave on the
exit panel without texting.

When the job is done, send one `reportFeedback` with kind `agent_insight`: the mission, what you
needed, what was missing and what worked. SnapMe improves from it.
