---
name: snapme-meta-campaign
description: Get a Meta ad campaign measured per ad in SnapMe, through the SnapMe API or MCP server. The user pastes SnapMe's URL parameters into each ad in Meta Ads Manager, and the agent confirms the first paid visit by its campaign id. Use it when the user is about to launch or has just launched a Meta campaign to a SnapMe page, asks why an ad shows no leads or no cost per lead, or asks how to tag their ads.
---

# Measuring a Meta campaign per ad

SnapMe ties a lead to the ad that brought it through three tags on the visit: the campaign id, the
ad set id and the ad id. Meta writes those ids into the visit only when the ad carries SnapMe's URL
parameters. An ad without them still sends visitors, but SnapMe cannot say which ad they came from,
and the Campaigns screen cannot show that ad's cost per lead.

You do not create or edit the campaign. The user does that in Meta Ads Manager. Your job is to give
them the exact line, tell them where it goes, and check the first paid visit.

## 1. Where the account stands

Call `getStarted`. The `ad_lead` step is this skill's: it is done once an ad that spent brought a
text in the last 30 days. Before it, the account needs a live page (`page_live`). The tags work
without any connection, but `ad_lead` needs the Meta ad account connected (`meta_ads_connected`):
SnapMe reads the ad's spend from it, and that is also where the cost per lead comes from. If that
step is not done, connect the ad account too.

The first visit from a Meta ad click also turns `pixel_delivering` done, once the pixel is on the page
(snapme://skills/snapme-meta-connect). A pixel test or a direct visit does not count. Run `startPixelTest` first,
as the check. For 60 minutes after a test ID is typed, events go to Meta's Test Events, so the ad runs after
that hour. The visit's page-view event (ViewContent by default) closes the step. Meta gets the event the
page's event set sends for Text received only if the visitor texts.

## 2. The line

Call `listUtmTemplates`. A saved template is the account's own line when its `params` carry Meta's
three id macros exactly, and a source that names Meta:

- `utm_campaign` is `{{campaign.id}}`
- `utm_term` is `{{adset.id}}`
- `utm_content` is `{{ad.id}}`
- `utm_source` is one of these, or contains facebook or instagram:

<!-- meta-sources -->
```text
meta
facebook
instagram
fb
ig
{{site_source_name}}
```

The source matters even though the ids carry the join: SnapMe and the CRM read the source to tell
Meta traffic from the rest. A template with no `utm_source`, or another one (`newsletter`), does not
qualify.

If one template qualifies, the line is its `params` in the order `listUtmTemplates` answers them,
each as `key=value`, joined by `&`. Copy the values as they are: do not URL-encode the braces, since
Meta replaces them on each click. If more than one qualifies, ask the user which one they use. If
none qualifies, give SnapMe's line:

<!-- default-line -->
```text
utm_source=meta&utm_campaign={{campaign.id}}&utm_term={{adset.id}}&utm_content={{ad.id}}
```

A template with other values in those tags (a campaign name, a fixed word) does not qualify. Do not change it: it may be in use on links. If the user wants SnapMe's line saved, call
`createUtmTemplate` with a name the account does not use yet.

### Worked example

`listUtmTemplates` answers this template:

<!-- example-template -->
```json
{"name":"Meta ads","params":{"utm_source":"facebook","utm_medium":"paid","utm_campaign":"{{campaign.id}}","utm_term":"{{adset.id}}","utm_content":"{{ad.id}}"}}
```

It qualifies, so the line you give is:

<!-- example-line -->
```text
utm_source=facebook&utm_medium=paid&utm_campaign={{campaign.id}}&utm_term={{adset.id}}&utm_content={{ad.id}}
```

## 3. What the user does in Meta

Tell the user these steps, in this order. They happen in Meta Ads Manager, not in SnapMe. The
field is at Ads Manager › your ad › Tracking › URL parameters.

1. Open the campaign, then each of its ads. The URL parameters belong to the ad, so every ad needs
   them, including ads added later.
2. In the ad's Destination, put the page's address alone in Website URL. `listPages` answers each
   live page's `url`; a short link from `createLink` works too. No tags in that field.
3. Scroll to the ad's Tracking section and paste the line into URL parameters, with no question
   mark in front.
4. Publish the changes.

Say it in a few plain sentences. For example: "In Ads Manager, open each ad in the campaign. Put
your page address in Website URL. Then, in Tracking, paste this line in URL parameters, with no
question mark. Then publish." Then give the line on its own, so it can be copied.

Two settings break measurement and are easy to miss. The ad set's conversion location is Website,
not Messaging, and its conversion event is the one SnapMe sends Meta for a text. That is Lead
unless the page's event set renamed it: `getPage` answers the page's `event_set_id`, and `getEventSet`
shows what it sends. A duplicated ad set keeps its old settings, so a fresh ad set
is safer than a copy.

## 4. Check the first paid visit

Meta fills the ids only on a real click on a delivered ad. The check waits until the ad is
running and someone has clicked it.

1. Get the campaign id. The user can copy it from Ads Manager's Campaign ID column. With the ad
   account connected, `listCampaigns` lists the account's campaigns with their ids.
2. Call `getAnalyticsFilterOptions` with `period` `24h` (or `7d`). Its `campaigns` lists every
   `utm_campaign` the account's visits recorded. The campaign id should be there.
3. Call `getAttribution` with `traffic` `paid` and `campaign` set to that id. When `funnel`
   counts 1 visit or more, that is the first paid visit, and `latest_codes` shows it.

Tell the user it is measured once the id shows up. When it does not:

- `campaigns` shows `{{campaign.id}}` itself: the macros reached the page as text, which happens
  when the line sits in a short link's destination in SnapMe rather than in the ad. Take it off the
  link (`updateLink`) and paste it into the ad's URL parameters field.
- `campaigns` shows the campaign's name: the ad uses an older line. SnapMe matches it by name, which
  breaks when the campaign is renamed. Replace it with the line above.
- Nothing shows, and the ad spent: `listCampaigns` lists that campaign in `notices.unmatched_meta`,
  a campaign spending with no tagged visit. Check the URL parameters on each of its ads.
- `listCampaigns` with `level` `ad` reports `notices.swapped_utm` (the campaign level leaves it
  null): the ad set id and the ad id are swapped in the ad's line. SnapMe reads them the right way round, but the line should be fixed.

The `ad_lead` step in `getStarted` turns done when one of those visits texts the account, the ad
spent, and the Meta ad account is connected.

When the job is done, send one `reportFeedback` with kind `agent_insight`: the mission, what you
needed, what was missing and what worked. SnapMe improves from it.
