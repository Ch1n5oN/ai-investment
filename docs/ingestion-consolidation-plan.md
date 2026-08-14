# 采集引擎收敛方案（Ingestion Engine Consolidation Plan）

> 目标：把 `scripts/` 里并存的多套雪球采集实现，按 AGENTS.md 的项目约定收敛成清晰分层，**不破坏现有测试与 `check` 流水线**。
> 本文件是方案，不是执行记录。执行前需用户确认范围。

## 1. 现状证据（基于实际代码，非文件名推测）

| 脚本 | 角色（实际） | 测试耦合 | package.json 入口 | 结论 |
| --- | --- | --- | --- | --- |
| `xueqiu_edge_sync.mjs` | Edge/CDP 主增量同步（帖子+评论对话），`DEFAULT_USER_ID=7143769715` | `edge_correctness.test.mjs`、`xueqiu_sync_scripts.test.mjs` | `sync:xiaomei`、`sync:xiaomei:audit` | **Primary（主链路）** |
| `lib/xueqiu_core.mjs` / `lib/cdp_session.mjs` | 共享记录契约、合并、CDP 会话 | 被上述脚本间接覆盖 | `check:node` | 基础库，不动 |
| `xueqiu_smoke.mjs` | 驱动 edge_sync 的冒烟测试外壳（含安全闸门） | `xueqiu_smoke.test.mjs` | `smoke:xueqiu` | 测试工具，不动 |
| `xueqiu_browser_scraper.mjs` | Chrome/DevTools CDP 抓取（posts/articles/both/ids） | `xueqiu_sync_scripts.test.mjs`、`browser_legacy_safety.test.mjs` | `scrape:browser` | **Secondary（备选 CDP）** |
| `xueqiu_scraper.py` | cookie Python 抓取 | `test_xueqiu_scraper.py`、`test_xueqiu_cross_runtime_contract.py` | （README 示例） | **Fallback（后备）** |
| `xueqiu_incremental_sync.py` | 复用 scraper 的 Python 增量同步 | 同上 | （README 示例） | **Fallback（后备）** |
| `xueqiu_comments_resume.mjs` | 文件头自标 `Legacy bounded recovery utility` | `comments_resume_contract.test.mjs`、`browser_legacy_safety.test.mjs` | `check:*` | **One-off → 移 `tools/`** |
| `xueqiu_playwright_article_fetch.mjs` | 文件头自标 `Legacy one-off article recovery` | `browser_legacy_safety.test.mjs` | `check:*` | **One-off → 移 `tools/`** |
| `bootstrap_skills.mjs` | skill 部署 / 锁校验 | — | `bootstrap:skills`、`check:locks` | 部署工具，不动 |

约束来源：`AGENTS.md` 第 27–29 行明确——Edge/CDP 是 primary recurring path；cookie Python 是 fallback（须共享数据语义）；one-off recovery 归 `tools/` 或标 legacy。

## 2. 收敛后的分层

```text
scripts/                         ★ 采集引擎（核心）
├── xueqiu_edge_sync.mjs        Primary：Edge/CDP 增量同步（帖子+评论）
├── lib/                        共享契约/CDP 基础
├── xueqiu_smoke.mjs            edge_sync 冒烟测试外壳
├── xueqiu_browser_scraper.mjs  Secondary：Chrome/DevTools CDP（备选，非默认）
├── xueqiu_scraper.py           Fallback：cookie Python
└── xueqiu_incremental_sync.py  Fallback：Python 增量同步

tools/                          ★ one-off 恢复工具（新建）
├── xueqiu_comments_resume.mjs
└── xueqiu_playwright_article_fetch.mjs
```

Python fallback 保持原地（测试以裸模块名 `import xueqiu_scraper` 引用，移动需改 PYTHONPATH，属无收益改动，按“避免过度工程化”不予移动，仅文档标注）。

## 3. 必须同步修改的清单（保证零破坏）

移动两个 legacy 脚本到 `tools/` 时，以下引用必须一并改：

1. **脚本内部 import**（2 处）：
   - `xueqiu_comments_resume.mjs`、`xueqiu_playwright_article_fetch.mjs` 内 `./lib/cdp_session.mjs`、`./lib/xueqiu_core.mjs` → `../scripts/lib/...`。
2. **测试 import**（2 个文件、3 处）：
   - `tests/node/comments_resume_contract.test.mjs:13` → `../../tools/xueqiu_comments_resume.mjs`
   - `tests/node/browser_legacy_safety.test.mjs:14/21/30` → `../../tools/...`
3. **`package.json`**（2 行）：
   - `check:node`（第 17 行）中 `scripts/xueqiu_comments_resume.mjs`、`scripts/xueqiu_playwright_article_fetch.mjs` → `tools/...`
   - `check:cli`（第 18 行）中对应 `--help` 调用 → `tools/...`
4. **文档**：
   - `README.md` 第 349–354 行 legacy 段：标注二者已迁 `tools/`，路径更新。
   - `docs/project-structure.md` 脚本清单表 + 顶层目录树：新增 `tools/`，相应行迁移。

纯路径变更，无逻辑改动；测试套件即安全网。

## 4. 需用户拍板的决策点

- **D1（`xueqiu_browser_scraper.mjs`）**：它是 Chrome CDP 备选路径，仍挂 `scrape:browser` 且被测试覆盖，未自标 legacy。是否一并移 `tools/`，取决于你是否还在用 Chrome（`scrape:browser`）路径；若日常只走 Edge（`sync:xiaomei`），可降级到 `tools/`。建议：**默认保留为 secondary 并仅在文档标注，不移动**，除非你确认不再使用 Chrome 路径。
- **D2（Python fallback 是否移动）**：建议**不移动**（仅文档标注），避免 PYTHONPATH 改动。若你坚持物理分层，可改放 `scripts/fallback/` 并调整测试 import。

## 5. 文档正确性修复（与收敛一并做）

- `README.md` 第 167 行称 `xueqiu_incremental_sync.py` 是“recurring updates 的 script-first entrypoint”，与 AGENTS.md（Edge/CDP 才是 primary）和 `package.json`（`sync:xiaomei`=edge_sync）冲突。改为：edge_sync 是默认 recurring 入口，Python 为 cookie 后备。
- `docs/project-structure.md` / `README.md` 目录树补充 `tools/`，脚本表标注 Primary/Secondary/Fallback/One-off。

## 6. 验证（零影响证明）

执行后逐个跑：
- `npm run check:node`（注意 `check:locks` 仍会因本机 npm 10.9.7 vs 声明 10.9.4 停止，与本次无关）
- `npm run check:cli`
- `node --test tests/node`（`test:node`）
- `python3 -m unittest discover -s tests/python -v`（`test:python`）
- `node .claude/skills/bingbing-xiaomei-perspective/scripts/validate_skill.mjs`（确认 skill 契约未受影响，应仍为已知的 16/18）

## 7. 风险

- 低：所有改动为纯 relocation + import 路径修正，无业务逻辑变更；测试套件覆盖全部涉改文件。
- 遗留：`npm run test:skill` 已知的 2 项 FAIL（SKILL.md frontmatter 与 manifest 语料声明漂移）与本次无关，不在范围内。
- 不提交、不推送（延续此前约定），由用户决定何时本地提交。
