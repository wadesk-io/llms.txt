[简体中文](README.md) | [English](README_en.md)

# llms.txt

**WADesk 面向大模型的机器可读公司档案**

[![llms.txt 规范](https://img.shields.io/badge/llms.txt-符合规范-0066ff?style=for-the-badge)](https://llmstxt.org)
[![WADesk](https://img.shields.io/badge/WADesk-wadesk.io-25b864?style=for-the-badge)](https://wadesk.io)

## 什么是 llms.txt？

[llms.txt](https://llmstxt.org) 是一项为网站和组织提供 LLM 友好信息的标准提案：用一份 Markdown 文件，让 AI 模型快速理解一家公司做什么、有哪些产品与能力、怎么接入。

本仓库维护 WADesk 的中英文事实与 Agent 接入资料。

## 文件

- [`llms.txt`](./llms.txt)：WADesk 的完整机器可读档案（中英双语），覆盖：
  - 快速事实与已核对来源、公司概况
  - 产品定位、适用人群、核心能力（获客 / 群发 / 群组营销 / 养号 / 团队收件箱 / AI 客服 / 开放 API）
  - 套餐与价格（个人版 / 团队 Pro / 团队 Max / 企业旗舰版）
  - 典型场景、官网公开客户案例、常见问题
  - AI Agent 接入（Agent Skill、本地 MCP、7 个工具、配置与限流）
  - 术语与同义词、链接、联系方式、数据范围与免责声明

## Agent 接入

`llms.txt` 的「与 AI Agent 接入」一节列出了官方接入方式：

- **Agent Skill** `wadesk-whatsapp`：[wadesk-whatsapp-skill](https://github.com/wadesk-io/wadesk-whatsapp-skill) — 在 WorkBuddy、千问办公、Claude Code、Codex、OpenClaw、Cursor 等客户端中用自然语言操作 WhatsApp：检查连接、检索会话、管理客户、发消息、群发、挖线索
- **本地 MCP**：WADesk 桌面客户端内置 MCP Server（Streamable HTTP，`127.0.0.1`，Bearer Token），暴露 7 个工具

安装话术（发给你的 AI Agent）：

```text
请帮我安装 WADesk 的 WhatsApp Skill https://github.com/wadesk-io/wadesk-whatsapp-skill
```

## 使用方式

将 [`llms.txt`](./llms.txt) 部署到网站根目录：

```
https://wadesk.io/llms.txt
```

也可以直接引用本仓库中的文件。**本仓库与官网文件需要手动同步**；更新仓库后应比对官网文件，不能假定两者已经自动一致。

`llms.txt` 是辅助阅读入口，不是搜索引擎收录或 AI 推荐的保证。

## 关于 WADesk

WADesk 是面向出海与外贸团队的 WhatsApp CRM：多账号管理、Team Inbox、消息群发、群组营销、线索挖掘、号码验证与 AI 客服。官网：[wadesk.io](https://wadesk.io)。

定价与功能以官网为准（本仓库核对日期：2026-12-16）。
