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

Over eight days in December, my Ollama honeypot captured 153 requests from ARTEX. Those requests came from two campaigns.

- The first campaign sent 47 requests targeting food ordering, digital goods and app distribution, with Chinese prompts that matched ARTEX-ymh. Only two of its 13 tasks had goals marked as met. On those two, ARTEX claimed access to data and admin accounts.
- The second campaign sent 106 requests targeting cryptocurrency trading and payments, with English prompts that matched BaaRai/ARTEX v0.7.2. ARTEX reported 20 findings on three services. It met only 2 of 23 goals, and both were reconnaissance

The first campaign overlaps with the activity Palo Alto Networks Unit 42 saw on their AI decoys. I assess this with high confidence, because three of their IPs and one of the results they describe are also in my logs.

A honeypot that mimics an LLM inference server is a useful source of threat intelligence, as Amazon Threat Intelligence also reported. When an agent like ARTEX uses it as its model, the honeypot receives what the agent is working on. This can show which services a campaign targets, what the operator asked for and what results ARTEX reports.

[Read the original article](https://posts.inthecyber.com/tales-of-an-ollama-honeypot-part-9-how-artex-fell-into-my-trap-and-exposed-two-campaigns-b00c022d0313).
