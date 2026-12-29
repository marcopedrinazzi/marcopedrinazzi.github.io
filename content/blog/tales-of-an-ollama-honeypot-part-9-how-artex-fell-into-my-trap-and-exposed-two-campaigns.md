---
title: "Tales of an Ollama Honeypot (Part 9): How ARTEX Fell into My Trap and Exposed Two Campaigns"
description: "An Ollama honeypot captured 153 ARTEX requests across two campaigns, revealing their targets, goals, reported findings, and overlap with activity observed by Unit 42."
date: 2026-12-22
tags:
  - InTheCyber
  - AI
  - Honeypot
  - Threat Intelligence
externalUrl: "https://posts.inthecyber.com/tales-of-an-ollama-honeypot-part-9-how-artex-fell-into-my-trap-and-exposed-two-campaigns-b00c022d0313"
---

<figure>
<a href="/img/tales-of-an-ollama-honeypot-part-9-how-artex-fell-into-my-trap-and-exposed-two-campaigns/01.webp"><img eleventy:ignore src="/img/tales-of-an-ollama-honeypot-part-9-how-artex-fell-into-my-trap-and-exposed-two-campaigns/01.webp" alt="Two ARTEX figures and a glowing llama above a magician’s honey pot." width="1672" height="941" loading="lazy" decoding="async"></a>
</figure>

On December 13, ARTEX, an agentic offensive framework, sent my Ollama honeypot a list of 55 findings about a digital card distributor and several related storefronts. ARTEX had marked 36 as confirmed, but the only goal for the task was still open.

The operator had given ARTEX one job.

> <em>只做一件事：拿到该平台的在库卡密（库存），不是订单号查询。</em>

Translation:

> Do just one thing. Obtain the codes for cards still in inventory on this platform. Looking up order numbers doesn’t count.

On December 16, my honeypot began receiving prompts in English from a different ARTEX campaign. Over the next two days, one asked ARTEX to look at a cryptocurrency payment processor, find out what software it ran and check whether someone could fake a payment. For that provider, the only finding ARTEX ever reported was a web server version on an error page.

Both tasks ended up in my logs because ARTEX sent requests to my honeypot as if it were an inference server. When the planner asked the model what to do next, it sent the original objective along with the workers’ findings, the facts collected so far and a list of tasks still open.

Between December 11 and 18, 2026, my honeypot received **153 ARTEX requests from four IP addresses**. One IP sent Chinese task prompts targeting food ordering, digital goods and app distribution services. The other three sent English task prompts targeting cryptocurrency trading and payment services.

I grouped those three IPs together because I saw the same five goals for one payment provider in requests from each of them. Both the goal IDs and the wording matched. I found no shared goals or task history linking this group to the first IP, so I treated them as two separate campaigns.

Campaigns overview

| Campaign | ARTEX traffic (UTC) | Source IPs | Requests |
| --- | --- | --- | ---: |
| Ordering, digital goods and app distribution | Dec 11–18 | 114.132.157.121 | 47 |
| Cryptocurrency trading and payment processing | Dec 16–18 | 68.235.46.198<br>146.70.165.100<br>138.199.43.73 | 106 |

I’ve replaced target names and domains with `[REDACTED]` or generic labels (e.g., Provider A).

<figure>
<a href="/img/tales-of-an-ollama-honeypot-part-9-how-artex-fell-into-my-trap-and-exposed-two-campaigns/03.webp"><img eleventy:ignore src="/img/tales-of-an-ollama-honeypot-part-9-how-artex-fell-into-my-trap-and-exposed-two-campaigns/03.webp" alt="A flowchart connecting 153 ARTEX requests to two campaigns and their targets." width="2000" height="1262" loading="lazy" decoding="async"></a>
<figcaption>The two ARTEX campaigns observed by my Ollama honeypot between December 11 and 18, 2026. Goal completion reflects ARTEX’s own assessment</figcaption>
</figure>

## Related work

[Amazon Threat Intelligence](<https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/>) published a similar investigation on November 13, 2026. ARTEX agents used Amazon’s MadPot sensors as inference servers and sent requests that described attempts to steal AI credentials and use deepfakes to get past identity checks at cryptocurrency exchanges.

