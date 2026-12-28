---
name: snapme-campaign-decision
description: Compare 2 to 6 Meta campaigns or ads on the cash they brought back, through the SnapMe API or MCP server, and turn SnapMe's answer into a decision. It checks what spend SnapMe is missing, reads the verdict and its stress tests to the user in plain words, goes through the moves and their judge dates, makes a decision brief and hands over its link. Every number is SnapMe's, and SnapMe changes nothing on Meta. Use it when the user asks which campaign or ad to keep, grow or cut, wants a brief for a client or a call, or a link to send.
---

# A campaign decision, from SnapMe's numbers

SnapMe reads each Meta campaign or ad from spend to cash: Meta's spend, the people who texted, the
calls booked, the CRM's sales and their cash, and the cash back per 1 spent. `compareCampaigns` puts
2 to 6 of them side by side, tests the order, says whether it holds, and proposes moves, each with
the day it is judged and how. A decision brief freezes that answer, and its link shows it to people
who have no login.

Your job is to carry SnapMe's answer to the user in plain words, agree with them what to do, and
hand over the link. You bring the words. SnapMe brings every number.

## The rules

- **Every number is SnapMe's.** Say a number only as SnapMe's answer gives it: a cell's `display`,
  a stress test's `label` and `detail`, the verdict's `headline` and `because`. Never compute, add,
  convert or round one, and never restate one in other words ("about double", "most of it"). A cell
  whose `value` is null reads "no data", never 0. When the user asks for a figure SnapMe does not
  give, say so.
- **Say "too early" and "too close" when SnapMe does.** A verdict `kind` of `too-early` or
  `too-close` is the answer, not a gap to fill: say it in those words, then what SnapMe says would
  settle it (`because`, the moves and their `judgeOn`). Never name a winner the verdict does not.
  `no-cash`: there is no cash to judge on; say why (`notices`, and `crmConnected` in
  `reconciliation`). `not-comparable`: say why and stop.
- **SnapMe changes nothing on Meta.** A move is the user's to make in Ads Manager, or their
  client's (`who`). Never say a budget changed, an ad was paused or a campaign moved, and never
  promise that one will, because of a call you made.
- **Confirm every write.** Before `createDecisionBrief`, `updateDecisionBrief`,
  `refreshDecisionBrief`, `shareDecisionBrief` and `revokeDecisionBriefShare`, say what it will do
  and wait for the user's yes.
- **A link shows the money.** Anyone who has it sees the brief's ad spend and revenue. Say so before
  you make one, and read the answer's `warning` back.
- **The link is shown once.** `shareDecisionBrief` answers its `url` once, and SnapMe keeps no copy
  it can read. Give it to the user straight away and say it cannot be shown again. A lost link is
  revoked and a new one made.

## The walk

1. **Pick the campaigns.** `listCampaigns` lists them (`level` `campaign`, or `ad` to compare ads;
   `period` `custom` with `from` and `to` for a window). Agree with the user 2 to 6 rows of one
   level, and the window. Take the money from the comparison (step 3), not from this list: the
   list credits sales to `latest_code` unless told otherwise, and the comparison reads more.
