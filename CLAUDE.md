# 專案規範與工程準則

> **使用說明**：這是一份可直接複製到新專案的 CLAUDE.md 範本。
> - **Section 1–5**：依照你的技術棧調整（目前以 Python/UV/FastAPI 為例）
> - **Section 7（Agent Workflow）**：可直接沿用，無需修改

---

## 1. 環境與依賴管理 (Environment)

> 📝 **調整提示**：替換為你的 runtime 與套件管理工具

- **Runtime**: Python 3.11+（透過 `.python-version` 管理）
- **Tooling**: 統一使用 **UV** 管理虛擬環境與套件
- **Dependencies**:
  - 核心依賴記錄於 `pyproject.toml`，鎖定版本使用 `uv.lock`
  - 禁止直接編輯 `requirements.txt`，若需匯出請用 `uv export`
  - 嚴禁使用 `conda install` 安裝專案內部的生產依賴

---

## 2. 程式碼品質與自動化 (Quality & Automation)

> 📝 **調整提示**：替換為你的 linter/formatter（ESLint、Prettier、golangci-lint 等）

- **Linting & Formatting**: 統一使用 **Ruff**
  - 遵循 PEP 8，單行長度上限 88 字元
  - 字串優先使用單引號 `'`（f-strings 亦同）
  - 指令: `uv run ruff check . --fix && uv run ruff format .`
- **強制型別標記 (Strict Typing)**:
  - 所有 Public Functions 必須包含完整的型別標記（Type Hints）
  - **Any 禁令**：嚴禁使用 `Any`。若第三方庫限制，須加註釋說明
  - 驗證: `uv run mypy src/`
- **禁令**：嚴禁 `eval()`、`exec()`、`print()`（請用 logging）與模糊的 `except:`
  - 禁止直接修改 bug，需要新開 feature branch 修正後 commit 再 merge 到 main
- **功能修改**：確保修改造成的舊有功能不被影響，如果被影響應由 SA 提出分析

---

## 3. 安全與防禦性設計 (Security & Resilience)

- **安全性**：
  - 嚴禁 Hardcode Secret，統一由 `python-dotenv` 讀取環境變數
  - 使用參數化查詢（Parameterized Queries）防禦 SQL 注入

---

## 4. 工程哲學與架構 (Architecture)

- **KISS & YAGNI**：不重複造輪子，不預先編寫複雜抽象層
- **API 慣例**：
  - 使用 Blueprints（Flask）或 APIRouter（FastAPI）模組化路由
  - 響應格式: `{ "status": "success"|"error", "data": {}, "message": "" }`
- **結構**：函式不超過 50 行，公有成員須撰寫 Google Style Docstrings

---

## 5. 測試與提交 (CI/CD & Git)

- **測試**：使用 `pytest`。新功能必含測試，目標覆蓋率 80%+
- **Commit**：遵循 Conventional Commits（feat, fix, docs, test, chore）
- **Pre-commit**：本地必須啟用 `pre-commit`。`git commit` 前必須通過所有 Hooks（Ruff, Mypy, Secrets）
  - 指令: `uv run pre-commit run --all-files`

---

## 7. Agent Workflow & Handoff Protocol

### 流程（Gated SDLC Pipeline）

```
SA ──[pending-human-review]──▶ HUMAN GATE ──approve──▶ Developer ─────────────────────────┐
         ▲                          │                       ▲                              │
         └──────── request-changes ─┘         ┌── FAIL ────┤ (retry_count < max_retries)  │
                                               │            │                              ▼
                                          codex-reviewer    └──────────────────── codex-reviewer
                                               │ PASS                                     │ PASS
                                               ▼                                          ▼
                                              QA ──PASS──▶ Archive ──▶ Done ✅           QA
                                               │                                           │ FAIL
                                               └── FAIL ──▶ Developer (retry)             ▼
                                                            retry_count ≥ max_retries → ⛔ STOP
```

**codex-reviewer 使用 Codex CLI adversarial-review**（`codex-companion.mjs adversarial-review`）
對 branch diff 執行自動化審查，輸出 `ship` / `needs-attention` / `no-ship` verdict。

使用 `/sdlc:run` 啟動或恢復 pipeline，`/sdlc:status` 查看當前狀態。

