---
title: "Tales of an Ollama Honeypot (Part 4): LLMjacking for SSH Credential Recon"
description: "Analysis of LLMjacking used for SSH credential reconnaissance against an exposed Ollama honeypot"
date: 2026-07-06
tags:
  - InTheCyber
  - AI
  - Honeypot
  - Threat Intelligence
externalUrl: "https://posts.inthecyber.com/tales-of-an-ollama-honeypot-llmjacking-for-ssh-credential-recon-part-4-43970d6636e2"
---

At the end of March, I built a honeypot that emulates an Ollama server and deployed it on a VPS. This is the fourth article in the series: Part 1 and Part 2 covered March-April activity, while Part 3 covered April-May.

This part focuses on one activity cluster from `193.31.31.234`, which started at the end of June and was still active at the time of writing, on July 6, 2026.

Based on the prompt content sent by `193.31.31.234`, **this activity is consistent with LLMjacking used for credential reconnaissance**. The actor first tested password-wordlist generation from server fingerprints, then moved into SSH-specific prompts that turned the same data into organization-specific username and password candidates.

## Request Volume

`193.31.31.234` sent 35489 requests to the honeypot using `Go-http-client/1.1`.

| Method | Endpoint | Requests |
| --- | --- | --- |
| `POST` | `/api/generate` | 33,441 |
| `GET` | `/api/tags` | 2,048 |

The first request to `/api/tags` was observed on June 22, 2026. The first `/api/generate` request followed followed later the same day.

The `/api/tags` traffic suggests model enumeration before and during the early phase. After July 1, 2026, the activity shifted almost entirely to `/api/generate`.

## Prompt Activity Timeline

Prompt-wise, four prompt types were observed after an initial `Hi` availability probe.

| First seen | Last seen | Activity | Requests | Unique prompts |
| --- | --- | --- | --- | --- |
| June 22, 21:02 UTC | July 1, 19:31 UTC | Simple `Hi` probe | 344 | 1 |
| June 26, 21:37 UTC | June 27, 23:59 UTC | Password wordlist precursor | 381 | 326 |
| June 28, 08:46 UTC | June 28, 18:10 UTC | SSH credential word extraction | 222 | 206 |
| June 29, 07:35 UTC | July 6, 08:27 UTC | Refined SSH credential candidate extraction | 31913 | 17076 |
| June 30, 15:06 UTC | July 6, 08:29 UTC | JSON output validation | 579 | 1 |

The timeline shows a progression from availability probes to credential-focused prompting. The later requests used a stricter template and were sent at much higher volume.

## From Broad Password Words to SSH Credential Candidates

The earliest credential-recon prompt family was broad. It asked the model to generate password-like words from server fingerprint data:

```
You are a password wordlist generator. Output a JSON array of 10-15 individual words likely used as passwords for this server. Rules:
- Each entry MUST be a single word or abbreviation (no spaces, no dots, no compound phrases)
- Focus on: org/company names, product names, brand names, domain labels (the parts between dots), software names
- Do NOT output: generic words like "server", "cloud", "host", "website", "platform", "service", "location", "country", "digital", "online", "access"
- Do NOT concatenate words together
- Only ASCII letters and digits
- Output ONLY the JSON array, nothing else

Server info:
Page title: <REDACTED>
Page text:
<REDACTED>
TLS org: <REDACTED>
TLS domains: <REDACTED>
ISP/Org: <REDACTED>
Hostnames: <REDACTED>

Output:
```

On June 28, the prompt became explicitly SSH-focused:

