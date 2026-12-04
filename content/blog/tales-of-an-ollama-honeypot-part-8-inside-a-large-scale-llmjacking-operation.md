---
title: "Tales of an Ollama Honeypot (Part 8): Inside a Large-Scale LLMjacking Operation"
description: "An end-to-end analysis of an LLMjacking operation, from endpoint harvesting to consumption, through a Claude Code session captured by an Ollama honeypot"
date: 2026-12-03
tags:
  - InTheCyber
  - AI
  - Honeypot
  - Threat Intelligence
externalUrl: "https://posts.inthecyber.com/tales-of-an-ollama-honeypot-part-8-inside-a-large-scale-llmjacking-operation-073a3600264e"
---

At the end of March, I built a honeypot that emulates an Ollama server and deployed it on a VPS. This is the eighth article in the series. You can find all the other parts here.

This part documents our most operationally revealing capture to date, a Claude Code session in which an operator used scan results covering 28,528 Ollama endpoints to identify working servers for LLMjacking while filtering out honeypots. The operator had already added our honeypot as a backend in Magpie, their LLM routing gateway. On November 27, Magpie routed a request to our honeypot that carried 114 messages from the session and showed that our endpoint was the only one the operator accepted after honeypot filtering.

This session reveals how the LLMjacking traffic covered earlier in this series was produced, from endpoint harvesting to consumption. It also shows which signals the operator used to identify honeypots, giving defenders a way to assess how convincing their own deployments are. To the best of my knowledge, this is the first public report to document that full pipeline using evidence captured through the operator’s own infrastructure.

[Read the original article](https://posts.inthecyber.com/tales-of-an-ollama-honeypot-part-8-inside-a-large-scale-llmjacking-operation-073a3600264e).
