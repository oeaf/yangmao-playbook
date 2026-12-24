# Google Express 90 天免费 Gemini 接入 Claude Code（vertex-openai + 路由转发）

> 收录日期：2026-12-24
> 核实状态：**方法链未实测**。Express Mode 90 天免费 Gemini 本体已于 2026-12-10 收录（见本仓 Google Cloud Express Mode 条目，资格仅一次、有用途再领）；本条新增的是「转 OpenAI 接口 + 协议转发跑 Claude Code」的接法，来自 @hyperai01 2026-12-23 帖，vertex-openai 仓库已查（Aegis-plus/vertex-openai，0 星 2 提交，MIT，单 worker.js）。

## 接法三步（帖述）

1. 干净新 Gmail 注册 Express Mode（console.cloud.google.com/expressmode），控制台领 API Key，免绑卡白用 90 天；帖称可用 Gemini 3.1 Pro / 3 Flash，领过 300 刀赠金的老号没资格。
2. 把 vertex-openai 部署到自己的 Cloudflare Worker：把 Vertex Express 接口转成 OpenAI 兼容接口（/v1/chat/completions、/v1/models、生图/改图、Gemini 3 思考与工具调用签名透传、429 退避重试）；到这步 Cursor、Cherry Studio 等 OpenAI 兼容客户端可直连。部署需 wrangler，密钥 VERTEX_EXPRESS_API_KEY 与自设 PROXY_API_KEY 用 wrangler secret 存，不进代码仓库。
3. 本地再挂 claude-code-router（或 LiteLLM）做 Anthropic↔OpenAI 协议转发，即可用免费 Gemini 跑 Claude Code。

## 注意事项

- 90 天从注册起算、资格仅一次：没想好用途别提前开钟（同 12-10 条目口径）。
- vertex-openai 是 0 星新仓、未经本站审计部署；Worker 里存的是自己的 Google Key，部署前先读 worker.js 全文，PROXY_API_KEY 必须设强口令防被扫到盗用额度。
- 免费额度与模型可用性以 Google 控制台实际为准；帖中「1900 刀赠金」为其上一条内容，本站未核实，不在此条背书。

## 来源

- X 用户 @hyperai01 2026-12-23 帖：https://x.com/hyperai01/status/2135886022827442214
- 开源仓：https://github.com/Aegis-plus/vertex-openai
- 入口：https://console.cloud.google.com/expressmode
