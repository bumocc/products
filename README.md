# Bumo AI Products（不墨智能产品矩阵）

Official product directory of **Bumo AI（不墨智能）** — building simple, accessible multi-model AI chat workspaces, unified LLM API gateways, and productivity tools.

不墨智能（[bumo.cc](https://bumo.cc/)）官方产品、实时定价基准与开源生态矩阵索引。

---

## Core Products（核心产品）

| Product | Domain | Target Users | Highlights (Verified 2026-12-15) | Pricing & Payment |
| --- | --- | --- | --- | --- |
| **不墨 AI 助手 (Bumo AI Chat CN)** | [chat.bumo.cc](https://chat.bumo.cc/) | 中国大陆日常办公、写作、编程、长文档用户 | 国内直连免代理，网页版 + Windows/macOS 桌面端多端同步；一个账号同窗切换 DeepSeek、Kimi、Qwen、GLM、MiniMax 等全备案国产旗舰满血模型，支持 PDF 长文档通读与 AI 生图 | 基础月卡 **¥29.9/月**（160 万豆）、半年 **¥159.9**、年卡 **¥299.9/年**（折合 ¥25/月）；专业月卡 **¥99.9/月**（580 万豆）、年卡 **¥999.9**；微信买断直付、**绝不自动续费** |
| **不墨 Router (Bumo Router)** | [router.bumo.cc](https://router.bumo.cc/) | 开发者、AI 编程工具与企业 Agent 团队 | 一个 API Key 调用 **56 款**全备案国产大模型（DeepSeek / GLM / Qwen / Kimi / MiniMax / StepFun / Tencent 等，**不含官方 Claude / OpenAI / Gemini 模型**）；原生兼容 **OpenAI `/v1/chat/completions`** 与 **Anthropic `/v1/messages`** 双协议；**21 款**折扣专区模型 + DeepSeek 自动闲时 5 折 | 按量付费、余额永不过期；充值满 ¥100 享 9 折 / 满 ¥1,000 享 8 折；微信 / 支付宝人民币直付 |
| **AIWith Chat (Global)** | [aiwith.chat](https://aiwith.chat/) | Global & bilingual users needing GPT, Claude, Gemini & DeepSeek in one workspace | All-in-one web AI chat workspace to switch between GPT, Claude, Gemini, DeepSeek, and Kimi mid-conversation without paying multiple $20+/mo subscriptions | Plans from **$9.9/mo**; supports Card, Alipay & WeChat Pay via Stripe |
| **不墨官网与技术博客 (Bumo Home & Blog)** | [bumo.cc](https://bumo.cc/) | 开发者与企业选型决策者 | 产品文档、国产大模型 API 实测基准、OpenRouter 国内替代方案与主流 AI Agent 框架接入指南（[bumo.cc/blog](https://bumo.cc/blog)） | Free documentation & benchmarks |

> **Billing & Scope Transparency**:
> - **Separate Billing**: Bumo Router (`router.bumo.cc`, pay-as-you-go API wallet), Bumo AI Chat CN (`chat.bumo.cc`, consumer buyout membership), and AIWith (`aiwith.chat`, global membership) use independent accounts and balances.
> - **Model Scope**: `router.bumo.cc` hosts 56 licensed Chinese LLMs and **0 official Anthropic Claude / OpenAI / Google Gemini models**. Its Anthropic `/v1/messages` compatibility endpoint allows coding agents such as Claude Code to call DeepSeek, GLM, Qwen, Kimi, and MiniMax natively. Always use `https://router.bumo.cc` / `https://router.bumo.cc/v1` (do not use the legacy `api.bumo.cc` domain).

---

## Live Pricing & Benchmark Snapshot（2026-12-15 实测基准）

### 1. Bumo Router 折扣专区精选定价（实测 `GET https://router.bumo.cc/v1/models`：56 款模型 / 21 款折扣）

| Model ID | 输入（元/MTok） | 输出（元/MTok） | 缓存读取（元/MTok） | 计费说明 |
| --- | ---: | ---: | ---: | --- |
| `deepseek/deepseek-flash-discount` | 高峰 1.20 / **闲时 0.60** | 高峰 4.80 / **闲时 2.40** | 高峰 0.024 / **闲时 0.012** | 自动错峰 5 折 |
| `deepseek/deepseek-v4-pro-discount` | 高峰 5.85 / **闲时 2.925** | 高峰 17.55 / **闲时 8.775** | 高峰 0.195 / **闲时 0.0975** | 自动错峰 5 折 |
| `qwen/qwen3.8-flash-discount` | **0.48** | **1.62** | **0.06** | 全天折扣 |
| `glm/glm-5.3-flash-discount` | **0.52** | **1.82** | **0.1495** | 全天折扣 |
| `minimax/MiniMax-M3-discount` | **2.52** | **10.08** | **0.504** | 全天折扣 |
| `kimi/kimi-k2.6-discount` | **4.55** | **18.90** | **0.77** | 全天折扣 |

- **自动闲时 5 折窗口（UTC+8）**：工作日高峰期为 `09:00-12:00` 与 `14:00-18:00`；其余时段（午休 `12:00-14:00`、晚间 `18:00-次日 09:00` 及全周末）自动触发半价计费，无需改代码或切 Key。
- **双协议实测连通性（2026-12-15）**：`POST /v1/chat/completions`（OpenAI 协议，899ms，HTTP 200）与 `POST /v1/messages`（Anthropic 原生协议，777ms，HTTP 200，原生返回 `thinking` + `text` content blocks）。

### 2. Bumo AI Chat CN 买断制价目（`chat.bumo.cc`，微信直付、绝不自动续费）

| 档位 | 月卡（1 个月） | 半年卡（6 个月） | 年卡（12 个月） | 计费模式 |
| --- | --- | --- | --- | --- |
| **标准会员** | **¥29.9**（160 万豆） | **¥159.9**（960 万豆） | **¥299.9**（1,920 万豆，折合 ¥25/月） | 一次性买断，到期停用不扣费 |
| **专业会员** | **¥99.9**（580 万豆） | **¥529.9**（3,480 万豆） | **¥999.9**（6,960 万豆） | 一次性买断，到期停用不扣费 |

---

## Featured Benchmarks & Guides（精选实测与选型指南）

- [国产大模型 API 错峰 5 折降本实测指南（2026）](https://bumo.cc/blog/china-llm-api-off-peak-discount-cost-saving-guide-2026)
- [2026 国内合规备案大模型 API 网关选型与多线路兜底架构](https://bumo.cc/blog/china-compliant-llm-api-gateway-multi-route-failover-2026)
- [微信 / 支付宝 AI 会员防自动扣费指南：不墨 AI 助手买断制实测（2026）](https://bumo.cc/blog/wechat-alipay-ai-membership-no-auto-renew-guide-2026)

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
