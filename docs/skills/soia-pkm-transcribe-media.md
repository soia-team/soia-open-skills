# soia-pkm-transcribe-media

> 本地音视频转写、线上模型终审精修（图文并茂深度整理）并归档至 Obsidian 视频库与 NAS

所属：[`soia-pkm-vault`](https://github.com/soia-team/soia-open-pkm-vault-skills) · [技能源码](https://github.com/soia-team/soia-open-pkm-vault-skills/tree/main/skills/soia-pkm-transcribe-media) · [← 全部技能](README.md)

## 怎么触发

装好后用自然语言说话即可，Agent 按下列意图命中本技能：

「转写这个视频」「音视频转文稿」「整理成图文深度稿」「转储视频到 NAS」

## 能力与用法

### 这个技能可以做什么

| 客户想要 | 技能会做 | 客户能看到 |
|---|---|---|
| 检查或拉起本地转写引擎（SoiaDeck `omlx`） | 检测 `ffmpeg`、`omlx` 端口与已加载 ASR/LLM 模型，空闲休眠时自动唤醒，缺项时输出分步准备清单 | JSON 体检表（含 `checked_at`、模型清单、`onboarding_steps` 与就绪状态） |
| 把长视频/音频转为原始逐字稿明细 | `ffmpeg` 抽 16kHz 单声道 MP3 + 静音感知分段 + JSONL 断点续传转写 + 本地粗纲（可选） | 带时间戳的原始逐字稿 Markdown 笔记 + 本地 MP4/MP3 索引 |
| 由线上强模型终审并产出标准「四件套」 | 逐段核查 ASR 错词，按月三分夹产出「`10_去水复刻` 1:1 高保真复刻 + `20_配音稿` 方案 B 分幕完整口播 + `30_深度整理` 图文大纲与 2x 信息图」；批量 ≥3 条默认派独立干净上下文子 Agent 并行省 80%+ `cache_read` | 互链四件套（原始原音一字不改，全部通过 `lint-curated` / `lint-voiceover` / `lint-cleaned`） |
| 将本地大体积 MP4/MP3 转储至 NAS / 共享盘 | 计算 SHA-256 校验后复制至 `--archive-to` 目录并回填 `archive_storage_path`（默认保留本地副本） | 校验清单与已回填的笔记 frontmatter |

### 客户如何使用

- 「先帮我检查本地 `omlx` 转写服务是否就绪（`doctor` / `ensure-omlx`）」
- 「把这个本地视频转写成逐字稿并整理成图文并茂深度稿：`<video-path>`」
- 「把已转写的视频同步归档到共享盘：`--archive-to <nas-mount-path>`」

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
npx skills add soia-team/soia-open-pkm-vault-skills -a <agent> -s soia-pkm-transcribe-media -y
```

客户明确选择全局时再加 `-g`；明确选择全部 Agent 时才把 `<agent>` 换成 `'*'`。

---

本页由 `scripts/generate_skill_pages.py` 从该技能的 `SKILL.md` 派生，请勿手改——改 `SKILL.md` 后重跑生成器。
