---
title: "TwistScan: detection of malicious domains using dnstwist permutations and urlscan.io analysis"
description: "Introduction to TwistScan, a tool for detecting phishing, typosquatting, and brand impersonation domains using dnstwist and urlscan.io"
date: 2025-05-08
tags:
  - Open Source
  - Threat Intelligence
externalUrl: "https://medium.com/@pedrinazzim/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-io-analysis-e9a9f4876af0"
---

**TwistScan** is a Python script that I wrote that combines [**dnstwist**](<https://github.com/elceef/dnstwist>)’s domain permutation engine with [**urlscan.io**](<https://urlscan.io/>)’s scanning capabilities to detect phishing, typosquatting, and brand impersonation attempts.

Combining dnstwist’s permutation engine with urlscan.io’s dynamic scanning adds significant value to a malicious domain-hunting workflow. Some key advantages include:

- **Visual confirmation:** Full‑page screenshots are captured for each candidate domain, enabling quick visual assessment of whether a page imitates legitimate branding.
- **HTML capture:** The exact HTML source served is retained, including hidden elements or obfuscated scripts that may indicate the presence of a phishing kit.
- **Resource inventory:** All page assets — such as images, scripts, stylesheets, and fonts — are listed, aiding the identification of phishing‑related components.
- **DNS &amp; certificate details:** Information is provided on the domain’s resolved IP, ASN, and TLS certificate details, facilitating detection of suspicious or recently registered infrastructure.
- **Outbound connections:** Third‑party hosts contacted by the page (e.g., analytics platforms, CDNs) are enumerated, which can reveal communication with known malicious services.
- **Behaviour &amp; Content Analysis**: The behavior of the scanned page, together with its content are analysed highlighting potential suspicious behaviours or elements.
- **Indicator Creation**: Indicators (IPs, Domains, Hashes) for the scanned domain are created, allowing further threat hunting operations.
- **Similarity check**: urlscan.io provides the structurally similar hits on different domains, IPs and ASNs, so websites which have a similar structure but are hosted on different infrastructure, such as phishing kits can be detected. In addition, the number of hits for the same domain, for the same IP but different domain and for the same ASN but different domain are shown.
- **Historical record**: Each scan includes a timestamp, supporting timelines that show when a suspicious page appeared, changed, or went offline.
- **Community contribution**: Each scan enables the generation of threat intelligence.

I created TwistScan because I often found myself using urlscan.io during my investigations and threat hunting sessions — right after running dnstwist. So I thought, <em>“Why not combine the two?”</em> And that’s how TwistScan was born.

TwistScan allows users to input a domain name, which is then fuzzed using dnstwist to generate variations using all its fuzzers. These variations submitted via urlscan.io API’s in order to gather detailed information such as IP addresses, ASN details, server information, and more. TwistScan also captures screenshots of the scanned domains, calculates their perceptual hash (pHash), and compares them to the original domain for similarity analysis (this feature is available also with dnstwist — TwistScan does not take the screenshot actively by browsing the website directly as in dnstwist but it does it through urlscan.io). Results are saved as CSV files for further use and its Streamlit version TwistScan displays all the results interactively in the app

TwistScan comes in two versions: a CLI version and a Streamlit version. The underlying logic is the same in both; I just wanted to offer flexibility for different preferences and use cases. Personally, I really enjoy using the [Streamlit](<https://streamlit.io/>) version — it brings everything together in one place and makes the analysis much smoother. For the sake of brevity, I’ll show here the Streamlit version, please referer to the [TwistScan GitHub repository](<https://github.com/marcopedrinazzi/twistscan/tree/main>) for all the details.

### Use Case — Phishing Campaign “Pasaste sin TAG” — Chile

On April 25th, [TIAL](<https://x.com/mbec03>) on [Twitter](<https://x.com/mbec03/status/1915771428957286833>) discovered a phishing campaign against “Pasaste sin TAG”. This website is a portal where drivers who used Chilean toll roads without a TAG device can regularize their passages and avoid fines. It is possible to enter a license plate to review unpaid transits (available 11–30 days after travel), view highway maps, and access FAQs.

The threat actor registered several domains in this campaigns. So I run TwistScan starting from *pasastesintag\[.\]cl*.

With the configuration of dnstwist that I used, I was able to find the following domains.

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/01.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/01.webp" alt="TwistScan interface with configuration, generated domains and scan results." width="1894" height="838" loading="lazy" decoding="async"></a>
</figure>

These are the data that TwistScan extracted regarding the legitimate domain.

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/02.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/02.webp" alt="TwistScan domain report with network details and available scan links." width="672" height="730" loading="lazy" decoding="async"></a>
</figure>

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/03.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/03.webp" alt="TwistScan screenshot comparison and page resources for the first domain." width="662" height="818" loading="lazy" decoding="async"></a>
</figure>

Clearly here, as expected, the similarity with the original domain is 100%. The similarity value is calculated using this formula

```
(1 - distance / 64) * 100
```

**distance**: this refers to the Hamming distance between the two 64-bit pHashes. It counts how many bits are different. Range: 0 (identical) to 64 (completely different). For those of you who are not familiar with pHash (perceptual hash), it is a fingerprint of an image based on how it looks, not its exact bytes. Two visually similar images will have similar pHashes.

**(1 — distance / 64)**: This normalizes the Hamming distance into a similarity score between 0 and 1. A lower distance → higher similarity. This score is converted into a percentage for easier interpretation.

### Let’s put our focus on some malicious domains now.

**pasastesintag.cfd (**[https://urlscan.io/result/01969259-ca3b-759a-ab6f-957e35cfcdfc/](<https://urlscan.io/result/01969259-ca3b-759a-ab6f-957e35cfcdfc/>))

> This website contacted **1 IPs** in **1 countries** across **1 domains** to perform **1 HTTP transactions**. The main IP is [**196.251.117.80**](<https://urlscan.io/ip/196.251.117.80>), located in **Seychelles** and belongs to [NYBULA, US](<https://urlscan.io/asn/AS401116>). The main domain is [**pasastesintag.cfd**](<https://urlscan.io/domain/pasastesintag.cfd>). <br>
> TLS certificate: Issued by *E6* on April 18th 2025.

According to ThreatFox, NYBULA is an ASN under control of cyber-criminals ([https://threatfox.abuse.ch/asn/401116/](<https://threatfox.abuse.ch/asn/401116/>)). The IP is located in the Seychells. The HTTP `Server` response header set to `GoFrame HTTP Server` ([https://goframe.org/en/docs/web/start](<https://goframe.org/en/docs/web/start>)). The TLS certificate was issued on April 18th. This screams Phishing from everywhere 😆

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/04.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/04.webp" alt="TwistScan report showing an HTTP 404 response for a similar domain." width="834" height="654" loading="lazy" decoding="async"></a>
</figure>

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/05.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/05.webp" alt="TwistScan comparison of a blank page and its similarity score." width="872" height="760" loading="lazy" decoding="async"></a>
</figure>

But it’s not over. Checking the Similar tab on the urlscan.io report ([https://urlscan.io/result/01969259-ca3b-759a-ab6f-957e35cfcdfc/related/](<https://urlscan.io/result/01969259-ca3b-759a-ab6f-957e35cfcdfc/related/>)) we can see that urlscan.io found 3 hits for the same IP but different domain.

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/06.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/06.webp" alt="URLScan similarity view highlighting sites using the same IP address." width="1348" height="828" loading="lazy" decoding="async"></a>
</figure>

We can see that the threat actor is using 2 other domains in its campaigns.

- **aramexss\[.\]com** is impersonating Aramex <em>(Aramex Freight ensures your cargo reaches its destination efficiently and reliably anywhere in the world. With flexible delivery options, short transit times.)</em>
- **dubaipolicees\[.\]com** is impersonating the Dubai Police.

And also we can see that that ASN is heavily abused.

Let’s go back to the Pasaste sin TAG campaign.

**pasastesintag\[.\]com** ([https://urlscan.io/result/0196925a-0073-74fd-bc08-ce0a11eed219/](<https://urlscan.io/result/0196925a-0073-74fd-bc08-ce0a11eed219/>))

> This website contacted **1 IPs** in **1 countries** across **1 domains** to perform **1 HTTP transactions**. The main IP is [**196.251.72.210**](<https://urlscan.io/ip/196.251.72.210>), located in **Seychelles** and belongs to [CHEAPY-HOST, US](<https://urlscan.io/asn/AS401120>). The main domain is [**pasastesintag.com**](<https://urlscan.io/domain/pasastesintag.com>). TLS certificate: Issued by *E5* on April 18th 2025. Valid for: 3 months.

The analysis is very similar to the pasastesintag\[.\]cfd domain, only the ASN is different, but again, it is an ASN under control of cyber-criminals ([https://threatfox.abuse.ch/asn/401120/](<https://threatfox.abuse.ch/asn/401120/>))

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/07.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/07.webp" alt="TwistScan report for the .com domain." width="808" height="646" loading="lazy" decoding="async"></a>
</figure>

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/08.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/08.webp" alt="TwistScan similarity result for the .com domain." width="816" height="774" loading="lazy" decoding="async"></a>
</figure>

**pasastesintag-cl.com** ([https://urlscan.io/result/0196925a-a57b-731c-a4a5-8b70a6503afa/](<https://urlscan.io/result/0196925a-a57b-731c-a4a5-8b70a6503afa/>))

> This website contacted **1 IPs** in **1 countries** across **1 domains** to perform **1 HTTP transactions**. The main IP is [**2606:4700:3030::6815:5001**](<https://urlscan.io/ip/2606:4700:3030::6815:5001>), located in **United States** and belongs to [CLOUDFLARENET, US](<https://urlscan.io/asn/AS13335>). The main domain is [**pasastesintag-cl.com**](<https://urlscan.io/domain/pasastesintag-cl.com>). TLS certificate: Issued by *WE1* on April 21st 2025. Valid for: 3 months.

This one looks slightly less suspicious compared to the other two as it is using CloudFlare ASN, but still the TLS certificate issuance date and the screenshot content mark also this one as malicious.

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/09.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/09.webp" alt="TwistScan report for the domain ending in -cl.com." width="806" height="650" loading="lazy" decoding="async"></a>
</figure>

<figure>
<a href="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/10.webp"><img eleventy:ignore src="/img/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-analysis/10.webp" alt="Screenshot comparison and similarity result for the domain ending in -cl.com." width="818" height="774" loading="lazy" decoding="async"></a>
</figure>

TwistScan GitHub repository: [https://github.com/marcopedrinazzi/twistscan/tree/main](<https://github.com/marcopedrinazzi/twistscan/tree/main>)

This is only the first version of TwistScan, I’m excited to adapt it to my future needs and get suggestions from the community. Any contribution, feedback, or idea is welcome ❤

[Read the original article](https://medium.com/@pedrinazzim/twistscan-detection-of-malicious-domains-using-dnstwist-permutations-and-urlscan-io-analysis-e9a9f4876af0).