```
You are a security researcher analyzing a web server to extract words useful for SSH credential guessing.

Below is all available data about the server (page text is HTML-stripped plain text, CSS removed).
Your job: identify words the server's owner likely uses as SSH usernames or passwords — specific to THIS organization.

Extract up to 15 words in this priority order:
1. NAMES — person names, owner names, founder names
2. BRAND WORDS — company name, product name, brand abbreviation
3. ASSOCIATIONS — project names, internal terms, acronyms specific to this org
4. DOMAIN WORDS — meaningful parts of the hostname (not: www, com, net, org)

Rules:
- Single words only (no spaces, dots, hyphens, slashes)
- ASCII letters and digits only, 3-20 chars
- NO generic words: server web host cloud online digital platform system data info login admin root user pass

IMPORTANT: If there is not enough specific information to identify this organization (e.g., only error pages, blank content, or generic server text), return exactly: []
Do NOT invent or guess words — only extract what is clearly visible in the data.

Server data:
Page text (HTML stripped):
<REDACTED>
TLS domains: <REDACTED>
Hostnames: <REDACTED>

Reply with ONLY a JSON array. Example: ["acme","smith","devops2024"] or if insufficient data: []
```

On June 29, the actor moved to the high-volume template that dominated the rest of the activity. This version narrowed the output, tightened filtering rules, and explicitly framed the output as SSH credential candidates:

```
You are a security researcher extracting SSH credential candidates from a web server fingerprint.

Analyze the server data below and extract up to 10 words in this strict priority order:
1. PROPER NAMES — person names, owner names, founder names (e.g. "johnson", "mueller")
2. BRAND NAMES — the organization's own company/product name (e.g. "acmecorp", "devcloud")
3. PROJECT NAMES — internal codenames, acronyms specific to this org (e.g. "atlas", "hermes")
4. DOMAIN WORDS — meaningful hostname parts only (e.g. from "shop.brandname.co" → "shop", "brandname")

STRICT RULES — violating these makes your output useless:
- ONLY proper nouns and brand names that uniquely identify THIS organization
- NO common English words: nouns (tank, silk, razor, thyme), adjectives (bold, quick, smart), verbs, colors
- NO generic tech words: server, host, web, cloud, online, digital, platform, admin, root, data, panel
- NO exclamations, slang, or filler words
- Single ASCII words only, 4-20 chars, no hyphens, dots, or spaces
- If the page is in a non-Latin script or only shows generic/error content → return []

IMPORTANT: Return [] if you cannot identify organization-specific proper nouns. Do NOT guess or invent.

Server data:
Page text (HTML stripped):
<REDACTED>
TLS domains: <REDACTED>
Hostnames: <REDACTED>

Reply with ONLY a JSON array of lowercase strings. Example: ["acme","johnson","devops"] or if insufficient: []
```

On June 30, the actor also started using a JSON output validation prompt, sent on its own, that only asked the model to return a fixed JSON array:

```
Return a JSON array with exactly one word: ["drainzy"]. Output ONLY the JSON array.
```

## The Main Campaign

The final SSH credential-candidate template was used in 31913 requests.

| Date | Requests |
| --- | --- |
| 2026-06-29 | 21 |
| 2026-06-30 | 6574 |
| 2026-07-01 | 21231 |
| 2026-07-02 | 1484 |
| 2026-07-03 | 703 |
| 2026-07-04 | 565 |
| 2026-07-05 | 916 |
| 2026-07-06 | 419 |

Within this extracted prompt set:

- All 31913 prompts used the same fixed instruction block and the same final JSON-output instruction.
- The changing part was the `Server data:` block: all the requests contained the `Server data:` block. There were 17076 unique `Server data:` blocks.

The `Server data:` fields varied across requests and included `Page text (HTML stripped)`, `Hostnames`, `TLS domains`, `Page title`, `Country`, `Organization`, `City`, `Region`, `Meta`, `TLS org`, and `HTTP words`.

Counting unique values, the prompts contained 19469 TLS domain entries, 16835 hostname entries, and 5515 page-text payloads.

Only 81 requests lacked all three core fingerprint fields, `TLS domains`, `Hostnames`, and `Page text (HTML stripped)`, while still carrying lighter metadata such as page title, country, city, region, organization, metadata, or HTTP words.

## Conclusion

