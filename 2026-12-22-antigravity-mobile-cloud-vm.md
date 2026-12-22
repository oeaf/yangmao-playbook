# Google Antigravity 手机 App：免费云端 Remote Agent 环境（帖称 4 核 15G/98G）

> 收录日期：2026-12-22
> 核实状态：**产品已核实、云机规格未核实**——Antigravity 手机 App 已于 2026-12-21 上线 Google Play 与 App Store，官方商店页确认 Remote Agents 在 Google 托管的隔离环境运行、免费用户可用；4 核/15G 内存/98G 硬盘等具体规格来自 X 用户 @fzc8848848 自测转述，官方未公布，本站未实测。

## 是什么

Google Antigravity 原生手机 App（Android/iOS/iPadOS），两种模式：

- **Remote Agents**：任务跑在 Google 托管的隔离云环境，笔记本关机也继续；可连 GitHub 仓库开工，免费档个人账号已开放。
- **Remote Control**：加密连接配对桌面版 Antigravity（2.11.0+）/CLI（1.1.18+）/Googlebook，手机上看进度、发跟进、批终端命令。

帖称云端虚拟机自测规格：Ubuntu 24.04.5 LTS、4 核 Intel Xeon 2.30GHz + 15G 内存 + 8G Swap、硬盘 98G（可用约 85G）、纯 CPU，预装 Python 3.12、Node.js 22、Rust、Java 21、GCC 13。

## 谁能领 / 怎么领

- Android：Google Play 搜 Google Antigravity（包名 com.google.android.apps.antigravity），需 Android 14+；iOS 需 iOS 26+。
- 登录个人 Google 账号（@gmail.com）或符合条件的 Workspace 账号；Gemini Enterprise 账号暂不支持。
- 手机 App 暂不在 EEA、英国、瑞士提供；其他地区以 Antigravity 支持范围为准。
- 商店链接：https://play.google.com/store/apps/details?id=com.google.android.apps.antigravity

## 时效与注意事项

- 云环境是 Agent 任务沙箱，不是给你的长期 VPS：别预设能 SSH 常驻、绑域名或跑长期服务，配额与存活策略以官方文档为准（antigravity.google/docs）。
- 规格帖为单人自测，实际分配可能按账号档位/负载变化。
- 连 GitHub 仓库与批终端命令前看清权限范围，云端 Agent 改动走 PR/ diff 审查再合并。

## 来源

- X 用户 @fzc8848848 2026-12-22 原帖（规格自测）：https://x.com/fzc8848848/status/2135238990110572901
- Google Play 官方商店页（2026-12-22 查阅）：https://play.google.com/store/apps/details?id=com.google.android.apps.antigravity
- 9to5Google 2026-12-21 报道：https://9to5google.com/2026/12/21/google-antigravity-android-iphone/
