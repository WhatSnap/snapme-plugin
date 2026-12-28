# SnapMe for Claude Code

SnapMe's official Claude Code plugin. It lets Claude build SnapMe landing pages, forms and short links, and read your leads and stats.

## What it installs

- **SnapMe's MCP server** (`https://app.snapme.link/api/v1/mcp`). You approve it once in your browser, and with an agency that covers every account you work on there. There is no API key.
- **SnapMe's skills**, which teach Claude how SnapMe pages, forms and Meta measurement work:
  - `snapme-answer-leads`: Answer an account's leads from your own agent, through the SnapMe API or MCP server - hear each text a lead sends through a webhook, read the conversation, reply on the SnapMe line they texted, and stop on a conversation the moment a person from the team answers it. Use it when asked to let an agent, a bot or an assistant answer leads.
  - `snapme-campaign-decision`: Compare 2 to 6 Meta campaigns or ads on the cash they brought back, through the SnapMe API or MCP server, and turn SnapMe's answer into a decision. It checks what spend SnapMe is missing, reads the verdict and its stress tests to the user in plain words, goes through the moves and their judge dates, makes a decision brief and hands over its link. Every number is SnapMe's, and SnapMe changes nothing on Meta. Use it when the user asks which campaign or ad to keep, grow or cut, wants a brief for a client or a call, or a link to send.
  - `snapme-intake`: Set up and tune what SnapMe texts a new lead on its own - the intake reply after their first text and the one follow-up if they go quiet - and read the conversation window, through the SnapMe API or MCP server. Use it when asked about the automatic reply, the follow-up, why a reply did or did not go out, or replying to a lead in time.
  - `snapme-meta-campaign`: Get a Meta ad campaign measured per ad in SnapMe, through the SnapMe API or MCP server. The user pastes SnapMe's URL parameters into each ad in Meta Ads Manager, and the agent confirms the first paid visit by its campaign id. Use it when the user is about to launch or has just launched a Meta campaign to a SnapMe page, asks why an ad shows no leads or no cost per lead, or asks how to tag their ads.
  - `snapme-meta-connect`: Connect the user's own Meta to SnapMe, through the SnapMe API or MCP server - their dataset with its Conversions API access, the pixel on the page, every text sent to Meta as a Lead, their ad account through a system user and an app of their own business - and finish on a pixel test that shows Meta receiving the server event. Use it when getStarted shows pixel_connected, lead_mapping, meta_ads_connected or pixel_delivering not done, when the user asks to connect Meta, the pixel, the Conversions API or the ad account, or when Meta refuses what they pasted.
  - `snapme-offer-message`: Write a SnapMe page's button message around the offer, a discount, a first-in-line spot or a VIP list, and set the intake reply that answers it, through the SnapMe API or MCP server. Use it when building or tuning a page's button message, or when the user has an offer to put on the page.
  - `snapme-page-builder`: Build a SnapMe page that turns visitors into leads, through the SnapMe API or MCP server. Every page is written as its own HTML first (template custom), built to a high bar from the user's goal, words and photo, with the SnapForm that filters and the Meta setup that brings traffic; a ready-made template is the fallback, used only when the account cannot take its own HTML or the user asks for one. Use it when asked to make, fix or publish a SnapMe landing page, choose its photo, headline, button and pre-written message, point it at a number, or share it as a short link or QR code.
  - `snapme-page-design`: How to design a SnapMe page so it looks made by a very good studio for this one business, not generated. Read it when you are about to write a page's HTML or change how a page looks. It covers the person the page is for, the one idea, the layout, type, colour, photo, space, motion and words, and what gives a generated page away. The rules for the button and the steps to build and publish are in snapme-page-builder.
  - `snapme-snapform-qualify`: Build a SnapForm, the short questions before a SnapMe page's button, that keeps out the leads the business does not want, through the SnapMe API or MCP server. It asks who is not a fit, turns each no into an exit (the lead leaves before texting) or a fit condition (the lead texts, but Meta does not count them as a lead), builds the questions and their branches, attaches the form to the page and reads the gate events. Use it when the user gets leads they cannot serve, wants to qualify leads before they text, or asks for questions before the button.

## Install

```
claude plugin marketplace add WhatSnap/snapme-plugin
claude plugin install snapme@snapme
```

The easiest way is the **Connect your agent** button in SnapMe: it opens Claude Code with the setup already written, your browser opens by itself, you press **Allow**, and Claude goes on.

By hand, run the two commands above and then this one, which opens your browser:

```
claude mcp login plugin:snapme:snapme
```

Then open Claude Code and ask: "Use SnapMe, what's next?"

## Updates

Claude Code does not update this plugin by itself. To get SnapMe's latest skills:

```
claude plugin marketplace update snapme
claude plugin update snapme@snapme
```

A new session reads the new skills. Or turn on auto-update for **snapme** in `/plugin` › Marketplaces.

This repository is generated from SnapMe's own source. Do not edit it by hand: changes are made in SnapMe and published here.

## Privacy

See [PRIVACY.md](PRIVACY.md).
