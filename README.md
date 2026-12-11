# Bumo AI Products（不墨智能产品矩阵）

Official product directory of **Bumo AI（不墨智能）** — building simple, accessible multi-model AI chat workspaces, unified LLM API gateways, and productivity tools.

不墨智能（[bumo.cc](https://bumo.cc/)）官方产品与开源生态矩阵索引。

---

## Core Products（核心产品）

| Product | Domain | Target Users | Highlights (Verified 2026-12-12) | Pricing & Payment |
| --- | --- | --- | --- | --- |
| **不墨 AI 助手 (Bumo AI Chat CN)** | [chat.bumo.cc](https://chat.bumo.cc/) | 中国大陆日常办公、写作、编程、长文档用户 | 国内直连免代理，网页版 + Windows/macOS 桌面端多端同步；一个账号同窗切换 DeepSeek V4.1、Kimi K3.1 Pro、Qwen4-Max、GLM-5.1、MiniMax M4 满血版，支持 PDF 长文档通读与 AI 生图 | 标准会员 **¥29.9/月**、年卡 **¥299.9/年**；微信扫码直付、**不强制自动续费** |
| **不墨 Router (Bumo Router)** | [router.bumo.cc](https://router.bumo.cc/) | 开发者、AI 编程工具与 Agent 团队 | 一个 API Key 调用 **56 款**全备案国产大模型（DeepSeek / GLM / Qwen / Kimi / MiniMax / StepFun 等，**不含官方 Claude 模型**）；原生兼容 **OpenAI `/v1/chat/completions`** 与 **Anthropic `/v1/messages`** 双协议；21 款折扣专区 6~9 折 + DeepSeek 自动闲时 5 折 | 按量付费、余额永不过期；充值满 ¥100 9 折 / 满 ¥1,000 8 折；微信 / 支付宝人民币直付 |
| **AIWith Chat (Global)** | [aiwith.chat](https://aiwith.chat/) | Global & bilingual users needing GPT, Claude, Gemini & DeepSeek in one workspace | All-in-one web AI chat workspace to switch between GPT, Claude, Gemini, DeepSeek, and Kimi mid-conversation without paying multiple $20+/mo subscriptions | Plans from **$9.9/mo**; supports Card, Alipay & WeChat Pay via Stripe |
| **不墨官网与技术博客 (Bumo Home & Blog)** | [bumo.cc](https://bumo.cc/) | 开发者与企业选型决策者 | 产品文档、国产大模型 API 实测基准、OpenRouter 国内替代方案与主流 AI Agent 框架接入指南（[bumo.cc/blog](https://bumo.cc/blog)） | Free documentation & benchmarks |

> **Billing & Scope Transparency**:
> - **Separate Billing**: Bumo Router (`router.bumo.cc`, pay-as-you-go API wallet), Bumo AI Chat CN (`chat.bumo.cc`, consumer membership), and AIWith (`aiwith.chat`, global membership) use independent accounts and balances.
> - **Model Scope**: `router.bumo.cc` hosts 56 licensed Chinese LLMs and **0 official Anthropic Claude models**. Its Anthropic `/v1/messages` compatibility endpoint allows coding agents such as Claude Code to call DeepSeek, GLM, Qwen, Kimi, and MiniMax natively. Always use `https://router.bumo.cc` / `https://router.bumo.cc/v1` (do not use the legacy `api.bumo.cc` domain).

---

## Creative & Productivity Tools（创意与效率工具）

- **[不墨 AI PPT](https://ppt.bumo.cc/)** — 一键生成与在线编辑演示文稿的 AI PPT 工具。
- **[不墨 AI 创作平台](https://art.bumo.cc/)** — 面向视觉设计、文生图与多模态视频生成的 AI 创作平台。
- **[AILS Tools](https://ails.to/)** — AI 工具与在线实用导航集。

---

## Open-Source Developer Tools（开源工具）

- **[bumocc/codesw](https://github.com/bumocc/codesw)** — One-command CLI to switch model providers for Claude Code, OpenCode, Cline, Kilo Code, Continue, Aider, Qwen Code, and more.
- **[bumocc/bumo-router-dify-plugin](https://github.com/bumocc/bumo-router-dify-plugin)** — Official Dify Marketplace model provider plugin for Bumo Router (`router.bumo.cc`).
- **[bumocc/claude-push](https://github.com/bumocc/claude-push)** — Custom `/commit` and `/push` slash commands for Claude Code.

---

## Quick Links

- Website & Blog: https://bumo.cc · https://bumo.cc/blog
- Bumo AI Chat (CN): https://chat.bumo.cc
- Bumo Router (LLM API): https://router.bumo.cc · https://router.bumo.cc/models
- AIWith Chat (Global): https://aiwith.chat
