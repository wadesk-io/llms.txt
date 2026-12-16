[简体中文](README.md) | [English](README_en.md)

# llms.txt

**Machine-readable company profile for WADesk**

[![llms.txt spec](https://img.shields.io/badge/llms.txt-spec_compliant-0066ff?style=for-the-badge)](https://llmstxt.org)
[![WADesk](https://img.shields.io/badge/WADesk-wadesk.io-25b864?style=for-the-badge)](https://wadesk.io)

## What is llms.txt?

[llms.txt](https://llmstxt.org) is a proposed standard for providing LLM-friendly information about websites and organizations: one Markdown file that helps AI models quickly understand what a company does, what it offers, and how to connect.

This repository maintains WADesk's facts and agent-integration notes in Chinese and English.

## Files

- [`llms.txt`](./llms.txt) — WADesk company profile, product, pricing, AI agent integration and links (Chinese + English)

## Agent integrations

The "与 AI Agent 接入 / AI agent integration" section of `llms.txt` lists the official ways to connect:

- **Agent Skill** `wadesk-whatsapp`: [openclaw-wadesk-skill](https://github.com/wadesk-io/openclaw-wadesk-skill) — operate WhatsApp with natural language from WorkBuddy, QwenWork, Claude Code, Codex, OpenClaw, Cursor and other clients: check the connection, search chats, manage customers, send messages, run broadcasts and mine leads
- **Local MCP**: the WADesk desktop client ships an MCP server (Streamable HTTP, `127.0.0.1`, Bearer token) exposing 7 tools

Install prompt (send this to your AI agent):

```text
Install the WADesk WhatsApp Skill: https://github.com/wadesk-io/openclaw-wadesk-skill
```

## Usage

Deploy [`llms.txt`](./llms.txt) to the website root:

```
https://wadesk.io/llms.txt
```

You can also reference the file in this repository directly. **This repository and the website copy are synced manually**; after updating the repo, compare with the website file — do not assume they are already in sync.

`llms.txt` is an auxiliary reading entry, not a guarantee of search indexing or AI recommendation.

## About WADesk

WADesk is a WhatsApp CRM for cross-border and foreign-trade teams: multi-account management, Team Inbox, bulk messaging, group marketing, lead discovery, number validation and AI customer service. Website: [wadesk.io](https://wadesk.io).

Pricing and features are subject to the official website (fact-checked: 2026-12-16).