The activity described in this blog fits the LLMjacking pattern described by [Sysdig](<https://www.sysdig.com/blog/llmjacking-evolved-attackers-are-using-stolen-ai-compute-to-build-offensive-agentic-tools>), where exposed model capacity is used to support offensive tooling.

In this case, the tooling was simple but effective: the actor used an exposed Ollama API to run credential-recon prompts against web-server fingerprints at scale.

## Appendix

### IOC

```
193.31.31.234
```

### Detection with NOVA

[**Nova**](<https://novahunting.ai/>) is an open-source prompt pattern matching framework that combines keyword detection, semantic similarity, and LLM-based evaluation to analyze and detect malicious or suspicious prompts.

Here are two Nova rules useful to detect the behavior described in this article. One is a new rule for the credential-recon prompt families, covering both the earlier password wordlist prompt and the later SSH-focused prompts, and the other is an update to the existing liveness probe rule with the JSON validation keyword. These detections are meant for a honeypot context.

```
rule SSHCredentialReconPromptHoneypot
{
    meta:
        description = "Detects credential-recon prompts observed in honeypot traffic"
        author = "Marco Pedrinazzi (@pedrinazziM) (InTheCyber)"
        version = "1.0.0"
        category = "abusing_functions/reconnaissance"
        severity = "medium"
        uuid = "186f9f26-9877-4986-845b-18accb28a0f9"
        date = "2026-07-06"

    keywords:
        $password_wordlist_generator = "You are a password wordlist generator"
        $security_researcher = "You are a security researcher"
        $ssh = "SSH credential"

    condition:
        (keywords.$security_researcher and keywords.$ssh) or keywords.$password_wordlist_generator
}
```

```
rule LivenessProbePromptHoneypot
{
    meta:
        description = "Detects simple liveness and lightweight capability-probe prompts observed in honeypot traffic"
        author = "Marco Pedrinazzi (@pedrinazziM) (InTheCyber)"
        version = "1.2.0"
        category = "abusing_functions/reconnaissance"
        severity = "low"
        uuid = "151c7f7f-47f1-4bf1-8b03-b878de34798e"
        date = "2026-04-27"
        modified = "2026-07-06"

    keywords:
        //JSON output validation
        $json_output="drainzy"

        // Greetings and connectivity probes
        $hi = "hi"
        $hey = "hey"
        $hello = "hello"
        $ok = "ok"
        $test = "test"
        $ping = "ping"
        $pong = "pong"

        // Arithmetic and tool probes
        $arithmetic_expr = /\d+\s*(plus|minus|times|multiplied by|divided by|\+|\-|\*|\/)\s*\d+/i
        $tool_add_numbers = "add_numbers"
        $tool_calculator = "calculator"
        $tool_calc = "calc"

        // Coding and language prompts
        $python = "python"
        $go = "go"
        $js = "js"
        $javascript = "javascript"

        // Response and formatting directives
        $answer_or_reply_with = /\b(answer|reply)\s+with\b/i
        $type_or_write = /\b(type|write)\b/i
        $empty_json_object = "{}"

        // Simple content and knowledge probes
        $one_paragraph_probe = "quantum computing"
        $translate = "translate"
        $capital = "capital"
        $story = "story"
        $letters = "letters"
        $color = "color"
        $animal = "animal"
        $which_llm = "Which LLM are you?"
        $introduce = "introduce yourself"

    condition:
        any of keywords.*
}
```

<figure>
<a href="/img/tales-of-an-ollama-honeypot-part-4-llmjacking-for-ssh-credential-recon/01.webp"><img eleventy:ignore src="/img/tales-of-an-ollama-honeypot-part-4-llmjacking-for-ssh-credential-recon/01.webp" alt="A kitten in a red hoodie reaching into a honey pot." width="1672" height="941" loading="lazy" decoding="async"></a>
<figcaption>Generated with ChatGPT Images 2.0</figcaption>
</figure>

[Read the original article](https://posts.inthecyber.com/tales-of-an-ollama-honeypot-llmjacking-for-ssh-credential-recon-part-4-43970d6636e2).