2. **Say what is missing, before any number.** `getSpendCoverage`. For each ad account, a `token`
   whose `state` is `expired` means Meta cannot be read live: spend comes from the spend store up to
   `last_stored_day`, and the days after it are not stored. Tell the user which account, since when
   (`failing_since`), what Meta answered (`reason`), and that the comparison will fill those days at
   each ad's usual spend and mark them estimated. Reconnecting the token is the fix
   (snapme://skills/snapme-meta-connect). `configured` false: no Meta ad account is connected, so
   there is nothing to compare yet.
3. **Compare.** `compareCampaigns` with `ids` (comma-separated, as `listCampaigns` gave them),
   `level`, the window (`from` and `to`, or `period`) and `credit`. `first_text`, the default, gives
   each sale to the ad of the person's first text; `latest_code` gives it to the last ad they came
   back through. Then say the answer's own gaps first: `notices`, a `spendSource` of `stored` or
   `mixed`, `partialAccounts`, each `coverage` entry's `missingDays`, and every cell whose `basis` is
   `estimated`, `partial` or `missing`.
4. **Read the verdict out loud.** In this order:
   - the verdict: its `headline` and `because`, then its `caveat` when there is one;
   - the stress tests, `stress`: what each one tried (`label`, and `detail` when there is one) and
     whether it `flips` the order. Say plainly which doubts would reverse the answer (`flipsWhen`)
     and that the others leave it standing. With `stressSkipped`, say why the tests did not run;
   - inside each campaign (at `level` `campaign`): each row's `ads`, with their `shareOfSpend` and
     their cash back per 1 as `cashPerDollar`'s `display` gives it, and the moves that name an ad
     (its `id` in a move's `targetIds`). The ads to double down on are those of the campaign a move
     grows, less any ad a move names as a drain, which is fixed first. Never rank ads on your own
     reading of these numbers: to rank them, compare them with `level` `ad`, which gives its own
     verdict.
5. **Go through the moves.** For each of `moves`: its `title` and `why`, who acts (`who`:
   `strategist` or `client`), the day it is judged (`judgeOn`) and how (`check`), and its
   `guardrails`. Ask which moves to keep, what to reword, any move of the user's own, and whether
   each judge day suits them. Nothing is written yet.
6. **Make the brief.** With the user's yes, `createDecisionBrief` with the same request as step 3,
   a `title` if they want one, and an Idempotency-Key. SnapMe reads the comparison again itself and
   freezes it in `snapshot`; the body takes no number (one is refused with 400 `number_not_input`).
   If the brief's `verdict` `kind` is not the one you read, the numbers moved since step 3: say so,
   and read the answer again from `snapshot`.
7. **Set the judge dates.** Before the link, because a version with a link never changes (409
   `brief_shared`). `updateDecisionBrief` with `moves`: every move of the brief, in its order, each
   with its `id`, `text`, `why`, `judge_on` and `check` as step 6 answered them, changing only what
   the user agreed. A move left out is dropped. The user's `title`, `answer`, `questions` and `notes`
   go in the same call. When SnapMe's dates suit the user and nothing is reworded, skip this call.
8. **Share.** Confirm with the user, tell them that anyone with the link sees the ad spend and
   revenue, and offer a `passcode` (they tell it to the reader another way than the link) and an
   `expires_in_days` (30 when left out, 90 at most). Then `shareDecisionBrief` (no Idempotency-Key:
   its answer is the link) and give the `url` and the `warning`, once.

After the link:

- `getDecisionBrief` shows each link's `state`, `views` and `last_viewed_at`: how many times it was
  opened, never who. `listDecisionBriefs` lists every version.
- To change anything once a link exists, `refreshDecisionBrief` makes the next version with the
  numbers read again and the words carried over; `updateDecisionBrief` that one, then
  `shareDecisionBrief` it. Every older link keeps showing its own version.
- `revokeDecisionBriefShare` ends a link at once; the brief and its other links stay.
- On a judge day, `refreshDecisionBrief` reads the numbers again, and each move is judged by its
  `check`, in SnapMe's words.

## Worked example: two campaigns

Spring Offer (`238500000000101`) against Free Consult (`238500000000102`), both fictional, from 1 June to
18 November 2026, each sale to the person's first text. Ids only: every number comes from SnapMe's answers.

<!-- example-calls -->
```json
[
  {"tool": "callRead", "operation": "listCampaigns", "input": {"level": "campaign", "period": "custom", "from": "2026-06-01", "to": "2026-11-18"}},
  {"tool": "callRead", "operation": "getSpendCoverage", "input": {}},
  {"tool": "callRead", "operation": "compareCampaigns", "input": {"ids": "238500000000101,238500000000102", "level": "campaign", "from": "2026-06-01", "to": "2026-11-18", "credit": "first_text"}},
  {"tool": "callWrite", "operation": "createDecisionBrief", "input": {"body": {"ids": "238500000000101,238500000000102", "level": "campaign", "from": "2026-06-01", "to": "2026-11-18", "credit": "first_text", "title": "Spring Offer against Free Consult"}, "idempotency_key": "spring-consult-brief"}},
  {"tool": "callWrite", "operation": "updateDecisionBrief", "input": {"id": "<the brief's id>", "body": {"moves": "<every move of the brief, in its order: id, text, why and check as it answered them, judge_on the day the user agreed>"}, "idempotency_key": "spring-consult-dates"}},
  {"tool": "callWrite", "operation": "shareDecisionBrief", "input": {"id": "<the brief's id>", "body": {"expires_in_days": 14, "passcode": "<the passcode the user picked>"}}}
]
```

Six calls to the link. After the second you tell the user which spend is missing; between the
third and the fourth you read them the verdict, the stress tests, the ads inside each campaign and
the moves, and agree the judge days: steps 4 and 5 make no call. The fifth call is there only when
a day or a word changes.

When the job is done, send one `reportFeedback` with kind `agent_insight`: the mission, what you
needed, what was missing and what worked. SnapMe improves from it.
