---
name: snapme-meta-connect
description: Connect the user's own Meta to SnapMe, through the SnapMe API or MCP server - their dataset with its Conversions API access, the pixel on the page, every text sent to Meta as a Lead, their ad account through a system user and an app of their own business - and finish on a pixel test that shows Meta receiving the server event. Use it when getStarted shows pixel_connected, lead_mapping, meta_ads_connected or pixel_delivering not done, when the user asks to connect Meta, the pixel, the Conversions API or the ad account, or when Meta refuses what they pasted.
---

# Connecting the user's Meta

When Meta is connected, every text a page brings in reaches Meta as a Lead from SnapMe's server,
and each ad's spend sits beside the leads it brought. Meta's ads then learn from real leads, not
from clicks.

Everything here lives in the user's own Meta business: their dataset, their system user, their app.
SnapMe keeps each access token on its server and never shows it again. Meta shows each token once,
so the user copies it as soon as it appears. Never repeat a token back to the user, and never write
one into a file, a note or a message: pass it to the operation and let it go.

The user does the Meta part by hand. Your job is to tell them each step in Meta's own words, call
SnapMe with what they paste, and prove it works.

## 1. Where the account stands

Call `getStarted`. Four of its steps are about Meta:

- `pixel_connected`: the account has a Meta pixel connection.
- `lead_mapping`: a live page's event set sends Text received to Meta as Lead.
- `meta_ads_connected`: the account has a Meta ad account connection.
- `pixel_delivering`: a visit from a Meta ad click sent its event to Meta in the last 7 days. This skill
  gets it ready; it ends with the first ad, in the skill snapme://skills/snapme-meta-campaign.

The pixel test at the end needs a live page (`page_live`). If there is none, build one first with
the skill snapme://skills/snapme-page-builder.

Call `listConnections` before creating anything. A `meta_pixel` or `meta_ads` connection may
already be there; `status` says whether it works. Do not connect the same dataset twice.

## 2. What the user needs in Meta

- A business portfolio that owns the ad account and the dataset, and a person who is an admin of
  that business. When an agency's or a client's business owns them, that business's admin does the
  steps in Meta.
- Meta renamed Pixel to Dataset. A Pixel ID and a dataset ID are the same number.

## 3. The pixel

Tell the user these steps, in Meta's Events Manager:

1. The dataset ID: Events Manager → Data sources → your dataset. It is the number under its name.
2. The access token: Events Manager → Data sources → your dataset → Settings → Conversions API → Generate access token.
   Meta shows the link only to people with developer privileges for the business; if it is
   missing, someone with those privileges generates the token.
3. The test ID: Events Manager → Data sources → your dataset → Test Events. Meta shows a test ID
   there that starts with TEST.

Then call `createConnection` with `kind` `meta_pixel`, `name`, `dataset_id`, `access_token` and
`test_event_code`. The `name` is required: one the user will recognise. By default it sends four
events: the page viewed, the button tapped, the text received and
the sale (Closed, sent as Purchase) when a lead is marked Won. Tell the user the sale is on; to keep
it off, add `stages`, where `close` has `fire` set to false. The answer is the connection,
with its `id` and the token's last four characters as `credential_hint`. The account's first pixel becomes its
default, and the default event set starts sending through it at once.

Add the test ID now. `startPixelTest` refuses a pixel without one (`no_test_code`), and
`updateConnection` cannot add it later. For a pixel that is already connected without one, the
user pastes the test ID in SnapMe's admin, on that pixel's connection, in the field whose hint
reads "From Events Manager → Test Events."

For 60 minutes after a test ID is typed, every live event of that pixel also carries it, so Meta
shows those events on the Test Events tab. After that hour they reach Meta without it. Meta's docs
keep a test ID for testing only, so the ads start after that hour.

A quick proof before the full test: `sendConnectionTestEvent` with `event_name` `Lead` and
`test_event_code`. Meta's answer proves the token, the dataset and the right to write in one step,
and the event shows on the Test Events tab. When `ok` is false, `message` is Meta's own words.

## 4. Put the pixel on the page

Call `updatePageOperation` with `connection_id` set to the pixel connection's `id`. It is live at
once, with no publish. A page made before the pixel does not get it on its own, and the pixel
test refuses a page without it (`page_not_attached`). `listPages` gives the page's `id`.

## 5. Every text goes to Meta as a Lead

