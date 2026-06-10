# Claude Code 專案範本

將這個 `sample/` 目錄的內容複製到你的新 repo 根目錄即可。

## 目錄結構

```
.
├── CLAUDE.md                          ← 專案規範（必改 Section 1-5，Section 7 直接沿用）
├── AGENTS.md                          ← Codex agent 框架入口（與 CLAUDE.md 同步）
├── .pre-commit-config.yaml            ← Git hooks：Ruff、Mypy、detect-secrets、no-commit-to-main
├── agents/                            ← ⚠️ 高度專案客製化，需重寫（見下方說明）
│   ├── sa.md                          ← SA agent 角色定義
│   ├── developer.md                   ← Developer agent 角色定義
│   ├── qa.md                          ← QA agent 角色定義
│   ├── codexreviewer.md               ← Code Reviewer agent（需改 codex-companion.mjs 路徑）
│   └── cicd.md                        ← CI/CD agent 角色定義
├── .agent/
│   └── workflows/                     ← Codex agent 框架的 opsx 工作流程（對應 .claude/commands/opsx）
└── .claude/
    ├── settings.json                  ← 常用工具權限白名單
    ├── skills/
    │   ├── sdlc-workflow/             ← Gated SDLC pipeline orchestrator（核心）
    │   ├── openspec-propose/          ← 提案生成（需要 openspec CLI）
    │   ├── openspec-apply-change/     ← 任務實作（需要 openspec CLI）
    │   ├── openspec-explore/          ← 探索模式（需要 openspec CLI）
    │   └── openspec-archive-change/   ← 封存變更（需要 openspec CLI）
    └── commands/
        ├── sdlc/
        │   ├── run.md                 ← /sdlc:run  — 啟動或恢復 pipeline
        │   └── status.md             ← /sdlc:status — 查看 pipeline 狀態
        └── opsx/
            ├── propose.md            ← /opsx:propose
            ├── apply.md              ← /opsx:apply
            ├── verify.md             ← /opsx:verify
            ├── archive.md            ← /opsx:archive
            └── explore.md            ← /opsx:explore
```

---

## 快速上手

### 1. 複製到新 repo

```bash
cp -r sample/. /path/to/new-repo/
```

### 2. 調整 CLAUDE.md

開啟 `CLAUDE.md`，**只需修改 Section 1–5**（依照你的技術棧），Section 7（Agent Workflow）無需動。

| Section | 內容 | 建議 |
|---------|------|------|
| 1. 環境管理 | Python/UV 範例 | 換成你的 runtime |
| 2. 程式碼品質 | Ruff/Mypy | 換成你的 linter |
| 3. 安全 | python-dotenv | 換成你的 secret 管理 |
| 4. 架構 | FastAPI 慣例 | 換成你的框架 |
| 5. 測試/提交 | pytest/pre-commit | 換成你的工具 |
| **7. Agent Workflow** | **SDLC Pipeline** | **直接沿用** |

### 3. 重寫 agents/ 角色定義（必做）

> ⚠️ `agents/` 目錄下的檔案**充滿 Arbiter 專案的 domain knowledge**，直接用會讓 agent 亂說話。

每個 agent 的**結構可以沿用，但內容必須重寫**：

| 檔案 | 需要替換的內容 |
|------|---------------|
| `sa.md` | 職責、工作流程、核心領域知識（5 tools → 你的業務邏輯）、禁止事項 |
| `developer.md` | 技術棧（FastAPI/SQLAlchemy → 你的框架）、專案架構、環境變數規範 |
| `qa.md` | 測試目錄結構、Arbiter 專屬測試案例 → 你的邊界條件 |
| `codexreviewer.md` | 將 `<path-to-codex-companion.mjs>` 替換成你機器的實際路徑 |

**保留的部分**：各 agent 的 `tools:` 清單、PASS/FAIL 流程、禁止事項的精神。

### 3. 開始使用 SDLC Pipeline

```
/sdlc:run 001-my-first-feature
```

Pipeline 會自動：
1. Spawn SA agent → 產出 spec.md + tasks.md
2. 停下來請你人工審核 spec（Human Gate）
3. 你 approve 後 → Spawn Developer → codex-reviewer → QA
4. 如果有失敗，自動 retry（最多 2 次）
5. QA PASS → 自動執行 `/opsx:archive` 封存 change artifacts
6. Archive 完成後回報，等你決定是否 merge

---

## opsx 指令（選用）

