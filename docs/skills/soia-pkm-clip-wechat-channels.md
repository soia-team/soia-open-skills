# soia-pkm-clip-wechat-channels

> 托管微信视频号抓取服务（wx_video_download + en0_direct_proxy + omlx 体检）、单条链接（liteapp / sph）直接归档、同步博主专辑与下载归位，联动转写与线上图文精修

所属：[`soia-pkm-vault`](https://github.com/soia-team/soia-open-pkm-vault-skills) · [技能源码](https://github.com/soia-team/soia-open-pkm-vault-skills/tree/main/skills/soia-pkm-clip-wechat-channels) · [← 全部技能](README.md)

## 怎么触发

装好后用自然语言说话即可，Agent 按下列意图命中本技能：

「归档 <视频号链接>」「归档视频 <链接>」「归档视频号博主」「同步视频号直播回放」「启动视频号下载服务」「整理刚下载的视频号视频」

## 能力与用法

### 这个技能可以做什么

| 客户想要 | 技能会做 | 客户能看到 |
|---|---|---|
| 任何新 Agent 一键查明三服务状态与缺失引导 | `doctor` 统一探测 `en0_direct_proxy(2024)`、`wx_video_download(2022/2023)`、WeChat MCP 与 `omlx(21005)` 及下载队列，缺失项自动给出分步安装/证书/微信重启指引 | 结构化 JSON 体检报告（含 `checked_at`、端口、PID、`onboarding_steps`、`.mp4`/`.part` 列表） |
| 在不改动系统全局网络的前提下启停下载服务 | `start` / `stop` 托管启动并按 PID+命令行精准停止（绝不按进程名/端口误杀其他会话） | PID 状态文件路径、监听端口、日志文件位置 |
| 拉取某视频号博主的专辑目录与回放列表 | 调用本地 MCP 全量分页拉取公开元数据，过滤签名 CDN 直链，写入骨架笔记，并生成极简看板式 `00_专辑总览.md` 与多视图 `.base` | 精简 `00_专辑总览.md`（状态看板 + 四件套表格 + 分类统计 + 嵌入 `.base`）与多视图 `.base` |
| 批量校验并排队下载下一批免费回放 | `download-batch` 自动识别并跳过收费/不可公开项（绝不绕过付费墙），回填干净分享链与互动快照后通过本地 MCP 排队下载 | 队列任务 ID、已跳过收费项清单与 `download-status` 实时进度（脱敏无签名直链） |
| 归位微信里刚下载好的 MP4 并触发转写精修 | `ingest-downloads` 跳过正在下载的 `.part`，把完成的 `<博主>_<标题>_<spec>.mp4` 归位并输出待转写清单 | 归位后的本地 MP4 路径与衔接 `soia-pkm-transcribe-media` 的下一步命令 |

### 客户如何使用

- 「归档 `https://liteapp.weixin.qq.com/...`」或「归档视频 `https://weixin.qq.com/sph/...`」（单条直达：`clip-url --wait` → `ingest-downloads` → `transcribe` → 四件套）
- 「帮我体检微信视频号和本地转写服务的状态（`doctor`）」
- 「启动视频号本地下载与物理网卡直连服务，全量同步博主 `<博主名>` 的直播回放目录」
- 「按时间和分类重新整理 `<博主名>` 的 `00_专辑总览.md` 和 `.base` 视图（`rebuild-overview`）」
- 「帮我按每批 5 条排队下载 `<博主名>` 尚未下载的免费回放并查看进度（`download-batch` / `download-status`）」
- 「我刚在微信里点下载了几个视频，帮我归位并转写成原始明细 + 图文并茂深度整理稿」
- 「下载完成了，帮我精准停掉刚才启动的后台服务（`stop`）」

## 安装

客户明确选择安装整个 `soia-pkm-vault` 领域插件时：

```bash
claude plugin marketplace add soia-team/soia-open-skills && claude plugin install soia-pkm-vault@soia
```

```bash
codex plugin marketplace add soia-team/soia-open-skills && codex plugin add soia-pkm-vault@soia
```

客户选择 WorkBuddy 时由技能代劳——对 AI 说「装到 WorkBuddy」即可。

安装前先确认项目/全局、目标 Agent 与单技能/整域/全量；范围不清先询问。默认是当前项目、明确 Agent、单个技能：

```bash
npx skills add soia-team/soia-open-pkm-vault-skills -a <agent> -s soia-pkm-clip-wechat-channels -y
```

客户明确选择全局时再加 `-g`；明确选择全部 Agent 时才把 `<agent>` 换成 `'*'`。

---

本页由 `scripts/generate_skill_pages.py` 从该技能的 `SKILL.md` 派生，请勿手改——改 `SKILL.md` 后重跑生成器。