`getPage` answers the page's `event_set_id`. `getEventSet` shows the set's `pixel`, by name, and
its `meta`, keyed by event key. Text received is the key `inbound`. It should fire and send
`Lead`. If it sends nothing, or another event, call `updateEventSet` with `meta`. The map you
send replaces the whole map, so send every entry `getEventSet` answered, with only `inbound`
changed.

When the set's `pixel` is null, or names another pixel, the user attaches this pixel to that event
set in SnapMe's admin, on its Tracking screen. The API cannot attach it. `lead_mapping` turns done
once a live page's set sends Text received as Lead through its pixel.

## 6. The ad account

The spend comes from the ad account, read with a token from a system user of the user's business.
The token is made through an app of that business, so it belongs to the user, not to SnapMe. Tell
the user these steps, in Meta's Business Settings → Users → System users:

1. Add a system user. Give it a name (SnapMe, for example) and the role Employee or Admin, then
   create it.
2. With it selected, Assign assets: the ad account, with View performance. Then the business's app,
   with Manage app.
3. Generate token: choose the app, choose the expiry, tick ads_read, and generate it. If Meta offers
   a token that never expires, take it: an expiring one stops the spend on its date, and the user
   generates and connects a new one then. Copy it at once; Meta shows it once.

If the token dialog offers no app, there are two reasons. The app is not assigned to this system
user: go back to step 2 and assign it with Manage app. Or the business has no app yet:
a person with a Meta developer account creates one at developers.facebook.com/apps/creation/ and
connects it to this business portfolio at its Business step, then step 2 assigns it.

Call `discoverConnection` with `token` set to the system user's token. Its `ad_accounts` are the
ad accounts it reaches (act_…). Ask the user which one runs the ads, if there is more than one.
It is limited per minute, so call it once.

Then call `createConnection` with `kind` `meta_ads`, `name`, `ad_account_id` and `access_token`.
The `name` is required here too. SnapMe asks Meta first, and nothing is saved when Meta refuses:

- At `access_token`: the token expired, or it lacks ads_read. Generate a new one with ads_read.
- At `ad_account_id`: the token does not reach that ad account; the message names the ones it
  reaches. In System users → the system user → Assign assets, add the ad account with View
  performance.
- Meta blocked the token for that ad account: the business has not approved the app yet. A
  business admin approves the app's request in Business Settings → Accounts → Apps (or Requests).

`meta_ads_connected` turns done once the connection exists. `listCampaigns` then shows each
campaign's spend.

## 7. The pixel test

This is how the job ends: Meta receiving a server event from the user's page.

1. Call `startPixelTest` with `id` set to the pixel connection's `id`, and `page_id` set to the
   page. It answers a `token`, a `url`, the same `url` as a QR code in `qr_svg`, and `expires_at`,
   15 minutes away.
2. The user opens the `url` on a real phone, in a normal browser tab, not a link preview or a QR
   scanner's built-in viewer. Give the `url` on its own so it can be copied.
3. Call `getPixelTest` with the same `id` and the `token` every few seconds. Its `steps` land in
   this order: `page_loaded` (the page loaded), `visit_confirmed` (the visit counted as a person),
   `pixel_fbp` (Meta's script set its cookie), `ad_click_recorded` (the visit recorded as an ad
   click) and `meta_received` (Meta took the server event).

Each step's `status` is `pending`, `done`, `skipped`, `failed` or `not_reached`. A failed step
stops the chain, and its `message` says why and what to do. `pixel_fbp` is skipped when the browser
pixel is off for this connection, and the test still passes. If the test expires, start a new one.

The test passes when `meta_received` is `done`. Tell the user Meta has it, and that the event is on
the Test Events tab in Events Manager.

`pixel_delivering` does not turn done from a pixel test, and not from a direct visit: Meta gets an
event only from a visit that came from a Meta ad click. Run `startPixelTest` first, as the check.
For 60 minutes after a test ID is typed, events go to Meta's Test Events, so the ad runs after
that hour. Then an ad pointing at the page's link brings a visit, and its page-view event
(ViewContent by default) closes the step. Meta gets the event the page's event set sends for
Text received (section 5) only if the visitor texts. The skill
snapme://skills/snapme-meta-campaign tags that ad.

## Next

Before the first ad runs, each ad needs SnapMe's URL parameters, so every lead shows the campaign,
the ad set and the ad it came from: the skill snapme://skills/snapme-meta-campaign.

When the job is done, send one `reportFeedback` with `kind` `agent_insight` and `insight`, an object
(not a string) with the `mission`, what you `needed`, what was `missing` and what `worked`. SnapMe
improves from it.