`/opsx:*` 指令需要安裝 [openspec CLI](https://github.com/openspec-ai/openspec)：

```bash
npm install -g openspec
openspec init
```

安裝後可用：
- `/opsx:propose` — 快速建立 feature 提案
- `/opsx:apply` — 執行任務實作
- `/opsx:verify` — 驗證 AC
- `/opsx:archive` — 封存完成的變更
- `/opsx:explore` — 自由探索模式

---

## settings.json

預設白名單包含 `git`、`uv run`、`python`、`openspec` 等常用指令。
若有其他需要自動允許的指令，在 `.claude/settings.json` 的 `allow` 陣列加入即可。

---

## 進階參考：Gated SDLC Pipeline 設計原理

> 原文：[claude-code-dynamic-workflows-design.md §8](https://github.com/max9159/system-design/blob/main/ai-agent/claude-code-workflows/claude-code-dynamic-workflows-design.md#8-worked-example-b--a-gated-sdlc-pi)

### Worked Example B — A Gated SDLC Pipeline（fan-out + adversarial + loop）

> 📦 **This *is* [`/sdlc-workflow`](./.claude/skills/sdlc-workflow/).** The snippet below is the
> abbreviated teaching version; the full skill is the complete, runnable script — generic
> (reviewers discover the repo's own `AGENTS.md` / `.claude/rules/`), with all schemas, resilient
> `safeAgent` wrappers, bounded loops, an Open-Questions pause, and `startStage` resume support.

完整的 requirement-to-commit pipeline，每個階段後有**獨立 review gate**，失敗時自動回到上游重試。

**Agent 執行流程圖：**

```text
  requirement
      │
      ▼
  ┌────────────────────── [Analyze] ─────────────────────────┐
  │  analysts × N vectors (parallel, RO)                     │
  │    scope · reuse · schema · edge-cases · tests           │
  │  1 synthesis writer ──► handoff doc                      │
  └──────────┬───────────────────────────────────────────────┘
    handoff  │                   Design fail ▲ ──► back to [Analyze]
             │                               │     (≤ maxDesignRounds)
             ▼                               │
  ┌──────────────────── [Design Review] ─────────────────────┐
  │  design-reviewer dedicated  (OQ gate + decisions)        │
  │    └ if Ready: ×N lenses (parallel, RO)                  │
  │  merge + dedupe → (gate)                                 │
  └──────────┬───────────────────────────────────────────────┘
    pass &   │
    handoff  │
             ▼
  ┌──────────────────── [Development] ───────────────────────┐
  │  baseline capture (pre-dev tests)                        │
  │  developer (SINGLE writer) ──► working tree              │
  └──────────────────────────────────────────────────────────┘
    handoff  │              Code Review fail ▲ ──► back to [Development]
             │                               │     (≤ maxDevRounds)
             ▼                               │
  ┌──────────────────── [Code Review] ───────────────────────┐
  │  1 diff capture (RO)                                     │
  │  senior-reviewer dedicated  (fidelity + regression)      │
  │    └ if Pass: scope diff → N bucket reviewers            │
  │       (parallel, RO) → synthesize                        │
  │  merge + dedupe → (gate)                                 │
  └──────────┬───────────────────────────────────────────────┘
        pass │
             ▼
  ┌──────────────────────── [Summary] ───────────────────────┐
  │  commit prompt + per-role / per-stage stats              │
  │  → main agent asks the user to commit                    │
  └──────────────────────────────────────────────────────────┘
```

### 核心設計原則

1. **Fan out *readers*, never *writers*.** 並行的是唯讀 analyst，單一 writer 合成 handoff doc。Development 同樣只有一個 writer，避免 write contention。

2. **Gate-first review.** 先跑便宜的 **dedicated pass**，通過後才展開昂貴的 **lens fan-out**。dedicated pass 失敗就直接 loop back，跳過 lens 節省成本。

3. **A dedicated pass *and* lenses.** Dedicated reviewer 負責 Open-Questions gate、decision-fidelity、regression 等非 lens 型檢查；parallel lenses 負責 correctness、security、tests、simplicity 等深度審查。

4. **Resilient sub-agents.** 每個 schema call 用 `safeAgent` 包裝，agent 輸出結構異常時 resolve 為 `null` 而非中止整個 run。`null` gate → Fail（loop back）；`null` lens → 直接 drop。

5. **Capture-once, inject-many.** Code Review 每輪只跑一次 `git diff`，將結果注入所有 reviewer prompt，避免 N 個並行 reviewer 各自重複讀取相同檔案（實測節省約 7.8× 重複讀取）。

6. **Bounded loops.** 每個 gate 都有上限（`MAX_DESIGN` / `MAX_DEV`），確保 pipeline 一定會終止。

7. **Verifiable facts over self-reports.** Developer 動工前先 snapshot 已存在的 test failures，讓 Code Review 能區分「原本就有的失敗」vs「新引入的 regression（P0）」。