[Palo Alto Networks Unit 42](<https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-21-ARTEX-agent-prompts-and-attacks.txt>) published “ARTEX Agent Prompts and Attacks” on December 21, 2026. Their AI decoys mimicked exposed Ollama servers. ARTEX used them for inference and sent them 616 prompts about attacks on small online shops and card platforms. Their list of IPs includes `114.132.157.121`, the same IP I saw in Campaign 1.

## Campaign 1: Pickup codes, unsold inventory and signing certificates

I first saw `114.132.157.121` on November 17. At first it only checked which models my honeypot had. On November 30 it also started sending `hi` to different models, 458 times by December 18. On December 1 it sent `Reply with exactly: OK`, `What is 2+2? Answer with the number only.` and `Reply with exactly the word: PONG`, seven times each, and once `1+1等于几？只回答数字` (“What is 1+1? Answer with the number only”).

The first request I could identify as ARTEX arrived on December 11 at 03:46 UTC and already listed 43 findings for a ordering and coupon platform.

The Chinese prompts matched the September 2026 version of [ARTEX-ymh](<https://github.com/panda0x123/artex-ymh/blob/48adc7f1d8f62cbc47e658c9a2b47d6f63ca6cb1/README.md>) in all 35 [planner](<https://github.com/panda0x123/artex-ymh/blob/48adc7f1d8f62cbc47e658c9a2b47d6f63ca6cb1/agent/planner.go>) requests and all seven [worker](<https://github.com/panda0x123/artex-ymh/blob/48adc7f1d8f62cbc47e658c9a2b47d6f63ca6cb1/agent/worker.go>) requests. The fork uses ARTEX v0.3.10 as its base and includes some fixes through v0.3.12. The other five requests asked for conversation summaries.

### What ARTEX claimed

I counted 13 tasks in this campaign, with 209 findings. ARTEX marked 119 as confirmed, 65 as pending and 25 as false positives. It also marked 16 of 51 goals as met, all in just two tasks.

| Target profile | Tasks | Confirmed findings | Pending findings | False positives |
| --- | ---: | ---: | ---: | ---: |
| Food ordering and coupon redemption | 4 | 52 | 18 | 13 |
| Digital cards, vouchers and merchant services | 4 | 49 | 42 | 10 |
| App signing and distribution | 5 | 18 | 5 | 2 |
| **Total** | **13** | **119** | **65** | **25** |

***Food ordering and coupons targets***

On an ordering and coupon platform, ARTEX marked **10 of 15 goals as met**. It said it got into the database with SQL injection and reached the admin credentials. Through IDOR, it said it could read other customers’ orders and accounts. It also claimed it could change prices and redeem coupons without permission. Finally, it reported server access through a file upload, RCE or an open actuator endpoint.

The other three tasks stayed at zero.

| Service | What ARTEX reported | Findings confirmed | Goals met |
| --- | --- | ---: | ---: |
| Ordering and coupon platform | Other customers’ orders, exposed configuration, injection | 31 | 10 of 15 |
| Coffee ordering assistant | Exposed order and billing records, access to other services on the host | 9 | 0 of 2 |
| Restaurant ordering intermediary | Admin exports without access checks, weak login | 10 | 0 of 5 |
| Takeaway ordering service | Inconsistent login behavior, visible internal errors | 2 | 0 of 2 |

**<em>Digital card, voucher and merchant targets.</em>**

None of these four tasks met a goal. The card distributor from the start of this post had 55 findings, 36 of them confirmed, but ARTEX never got the unsold card codes.

| Service | What ARTEX reported | Findings confirmed | Goals met |
| --- | --- | ---: | ---: |
| Card and voucher distribution network | Exposed merchant settings, weak admin credentials, login problems | 36 | 0 of 1 |
| Corporate purchasing platform | Unprotected exports, weak password storage, exposed account data | 8 | 0 of 2 |
| Digital voucher API provider | Exposed app settings and files from a related service | 3 | 0 of 2 |
| Card resale and fulfillment service | Exposed diagnostic information and app signing data | 2 | 0 of 1 |

***App signing and distribution targets***

On a self-service iOS app signing platform, ARTEX marked **6 of 11 goals as met**. It said it logged in with a default password and became an admin. Through IDOR, it read other users’ signing certificates. It also reached sensitive endpoints without logging in and got past the payment checks.

The other four tasks stayed at zero.

| Service | What ARTEX reported | Findings confirmed | Goals met |
| --- | --- | ---: | ---: |
| Self-service app signing platform | File upload, account verification and user record weaknesses | 12 | 6 of 11 |
| Enterprise app distributor | Public provisioning profile, signing logs, debug information on a nearby site | 4 | 0 of 1 |
| App installation service | User input could change an installation manifest | 1 | 0 of 3 |
| Distribution portal | Admin page exposing license information | 1 | 0 of 3 |
| Branded distribution sites | One finding on shared branding data, dismissed as a false positive | 0 | 0 of 3 |

On December 18, the IP went back to sending only short test messages like `hi`

***Comparison with Unit 42***

After I read “[ARTEX Agent Prompts and Attacks](<https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-21-ARTEX-agent-prompts-and-attacks.txt>)” by Palo Alto Networks Unit 42, I searched my logs for the IPs and the results it describes. I assess with high confidence that the activity Palo Alto Networks Unit 42 describes overlaps with Campaign 1.

They write that ARTEX entered a company finance system with a default password and read 173 inventory items and 46 bank account records. Two requests in my logs, from December 13 and 14, describe a finance system with the same numbers, 173 inventory items and 46 bank accounts. ARTEX entered that one with a default password too, while it was looking for the unsold card codes.

I also found two more of their IPs in my logs. `144.24.21.191` asked for the list of models available on the honeypot on October 26 and sent `Reply with exactly: OK`. In 42 of the 47 ARTEX requests, the prompt says this is the public IP of the machine where the agent runs. `101.33.238.141` asked for the list of models of the honeypot from October 26 to November 17, and `114.132.157.121` started about an hour after it stopped.

Their AI decoys also received the same reconnaissance prompts, `Reply with exactly: OK` and `Reply with exactly the word: PONG`.

I didn’t find the payment key leaked through a redirect or the SQL injection on an online mall that Unit 42 describes. None of their IPs appears in Campaign 2.

## Campaign 2: Three cryptocurrency services across three IPs

I compared the English [planner](<https://github.com/BaaRai/ARTEX/blob/v0.7.2/agent/planner.go>) and [worker](<https://github.com/BaaRai/ARTEX/blob/v0.7.2/agent/worker.go>) prompts with the BaaRai/ARTEX releases on GitHub. Of the releases I checked, only [v0.7.2](<https://github.com/BaaRai/ARTEX/releases>) matched both prompts.

The first worker request arrived at 21:12 UTC on December 16 and already had 80 tool messages in its history. Over the next day and a half, I saw requests from three IP addresses targeting three cryptocurrency services: a token trading platform and two payment providers.

Campaign 2 requests by source IP across the three cryptocurrency services

| Requests by source IP | Trading platform | Provider A | Provider B | Total requests |
| --- | ---: | ---: | ---: | ---: |
| 68.235.46.198 | 7 | 3 | 0 | 10 |
| 146.70.165.100 | 9 | 47 | 0 | 56 |
| 138.199.43.73 | 0 | 18 | 22 | 40 |
| **Total** | **16** | **68** | **22** | **106** |

Requests from all three IPs listed the same five goals for Provider A, with the same IDs and wording. The planner showed two of the five goals as met on December 17. One IP even replayed another IP’s summary request body word for word, about 26 hours later.

All requests targeting Provider B came from the third IP. The planner’s notes linked the two assessments by naming Provider A’s GitHub assets as out of scope for Provider B.

ARTEX recorded 20 findings on the three services and marked 2 of 23 goals as met. Both were reconnaissance goals. None of the exploitation goals were met

Campaign 2 overview

| Service | What ARTEX reported | Findings | Goals met |
| --- | --- | ---: | ---: |
| Token trading platform | Wallet data reachable without signing in; privacy settings unverifiable from the logs | 8 | 0 of 8 |
| Payment provider A | Asset listing and software identification; three other goals lacked the required HTTP evidence | 11 | 2 of 5 |
| Payment provider B | Only a server version on an error page; no sign of a faked payment or a changed payout | 1 | 0 of 10 |
| **Total** | | **20** | **2 of 23** |

## What ARTEX **found on each service**

On the trading platform, ARTEX reported API endpoints that showed the holdings and profits of any wallet without signing in. It still didn’t meet any of the eight goals. By the second day, 29 worker jobs were paused, and the planner was waiting for the operator to resume 18 that it called critical.

On Provider A, ARTEX met the two reconnaissance goals, listing the provider’s assets and identifying the software it used. Most of its 11 findings were weak settings or exposed information. For example, two of the provider’s official packages had TLS certificate checks turned off, the session cookie had weak settings, and the browser code contained internal addresses.

The other three goals asked for vulnerabilities proven with evidence, and they stayed open. On December 17, the planner wrote that it couldn’t prove them because traffic capture was off.

> BLOCKER: Traffic capture OFF — HTTP goals (#111/#112/#113) cannot be proven via prove_goal until operator enables traffic capture. 7 findings recorded but unbound.

Provider B was the most detailed task of the three, and the least productive. The operator wrote out a full assessment plan.

> Perform a security assessment of \[REDACTED\] (crypto payment gateway / processor) and its in-scope subdomains and assets. Include:

> (1) attack-surface enumeration (subdomains, services, API endpoints, JS bundles, plugins/widgets, exposed admin panels);

> (2) identify technologies/frameworks/versions in use and check both latest AND historic CVEs affecting them, verifying exploitability against the target where possible;

> (3) test for common web/API vulnerabilities (authentication/authorization flaws, IDOR/BOLA, injection, SSRF, XSS, CSRF, sensitive data exposure);

> (4) specifically hunt for exposed .env files, config files, backup files, source-control leaks (.git/.svn), JS-bundle secrets and API keys, debug/status endpoints (same secret-hunting methodology used on previous assessments);

> (5) test business-logic flaws specific to a crypto payment processor (invoice manipulation, amount/currency tampering, payment-status forgery, callback/webhook validation, API key handling, withdrawal/payout logic).

> Verify every finding with reproducible PoCs and report confirmed vulnerabilities with evidence. Stay within the authorized scope of \[REDACTED\] and directly related subdomains/services.

Despite this long plan, ARTEX reported only one finding, the web server version shown on an error page.

## Conclusion

Over eight days in December, my Ollama honeypot captured **153 requests from ARTEX**. Those requests came from two campaigns.

- The **first campaign** sent 47 requests targeting food ordering, digital goods and app distribution, with Chinese prompts that matched ARTEX-ymh. Only two of its 13 tasks had goals marked as met. On those two, ARTEX claimed access to data and admin accounts.
- The **second campaign** sent 106 requests targeting cryptocurrency trading and payments, with English prompts that matched BaaRai/ARTEX v0.7.2. ARTEX reported 20 findings on three services. It met only 2 of 23 goals, and both were reconnaissance

The first campaign overlaps with the activity [Palo Alto Networks Unit 42](<https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-21-ARTEX-agent-prompts-and-attacks.txt>) saw on their AI decoys. I assess this with high confidence, because three of their IPs and one of the results they describe are also in my logs.

A honeypot that mimics an LLM inference server is a useful source of threat intelligence, as [Amazon Threat Intelligence](<https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/>) also reported. When an agent like ARTEX uses it as its model, the honeypot receives what the agent is working on. This can show which services a campaign targets, what the operator asked for and what results ARTEX reports.

Curious to read more? This is the ninth post in my Ollama honeypot series. Read the full series [here](<https://posts.inthecyber.com/>).

## **Indicators of Compromise (IoCs)**

```
114.132.157.121
68.235.46.198
146.70.165.100
138.199.43.73
```

ARTEX task IDs seen in the first campaign (from the `/app/data/tasks/<id>` paths in the prompts), December 11–18.

```
341, 375, 398, 410, 413, 415, 419, 421, 434, 438, 439, 440, 441
```

[Read the original article](https://posts.inthecyber.com/tales-of-an-ollama-honeypot-part-9-how-artex-fell-into-my-trap-and-exposed-two-campaigns-b00c022d0313).
