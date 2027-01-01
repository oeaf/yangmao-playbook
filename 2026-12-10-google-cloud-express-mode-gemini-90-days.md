# Google Cloud Express Mode：免费用 90 天 Gemini（免绑卡）

> 收录日期：2026-12-10
> 核实状态：**已核实**——Google Cloud 官方文档明文确认（见文末来源），非小道消息。

## 是什么

Google Cloud 的 Express Mode（Gemini Enterprise Agent Platform，原 Vertex AI 的快速通道）：新用户注册后，**90 天内免费调用 Gemini 模型 API**，配额内不收费，**不用绑信用卡、不用填账单信息**。注册完系统自动生成 API Key，拿着就能调。

## 谁能领

- Google Cloud **新用户**（老用户没有这个免费档；一旦开通计费，90 天免费档立即取消）
- 普通 `@gmail.com` 账号即可
- 无需绑定信用卡

## 怎么领

1. 打开 https://console.cloud.google.com/expressmode
2. 登录 Gmail 账号
3. 注册 Express Mode 免费版
4. 进入 APIs & Services → Credentials
5. 获取系统自动生成的 API Key

## 能用哪些模型 / 限额

- 模型含 `gemini-2.5-flash`、`gemini-2.5-pro`、`gemini-3-flash-preview`、`gemini-3.1-pro-preview` 等（以官方文档当前列表为准）
- 稳定版模型限额：每项目每模型 10 次请求/分钟；预览版模型限额动态调整
- API 入口是 Vertex 风格：`https://aiplatform.googleapis.com/v1`，不是 OpenAI 兼容格式，接入工具前先确认它支持 Vertex/Express Key

## 时效与注意事项

- **90 天从注册起算**，不是固定截止日；到期不开通计费就停，数据在到期 30 天后会被标记删除——别把重要东西只存在这个项目里
- 注册前想清楚用哪个账号：新用户资格一个账号只有一次，领了就开始倒计时，**有实际用途再领**，别提前开钟
- 与 Google Cloud 常规 $300 试用金是两回事（那个要绑卡）；Express Mode 与 Cloud Free Program 互相独立
- 官方口径：发送内容不用于训练模型

## 来源

- Google Cloud 官方文档（Express Mode 概览）：https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/express-mode/overview
- 用户提供原始情报（2026-12-10）：链接与领取步骤如上

## 2027-01-01 更新（@Wangdaso 实测帖）

- 资格自查法：登录领取入口后，页面出现「快速模式（Express Mode）」即该账号有资格，没出现就是不符合（不是所有 Gmail 都有）。
- 开通流程实测：点快速模式等约 1 分钟初始化完成，再创建 API Key 即可；发帖人称普通 Gmail 已成功拿到 Key。
- 到期不开通 Billing 只停服务、不自动转付费（与上文一致）。