### 強制規則（Orchestrator 必須遵守）

1. **SA 完成後，必須等待人工 approve 才能 spawn Developer。**
   - `handoff-sa.json` 的 `status` 為 `"pending-human-review"` 時，停止並呼叫 `AskUserQuestion` 請人工審核 spec。
   - 人工 approve → 將 status 更新為 `"ready"` 後才 spawn Developer。
   - 人工 request-changes → 將 feedback 帶回 SA 重新設計。

2. **Developer 完成後，必須先 spawn codex-reviewer，等 review PASS 才能 spawn QA。**
   - **例外**：`git diff --stat` 顯示 `< 50 lines changed` 的 hotfix/chore，可跳過 codex-reviewer。

3. **codex-reviewer 回報 FAIL 時，必須回 Developer 修正，禁止直接 spawn QA。**

4. **QA 回報 FAIL 時，必須回 Developer 修正，Developer 修正後再跑 codex-reviewer，禁止直接重跑 QA。**

5. **每個 loop（Developer → codex-reviewer → QA）最多重試 2 次（total attempts = 3）。**
   - 任何環節 `retry_count >= max_retries` 時，設 `status: "blocked"`，停止 spawn 所有 agent，回報使用者等待人工決策。

6. **QA 完成後回報使用者，不自動 merge 或 deploy。**

7. **codex-reviewer 禁止修改任何檔案，只輸出 report 和 verdict。**

### Handoff JSON 格式

存放路徑：`specs/<feature>/handoff-<from>.json`

**SA → Developer**（初始，status 為 `"pending-human-review"`）
```json
{
  "from": "sa",
  "to": "developer",
  "feature": "007-feature-name",
  "status": "pending-human-review",
  "summary": "一句話說明做了什麼",
  "artifacts": ["specs/.../spec.md", "specs/.../tasks.md"],
  "assumptions": ["假設一", "假設二"]
}
```
> 人工 approve 後 orchestrator 將 status 改為 `"ready"`。

**Developer → QA（經 codex-reviewer PASS）**
```json
{
  "from": "developer",
  "to": "qa",
  "feature": "007-feature-name",
  "status": "ready",
  "summary": "實作了 X、修改了 Y",
  "changed_files": ["src/..."],
  "ac_ref": "specs/007-feature-name/tasks.md",
  "retry_count": 0,
  "max_retries": 2,
  "retry_history": []
}
```

**QA → Developer（失敗時）**
```json
{
  "from": "qa",
  "to": "developer",
  "feature": "007-feature-name",
  "status": "needs-fix",
  "summary": "3 個 AC 未通過",
  "failed_ac": ["AC-3: 回應格式錯誤", "AC-5: 錯誤碼不符"],
  "retry_count": 1,
  "max_retries": 2
}
```

### Context Package（各 agent 只讀需要的）

| 接收方 | 必讀 | 不需要 |
|--------|------|--------|
| Developer (首次) | handoff-sa.json + artifacts 列出的所有文件 | 無限制 |
| Developer (retry) | handoff-qa.json (failed_ac) + changed_files + tasks.md | 架構決策、ADR |
| QA | handoff-dev.json (ac_ref + changed_files) + tasks.md AC 區塊 | 架構決策、ADR、local-setup.md |

### 每個 Agent 的完成義務

- **SA**：產出 `handoff-sa.json`（status: `"pending-human-review"`），artifacts 列出所有 spec 文件路徑
- **Developer**：產出 `handoff-dev.json`（status: `"ready"`），changed_files 完整列出，告知 orchestrator 可以 spawn **codex-reviewer**（不是直接 spawn QA）
- **codex-reviewer**：產出 review report，回報 PASS/FAIL verdict，**PASS 才告知 orchestrator spawn QA**
- **QA PASS**：直接以測試報告回報 orchestrator，告知可進入 Archive，不產 handoff
- **QA FAIL**：產出 `handoff-qa.json`（status: `"needs-fix"`），failed_ac 完整列出，告知 orchestrator 回 Developer
- **Archive**：執行 `/opsx:archive <feature>`，產出 `handoff-archive.json`（status: `"archived"`），回報 orchestrator Done
