# Project Structure

## 项目本质：这是一个「小美语料增量更新 → 蒸馏」管道项目

本仓库的第一优先级不是研究笔记，也不是静态的 `SKILL.md` 文件本身，而是**一条能反复运行的活管道**：

> 增量更新小美的雪球帖子 + 帖子下的评论对话 → 持续刷新语料（corpus）→ 重蒸馏小美（skill）。

- **引擎（最重要）**：`scripts/` 里的雪球增量同步。核心入口是 `xueqiu_edge_sync.mjs`，它负责把小美主页（`user_id = 7143769715`）的**帖子**和**帖子下评论对话**增量抓取下来。
- **血液**：`.claude/skills/*/references/sources/corpus-manifest.json` 是权威语料清单；`build_corpus_manifest.mjs` 把采集增量纳管进来，语料因此“不断更新”。
- **产物**：`SKILL.md` 是女娲蒸馏出来的交易视角 skill，是这条管道跑出来的结果，不是项目本体。
- **下游应用**：`examples/新国标产业思考/` 只是用蒸馏出的小美 skill 框架做的一个研究样例，不在核心链路上。

## 核心数据管道

```text
小美雪球主页 (user 7143769715)
   │  CDP / 已登录 Edge
   ▼
scripts/xueqiu_edge_sync.mjs        ← ① 增量同步：帖子 + 帖子下评论对话（核心）
   │  output/bingbing_xiaomei_YYYYMMDD_incremental/*.json
   ▼
.claude/skills/bingbing-xiaomei-perspective/
   scripts/build_corpus_manifest.mjs ← ② 刷新语料清单 corpus-manifest.json
   │
   ▼
女娲蒸馏（消费语料）              ← ③ 提炼 / 更新 SKILL.md
   │
   ▼
scripts/validate_skill.mjs         ← ④ 校验 SKILL.md 声明 vs corpus-manifest.json
   │
   ▼
examples/新国标产业思考/          ← ⑤ 下游应用样例（非核心链路）
```

第一步（增量采集）和第二步（语料刷新）是项目价值反复产生的地方；第三步蒸馏和第四步校验保证产物与语料一致；第五步只是消费方。

## 顶层职责

```text
ai-investment/
├── scripts/                    ★ 核心引擎：雪球增量采集与同步（喂语料的管道）
│   └── lib/                   采集脚本共享的协议/契约/合并/CDP 基础模块
├── tools/                     ★ one-off 恢复工具（非 recurring 入口）
├── .claude/skills/            蒸馏产物 + 语料权威 + 校验契约
│   ├── bingbing-xiaomei-perspective/
│   └── dongge-perspective/
├── tests/                     离线回归测试与脱敏 fixtures
├── schemas/                   采集记录与同步报告的机器可执行契约
├── examples/                  ★ 使用 skill 框架的下游应用样例（非核心）
│   └── 新国标产业思考/
├── docs/                      工程架构、数据治理、运维与结构说明
├── output/                    本地采集产物，已被 Git 忽略
└── .agents/                   本地工具/Skill 缓存，已被 Git 忽略
```

## 采集引擎与工具清单（scripts/ + tools/）

按“是否当前主链路”区分，避免把历史变体与现行管道混为一谈：

| 脚本 | 角色 | 状态 |
| --- | --- | --- |
| `xueqiu_edge_sync.mjs` | **当前主增量同步**：帖子 + 评论对话，CDP/Edge 登录态 | canonical（主链路①） |
| `xueqiu_browser_scraper.mjs` | Chrome/DevTools CDP 抓取（备选，非默认） | secondary |
| `xueqiu_scraper.py` | cookie Python 抓取（后备路径） | fallback |
| `xueqiu_incremental_sync.py` | Python 增量同步（后备路径） | fallback |
| `xueqiu_smoke.mjs` | 采集链路冒烟测试（驱动 edge_sync） | 测试 |
| `bootstrap_skills.mjs` | skill 部署 / 锁校验（`check:locks`） | 部署 |
| `tools/xueqiu_comments_resume.mjs` | 评论续抓的 bounded recovery（one-off） | legacy（已迁 tools/） |
| `tools/xueqiu_playwright_article_fetch.mjs` | Playwright 抓单篇长文（one-off） | legacy（已迁 tools/） |
| `lib/xueqiu_core.mjs` | 共享记录契约、合并、校验核心 | 基础库 |
| `lib/cdp_session.mjs` | CDP 会话封装 | 基础库 |

新增采集或同步逻辑放 `scripts/`；共享逻辑优先放入 `scripts/lib/`。

## 单个 skill 的标准布局

```text
.claude/skills/<name>/
├── SKILL.md                   蒸馏产物（角色、心智模型、启发式、表达 DNA）
├── references/
│   ├── sources/               语料权威：corpus-manifest.json + 原始 xueqiu 数据
│   └── research/              蒸馏过程日志（含被校验钉死的关键文件）
├── scripts/                   build_corpus_manifest.mjs / validate_skill.mjs
├── evaluations/               行为测试（cases.json）
└── agents/                    部署配置（openai.yaml）
```

## 维护规则

- 让语料“不断更新”的主操作是：先跑 `npm run sync:xiaomei`（必要时加 `--force-comments --comment-posts N` 补评论），再跑 `build_corpus_manifest.mjs` 刷新清单；蒸馏由女娲消费该清单完成。
- 任何目录移动都必须同步 Markdown 链接，并在移动后运行 `node .claude/skills/bingbing-xiaomei-perspective/scripts/validate_skill.mjs`。

## skill 内部的硬约束（移动文件前必须知道）

`.claude/skills/bingbing-xiaomei-perspective/scripts/validate_skill.mjs` 定义了两层不可破坏的契约：

1. **证据钉死**：`requiredEvidence` 把 12 个文件逐个 SHA-256 钉死，`redistillation-provenance.json` 据此校验。这些文件不能改名、不能移动、不能改内容：
   - `references/sources/corpus-manifest.json`
   - `evaluations/cases.json`
   - `references/research/01~06`、`33-corpus-analysis-through-2026-07-17.md`、`34`、`35`、`36`
2. **语料源段**：`corpus-manifest.json` 的 descriptor 把 9 个 `references/research/*.json` 声明为语料源段（`build_corpus_manifest.mjs` 按路径读取并哈希）。这些 json 及其配套 `.md` 也不能移动，否则 manifest 重建直接 ENOENT。

`references/research/` 中既不被钉死、也不被 manifest 引用的历史蒸馏稿，可收进 `references/research/_archive/`（本仓库已归档 23 个）。

## 已知问题（非本次整理引入）

`npm run test:skill` 当前有 2 项 FAIL，属于**此前就存在的漂移**，与目录整理无关：

- `SKILL.md` frontmatter 仍为 `1699 时间线 / 1942 回复 / 430 增量 / 截止 2026-07-22`；
- `corpus-manifest.json` 与 `redistillation-provenance.json` 已刷新为 `1704 / 1944 / 432 / 2026-07-25`。

要让 `test:skill` 全绿，需要把 `SKILL.md` frontmatter 的语料声明同步到 manifest 当前值（或反向确认应以哪个为准）。这属于 skill 内容修正，不在“结构整理”范围内，需单独确认后再动。

## 环境注意

`npm run check` 在 `check:locks` 会因本机 npm 10.9.7 与 `package.json` 声明 `npm@10.9.4` 不一致而停止；与目录整理无关。skill 契约校验请用 `node .../validate_skill.mjs` 单独跑。
