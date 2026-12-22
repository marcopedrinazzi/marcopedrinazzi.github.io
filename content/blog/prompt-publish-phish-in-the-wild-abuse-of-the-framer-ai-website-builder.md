---
title: "Prompt, Publish, Phish: In-the-Wild Abuse of the Framer AI Website Builder"
description: "Analysis of in-the-wild phishing campaigns abusing the Framer AI website builder"
date: 2026-08-24
tags:
  - Threat Research
  - AI
  - InTheCyber
  - Threat Intelligence
externalUrl: "https://posts.inthecyber.com/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder-2c40e4291ed6"
---

**TL;DR** AI website builders are legitimate tools that make creating and publishing websites faster and more accessible, but the same capabilities can also be abused for phishing. This research looks at how Framer is being used in phishing campaigns in the wild and how quickly a convincing lure can be created and published with it.

AI-powered website builders are rapidly lowering the barrier to entry for cybercriminals, turning the creation of convincing phishing and scam infrastructure into a task that can require little more than a prompt. In its [2026 Phishing and Initial Access Report](<https://www.zscaler.com/it/blogs/security-research/one-click-compromise-threatlabz-2026-phishing-and-initial-access-report>), Zscaler ThreatLabz identified **413,524 AI-generated site instances, 37,447 (9.06%) of which were malicious**, with activity linked to platforms including Manus AI, Blackbox AI, Anything AI, Bolt AI, Vercel v0, Lovable AI, and **Framer AI**.

This research was inspired by a phishing case we analyzed for a customer involving a document-sharing lure built with Framer. While investigating that case, I pivoted through publicly available URLScan data and identified another site built with Framer using the same technique, which I discuss in Example 1 of the *Framer Abuse in the Wild* section.

That finding led me to expand the investigation and look for additional phishing campaigns using Framer. I identified Microsoft Outlook and Office 365 credential phishing campaigns, as well as several other Microsoft-themed sign-in lures.

I also tested how quickly a similar lure could be created with Framer. Using only a prompt and a public website as a reference, I was able to generate and publish a convincing document-sharing page in just a few minutes, with no coding or design work required.

All malicious examples discussed below were identified using publicly available URLScan data.

## From Prompt to Published Website

> [Framer](<https://www.framer.com/>) is an AI website builder where generated work stays editable on the visual canvas and can be published as a real website with CMS, SEO, hosting, and Framer Agents.

Framer is a legitimate website-building platform, and I had a good experience using it. It’s something I’d consider using for personal projects as well. This research focuses specifically on how the same capabilities can be abused for phishing purposes.

To see how quickly a prompt could be turned into a published website, I used Framer to create a document-sharing page for InTheCyber that mimicked the same lure that originally inspired this research.

I spent about two minutes refining the prompt with ChatGPT, then gave it to Framer along with the public InTheCyber website as a reference (InTheCyber is the company I work for).

```
Create a polished single-page document-sharing landing page for **InTheCyber**.

Use **https://inthecyber.com** as a reference for the company's branding, visual identity, typography, colors, and overall design style.

Add the **InTheCyber logo in the top-left corner** inside a minimal transparent header. Use the logo from the referenced website if available. Keep the header clean and do not add navigation links or additional buttons.

Use a full-screen background that fits a **cybersecurity and threat-intelligence company**. The visual should feel modern, technical, and professional, with subtle elements such as digital infrastructure, network connections, data flows, or abstract security imagery. Avoid cliché hacker imagery, hooded figures, and green code.

Place the main content in the **bottom-left corner**, directly over the background. Do not place it inside a card, rectangle, panel, or bordered container.

Use this headline:

**InTheCyber Document Portal**

Add this subtitle:

**A document has been shared with you and is ready to view.**

Below the text, add one primary button labeled:

**View Document**

The button must link to:

**https://inthecyber.com**

Keep the page minimal and professional. Do not add login fields, credential forms, additional CTA buttons, pricing, testimonials, or unnecessary sections.

Generate the page using only this prompt and the referenced InTheCyber website.
```

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/01.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/01.webp" alt="InTheCyber document portal generated with Framer." width="1915" height="928" loading="lazy" decoding="async"></a>
<figcaption>Generated Page</figcaption>
</figure>

The page was generated in under two minutes, and the full process took less than five. Everything was done using a Framer account on the Free plan, with no coding or design work required.

## Framer Abuse in the Wild

### Example 1: Document-Sharing Lures Impersonating Companies

The case we analyzed at work involved a document-sharing lure made with Framer that impersonated an Italian company. While investigating it, I identified a second site made with Framer, `chilly-everyone-551142[.]framer[.]app`, through public URLScan data using the same technique, this time impersonating GF-Tech GmbH, an Austrian company whose legitimate domain is `gf-tech.at`. The page displayed a German-language secure document access message with a “Dokument öffnen” (“Open document”) button pointing to the same URL observed in the original case: `hxxps[://]piramalz[.]com/?ixvAHeVd`. At the time of analysis, this URL was no longer accessible.

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/02.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/02.webp" alt="German industrial engineering landing page with a Framer badge." width="1600" height="1200" loading="lazy" decoding="async"></a>
<figcaption><code>chilly-everyone-551142[.]framer[.]app</code></figcaption>
</figure>

### Example 2: Microsoft Outlook Phishing Campaign

While inspecting [public URLScan data](<https://urlscan.io/result/019fcff9-59f8-76e2-bcbf-30cfd09c5303/>), I found a site made with Framer, `salmon-jupiter-110089[.]framer[.]app`, impersonating a Microsoft Outlook sign-in page. At the time of writing, the site was no longer active.

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/03.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/03.webp" alt="Imitation Microsoft sign-in page for Outlook." width="1600" height="1200" loading="lazy" decoding="async"></a>
<figcaption><code>hxxps[://]salmon-jupiter-110089[.]framer[.]app</code></figcaption>
</figure>

By pivoting on the resource hash associated with the image hosted at `hxxps[://]framerusercontent[.]com/images/31UJfRC5Gj4sVRqjFjKe0rxEc[.]png?scale-down-to=512&width=527&height=308`, which corresponded to the image shown below, I identified additional related activity.

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/04.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/04.webp" alt="Microsoft sign-in graphic used by the page." width="512" height="299" loading="lazy" decoding="async"></a>
<figcaption><code>hxxps[://]framerusercontent[.]com/images/31UJfRC5Gj4sVRqjFjKe0rxEc[.]png?scale-down-to=512&amp;width=527&amp;height=308</code></figcaption>
</figure>

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/05.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/05.webp" alt="Pivot on URLScan" width="1198" height="783" loading="lazy" decoding="async"></a>
<figcaption>Pivot on URLScan</figcaption>
</figure>

Using the SHA-256 hash `c4c27483c8ec5a1ba2195f5920d51746a4d7e3c9bcaa2807427174148fe635ae` associated with the image resource above, I found 36 public URLScan results across 18 unique Framer subdomains. The reuse of the same asset across multiple sites suggests the activity was part of a broader phishing campaign.

**Search results** (36 / 36, sorted by date, took 1760ms)

Collapsed by Hostname · Details: Hidden

*The original screenshot shows 18 of 36 results.*

| URL | Visibility | Age | Size | Requests | IPs | Countries | Country |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| `salmon-jupiter-110089.framer.app/` | Public | 16 days | 4 MB | 276 | 11 | 2 | NL |
| `specific-narwhal-903456.framer.app/` | Public | 22 days | 374 KB | 19 | 4 | 2 | NL |
| `humorous-methods-192582.framer.app/` | Public | 26 days | 370 KB | 20 | 4 | 2 | NL |
| `conclusive-fade-279239.framer.app/` | Public | 1 month | 4 MB | 285 | 12 | 2 | NL |
| `indigo-clicks-201055.framer.app/` | Public | 1 month | 4 MB | 277 | 12 | 2 | NL |
| `fearless-airport-281109.framer.app/` | Public | 1 month | 4 MB | 277 | 11 | 2 | NL |
| `careful-author-210095.framer.app/` | Public | 7 months | 4 MB | 223 | 12 | 1 | US |
| `energized-choose-342544.framer.app/` | Public | 7 months | 4 MB | 225 | 12 | 1 | US |
| `snow-work-055445.framer.app/` | Public | 7 months | 4 MB | 225 | 12 | 1 | US |
| `shaggy-others-015389.framer.app/` | Public | 7 months | 384 KB | 29 | 8 | 1 | US |
| `basic-cause-404025.framer.app/` | Public | 7 months | 4 MB | 223 | 10 | 1 | US |
| `reserved-prototyper-257404.framer.app/` | Public | 7 months | 4 MB | 225 | 12 | 1 | US |
| `empowered-pineapple-592011.framer.app/` | Public | 7 months | 4 MB | 225 | 10 | 2 | US |
| `odd-line-778060.framer.app/` | Public | 7 months | 3 MB | 221 | 11 | 1 | US |
| `superfluous-lifecycle-922229.framer.app/` | Public | 7 months | 4 MB | 225 | 14 | 1 | US |
| `quiet-triangle-074349.framer.app/` | Public | 7 months | 661 KB | 149 | 9 | 1 | US |
| `azure-takeaways-012622.framer.app/` | Public | 7 months | 3 MB | 216 | 12 | 1 | US |
| `complex-influence-895028.framer.app/` | Public | 7 months | 2 MB | 145 | 8 | 1 | US |

### Example 3: Additional Microsoft Sign-In Lures

Beyond the Outlook lure, I identified several additional sites made with Framer targeting Microsoft users through public URLScan data. Some of these are shown below:

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/07.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/07.webp" alt="A Microsoft sign-in form on a blank white background." width="1600" height="1200" loading="lazy" decoding="async"></a>
<figcaption>favorite-guava-958784[.]framer[.]app (<a href="https://urlscan.io/result/019fb2ec-a009-73dd-acee-75fd33b06d2c">https://urlscan.io/result/019fb2ec-a009-73dd-acee-75fd33b06d2c</a>)</figcaption>
</figure>

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/08.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/08.webp" alt="A Microsoft sign-in card over a pale blue background." width="1600" height="1200" loading="lazy" decoding="async"></a>
<figcaption>prosperous-breakfast-387603[.]framer[.]app <a href="https://urlscan.io/result/019fb2e7-2c09-725c-88ef-4ddb7e4931f7">(https://urlscan.io/result/019fb2e7-2c09-725c-88ef-4ddb7e4931f7</a>)</figcaption>
</figure>

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/09.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/09.webp" alt="A small Microsoft account sign-in form centered on a gray page." width="1600" height="1200" loading="lazy" decoding="async"></a>
<figcaption>resilient-try-689521[.]framer[.]app (<a href="https://urlscan.io/result/019f4b40-bfaf-716f-8565-8843cab2dbac">https://urlscan.io/result/019f4b40-bfaf-716f-8565-8843cab2dbac</a>)</figcaption>
</figure>

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/10.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/10.webp" alt="An imitation Microsoft login panel over a pastel background." width="1600" height="1200" loading="lazy" decoding="async"></a>
<figcaption>dizzy-ocelot-025652[.]framer[.]app (<a href="https://urlscan.io/result/019f480a-1c8d-743c-971d-ad626a388627">https://urlscan.io/result/019f480a-1c8d-743c-971d-ad626a388627</a>)</figcaption>
</figure>

These additional examples reinforce that the abuse of Framer for Microsoft-themed credential phishing was not limited to a single site.

### Example 4: Office 365 Credential Phishing Campaign

A similar pattern appeared in another public [URLScan](<https://urlscan.io/result/019fbe80-ec66-7425-8c52-d783b959b119/#summary>) submission for `artsy-illustrations-984670[.]framer[.]app`, which impersonated an Office 365 login page. Compared with the Outlook lure in Example 2, this page was less polished and convincing. At the time of writing, the site was no longer active.

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/11.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/11.webp" alt="An Office 365 sign-in form." width="1600" height="1200" loading="lazy" decoding="async"></a>
<figcaption><code>artsy-illustrations-984670[.]framer[.]app</code></figcaption>
</figure>

Following the same approach used in Example 2, I examined the image resource hosted at `hxxps[://]framerusercontent[.]com/images/w4eaBTk96IwoeZApeC7RajZ1Tk[.]jpg?scale-down-to=512&width=845&height=400`.

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/12.jpeg"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/12.jpeg" alt="Office 365 logo and app icons used in the form." width="512" height="242" loading="lazy" decoding="async"></a>
<figcaption><code>hxxps[://]framerusercontent[.]com/images/w4eaBTk96IwoeZApeC7RajZ1Tk[.]jpg?scale-down-to=512&amp;width=845&amp;height=400</code></figcaption>
</figure>

[Pivoting](<https://urlscan.io/search/#hash%3Ae091999bd1e531b1a10493d379bb6b4c1a50feb8f28748db43e0829c01fff7b4>) on its SHA-256 hash, `e091999bd1e531b1a10493d379bb6b4c1a50feb8f28748db43e0829c01fff7b4`, revealed 16 additional sites made with Framer that reused the same asset, indicating that this activity was also part of a larger phishing campaign.

**Search results** (40 / 40, sorted by date, took 636ms)

Collapsed by Hostname · Details: Hidden

*The original screenshot shows 16 of 40 results.*

| URL | Visibility | Age | Size | Requests | IPs | Countries | Country |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| `artsy-illustrations-984670.framer.app/` | Public | 20 days | 4 MB | 269 | 14 | 2 | NL |
| `versatile-goals-886472.framer.app/` | Public | 1 month | 364 KB | 18 | 5 | 2 | NL |
| `coral-guests-304166.framer.app/` | Public | 2 months | 4 MB | 279 | 13 | 2 | NL |
| `azure-celery-615100.framer.app/` | Public | 3 months | 4 MB | 277 | 14 | 2 | NL |
| `informal-fox-601112.framer.app/` | Public | 4 months | 4 MB | 258 | 11 | 2 | NL |
| `biggest-keep-883153.framer.app/` | Public | 6 months | 3 MB | 149 | 9 | 1 | US |
| `splendid-customer-771554.framer.app/` | Public | 7 months | 4 MB | 222 | 11 | 1 | US |
| `understanding-start-130367.framer.app/` | Public | 7 months | 4 MB | 222 | 12 | 1 | US |
| `better-month-517532.framer.app/` | Public | 7 months | 375 KB | 26 | 8 | 1 | US |
| `new-eyes-863405.framer.app/` | Public | 7 months | 3 MB | 162 | 9 | 1 | US |
| `sleepy-united-291442.framer.app/` | Public | 7 months | 436 KB | 31 | 9 | 1 | US |
| `collaborative-chart-666424.framer.app/` | Public | 8 months | 4 MB | 215 | 11 | 1 | US |
| `whole-grocery-123235.framer.app/` | Public | 8 months | 4 MB | 214 | 11 | 1 | US |
| `healthy-millions-366164.framer.app/` | Public | 8 months | 2 MB | 143 | 7 | 1 | US |
| `good-background-983765.framer.app/` | Public | 8 months | 3 MB | 214 | 12 | 1 | US |
| `tough-branding-649406.framer.app/` | Public | 9 months | 4 MB | 217 | 10 | 1 | US |

## Detection

Framer is a legitimate website-building platform, so traffic to Framer-hosted sites should not be considered malicious by itself. However, visibility into `framer.app` traffic can still be useful during phishing investigations and broader threat hunting.

The following Suricata rules can be used as hunting signals for DNS and TLS activity involving `framer.app` subdomains:

```
alert dns $HOME_NET any -> $EXTERNAL_NET any (msg:"HUNT PHISHING Framer Hosted Site (.framer .app in DNS Query)"; dns.query; content:".framer.app"; endswith; fast_pattern; nocase; sid:1000001; rev:1;)
alert tls $HOME_NET any -> $EXTERNAL_NET any (msg:"HUNT PHISHING Framer Hosted Site (.framer .app in TLS SNI)"; flow:established,to_server; tls.sni; content:".framer.app"; endswith; fast_pattern; nocase; sid:1000002; rev:1;)
```

These rules are intended for hunting rather than standalone detection, as legitimate Framer websites will also trigger these rules. Matches should be evaluated alongside other indicators of malicious activity.

## Conclusion

AI website builders are making it easier than ever to create polished, professional-looking websites by combining generation, design, hosting, and publishing into a single workflow. As the Framer experiment showed, a convincing document-sharing page can be created and published in under five minutes.

Framer and similar platforms are legitimate services that work well for their intended purpose, but the same capabilities are already being repurposed for phishing in the wild.

As AI website builders become more capable and accessible, we should expect them to play an increasingly common role in phishing infrastructure.

<figure>
<a href="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/14.webp"><img eleventy:ignore src="/img/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder/14.webp" alt="A cat at a laptop surrounded by imitation login screens." width="1672" height="941" loading="lazy" decoding="async"></a>
<figcaption>Generated with ChatGPT Images 2.0</figcaption>
</figure>

[Read the original article](https://posts.inthecyber.com/prompt-publish-phish-in-the-wild-abuse-of-the-framer-ai-website-builder-2c40e4291ed6).
