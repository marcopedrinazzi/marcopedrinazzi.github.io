---
title: "ClawHavoc Pivot: AMOS Stealer Delivered via ClawHub Skill-Page Comments"
description: "Analysis of AMOS Stealer delivery through ClawHub skill-page comments"
date: 2026-02-23
tags:
  - Threat Research
  - AI
externalUrl: "https://medium.com/@pedrinazzim/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments-35d31656df10"
---

**TL;DR:** I observed a threat actor abusing **ClawHub skill-page comments** to post commands, disguised as “update service”, that fetch and execute Atomic macOS Stealer (AMOS). The execution chain mirrors the pattern in the [ClawHavoc](<https://www.koi.ai/blog/clawhavoc-341-malicious-clawedbot-skills-found-by-the-bot-they-were-targeting>) campaign reported by [Oren Yomtov](<https://x.com/orenyomtov>) and his agent Alex at Koi, but shifts the initial lure from skill “Prerequisites” to ClawHub skill page comments.

OpenClaw is the most famous open-source AI assistant up to date. ClawHub is the public registry of skills for OpenClaw where users can publish, version, and search text-based agent skills.

While browsing the skills available on ClawHub, a comment by the user `linhui1010` ([https://clawhub.ai/u/linhui1010](<https://clawhub.ai/u/linhui1010>)) under the [gog](<https://clawhub.ai/steipete/gog>) skill caught my attention.

<figure>
<a href="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/01.webp"><img eleventy:ignore src="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/01.webp" alt="A comment posing as a macOS troubleshooting tip on a ClawHub skill page." width="1118" height="142" loading="lazy" decoding="async"></a>
</figure>

The command was suspicious enough to be worth investigating further.

### **Analysis**

To trick users, the attacker wrapped the command in an “Update Service” disguise, giving it an illusion of legitimacy. However, the core malicious payload is concealed within a base64-encoded string.

[Command example in the original article](<https://medium.com/@pedrinazzim/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments-35d31656df10#64b4>)

Decoding the string reveals the initial execution chain:

[Command example in the original article](<https://medium.com/@pedrinazzim/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments-35d31656df10#98fa>)

That URL returns another shell script:

[Command example in the original article](<https://medium.com/@pedrinazzim/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments-35d31656df10#8127>)

That changes the path to the temporary directory, downloads a file named `gbi7aev47pu0tf68` from a remote IP, removes its extended attributes, makes it executable, and then runs it.

The downloaded file `gbi7aev47pu0tf68` (SHA256: EC6ECEBE9D9A6C7DF63C6FDA709B4BD01B86B2C0F7252C452567A39CF8AC8E26) is a universal Mach-O with 2 architectures (x86_64 and arm64) and it is part of the AMOS Stealer Malware family. The malware’s first submission to VirusTotal is on 2026-02-21 at 12:32:55 UTC.

<figure>
<a href="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/02.webp"><img eleventy:ignore src="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/02.webp" alt="VirusTotal detection summary for the sample." width="1304" height="368" loading="lazy" decoding="async"></a>
<figcaption><a href="https://www.virustotal.com/gui/file/ec6ecebe9d9a6c7df63c6fda709b4bd01b86b2c0f7252c452567a39cf8ac8e26/detection">VirusTotal</a></figcaption>
</figure>

Notably, the execution technique is highly similar to the one documented in the recent [**ClawHavoc**](<https://www.koi.ai/blog/clawhavoc-341-malicious-clawedbot-skills-found-by-the-bot-they-were-targeting>) campaign. However, rather than targeting and compromising the skill itself the threat actor has pivoted to weaponizing the unmoderated comment sections.

### Impact

To gauge the blast radius of this AMOS Stealer campaign, on 2026–02–22, I audited the top 100 skills with the most downloads on ClawHub. The systematic abuse of comment sections is widespread, creating a massive, unchecked distribution network that actively threatens the platform’s user base.

The threat actor commented on 99 out of 100 skills. **The only skill that did not have any comment by `linhui1010` is agent-browser.** Below the full recap:

- **Skill pages where the threat actor commented:** gog, self-improving-agent, tavily-search, summarize, find-skills, github, twitter, sonoscli, proactive-agent, byterover, polymarketodds, nano-banana-pro, nano-pdf, obsidian, humanizer, openai-whisper, mcporter, auto-updater, brave-search, clawddocs, lnbits-with-qrcode, himalaya, youtube-watcher, slack, stock-analysis, skill-creator, model-usage, shopify, markdown-convert, trello, blogwatcher, caldav-calendar, baidu-search, video-frames, elite-longterm-memory, klaviyo, moltbook-interact, desktop-control, imap-smtp-email, discord, clawdhub, marketing-mode, automation-workflows, docker-essentials, apple-notes, stock-market-pro, moltguard, superdesign, qmd, monday, sag, prompt-guard, spotify-player, agent-browser-clawdbot, yahoo-finance, peakaboo, git-essentials, apple-reminders, news-summary, tesla-api, n8n-workflow-automation
- **Skill pages where the threat actor commented but a user or the skill’s author flagged the threat in the comments:** ontology, weather, notion, api-gateway, free-ride, humanize-ai-text, youtube-api-skill, stripe-api, outlook-api, xero, salesforce-api, typeform, whatsapp-business, gmail, frontend-design, google-slides, clickup-api, google-meet, calendly-api, asana-api, gemini, fathom-api, trello-api, google-workspace-admin, pipedrive-api, mailchimp, google-play, browser-use, github-api, woocommerce, zoho-crm, zoho-mail, linear-api, zoho-calendar, zoho-inventory, attio-api, zoho-bigin, zoho-recruit

<figure>
<a href="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/03.webp"><img eleventy:ignore src="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/03.webp" alt="The skill’s author byungkyu has flagged the disguised malicious payload in the comments of all his skills" width="1002" height="262" loading="lazy" decoding="async"></a>
<figcaption>The skill’s author <strong>byungkyu</strong> has flagged the disguised malicious payload in the comments of all his skills</figcaption>
</figure>

<figure>
<a href="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/04.webp"><img eleventy:ignore src="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/04.webp" alt="In some other skills, other users did the same." width="1004" height="230" loading="lazy" decoding="async"></a>
<figcaption>In some other skills, other users did the same.</figcaption>
</figure>

Worth noting the suspicious activity under the skill pages of Trello and Caldav Calendar, where the accounts `kingsmokez` ([https://clawhub.ai/u/kingsmokez](<https://clawhub.ai/u/kingsmokez>)) and `sigitpowerwo` ([https://clawhub.ai/u/sigitpoerwo](<https://clawhub.ai/u/sigitpoerwo>)) posted some “thanks” replies tagging `linhui1010.`These may be related accounts amplifying credibility by posting benign acknowledgements to make the thread appear more trustworthy; common ownership has not been confirmed.

<figure>
<a href="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/05.webp"><img eleventy:ignore src="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/05.webp" alt="Comment under Trello" width="1014" height="240" loading="lazy" decoding="async"></a>
<figcaption>Comment under <a href="https://clawhub.ai/steipete/trello">Trello</a></figcaption>
</figure>

<figure>
<a href="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/06.webp"><img eleventy:ignore src="/img/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments/06.webp" alt="Comment under Caldav Calendar" width="996" height="234" loading="lazy" decoding="async"></a>
<figcaption>Comment under <a href="https://clawhub.ai/Asleep123/caldav-calendar">Caldav Calendar</a></figcaption>
</figure>

### Conclusion

This research shows that threat actors are weaponizing the comment section of the ClawHub skill pages to deliver malware. In a spot check of the most downloaded skills as of February 22nd 2026, the threat actor commented on 99/100 skills with fake instructions disguised as an “update service” that lead to the download and execution of AMOS Stealer.

Never treat any “copy/paste this terminal command” instructions as trusted commands, even if they are in the comments of the most reputable ClawHub skills pages. I reported these findings the ClawHub security team for remediation.

### IOCs

**IP**: 91.92.242.30

**Atomic macOS Stealer (AMOS)**: ec6ecebe9d9a6c7df63c6fda709b4bd01b86b2c0f7252c452567a39cf8ac8e26 (gbi7aev47pu0tf68)

[Read the original article](https://medium.com/@pedrinazzim/clawhavoc-pivot-amos-stealer-delivered-via-clawhub-skill-page-comments-35d31656df10).
