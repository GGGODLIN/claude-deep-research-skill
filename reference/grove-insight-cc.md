# Grove Insight 純 CC 樹狀深挖（Engine Routing 選項 5，試用期）

接線來源：[foxn2000/grove-deep-research](https://github.com/foxn2000/grove-deep-research)（MIT，pinned `c4763fd`，掛載於 `~/.claude/skills/grove-insight`）。

定位：動態問句樹排程（`grove.py` 的 Beta Thompson sampling＋GEN 擴展＋`deadends` 死胡同記憶）搭配「承重前提＋最強對立解釋」獨立拆台。本機一律走 **純 CC 模式（A2）**——不呼叫 `codex exec`、`codex_role.py` 或 `grove.py run` 背景守護，由主 session 透過 `grove.py pick`／`ingest` 與本機 subagent 驅動。

## 本機約束與模型對接（取代原版 Codex 與裸 Agent 呼叫）

1. **強制純 CC 模式**：`config.json` 固定設 `"worker": "claude"`，不得啟動 `grove.py run` 或執行 `codex exec`／`codex_role.py`；不跑本機實驗節點 `kind X`（若產生 X，改為文獻反證 `H` 或 `prune`）。
2. **並發上限**：每次背景派工前先查現行 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`（預設 `5`），扣除目前在途背景 agent 數，單批 `grove.py pick --n` 不超過剩餘槽位（上限 ≤ 5，不得沿用原版 6 或 8）。
3. **Subagent 與模型槽位對接**：因本機停用 `general-purpose` 且 `routed-mech` 拒收搜尋任務，所有 Grove AI 席位一律派 `subagent_type: "routed-judge"` 並保留 Grove 原版 `model` 槽位，由當前 session 的 `ANTHROPIC_DEFAULT_*_MODEL` 映射決定實際模型：
   - 搜尋席／判定席／摘要檢查：`subagent_type: "routed-judge"`, `model: "haiku"`
   - 檢查點整合席／證據束／讀者與潤稿：`subagent_type: "routed-judge"`, `model: "sonnet"`
   - 獨立批判稽核／正文執筆：`subagent_type: "routed-judge"`, `model: "opus"`
   - 理論地圖／論證設計／修訂定稿：`subagent_type: "routed-judge"`, `model: "fable"`，**description 必含 `<fable-ok>`**（使用者已於 2026-12-03 核准本選項保留原 `fable` 槽位以配合 session 映射）
4. **搜尋預算自檢**：開始前先查 `echo "$ANTHROPIC_DEFAULT_HAIKU_MODEL"`；若 `haiku` 映到重型模型（如 `gpt-6.2-sol`）且使用者未另指定規模，預設改走輕量檔 `runs: 30`、`concurrency: 5`（不直接開 100 次）。

## 執行步驟

1. **讀原版規格並建樹**：讀 `~/.claude/skills/grove-insight/SKILL.md` 與 `references/tree.md`、`references/explorer.md`，依原版 Step 0–1 建立工作目錄 `~/research/grove-insight/<slug>/`、`brief.md`、`config.json`（`"worker": "claude"`）並執行 `python3 ~/.claude/skills/grove-insight/scripts/grove.py init <dir>` 加入第 1 層問題與 `T` 理論節點。
   Done when: `<dir>/config.json` 含 `"worker": "claude"` 且 `grove.py init` 與第 1 層問題已建立完成。
2. **純 CC 探索循環**：重複執行 `python3 ~/.claude/skills/grove-insight/scripts/grove.py pick <dir> --n <可用槽位>` → 依生成的 `nodes/<id>/prompt.md` 平行派 `routed-judge`（`model: "haiku"`）寫回 `findings.jsonl`、`answer.md`、`children.jsonl` → 執行 `grove.py ingest <dir> <id>`（需要判定時依生成的 `judge/prompt.md` 派判定席寫回 `judge.json` 再 `ingest`，省判定才加 `--no-judge`）。每到 checkpoint 由 `sonnet` 席整合 `insights.json` 與 `deadends`。
   Done when: 達預算／收斂條件且所有已派節點皆已完成 `ingest`（未留孤兒背景 agent）。
3. **論證設計、獨立拆台與引文核對**：依原版 `references/synthesis.md` Step 3 跑證據束（`sonnet`）→ 論證設計＋最強對立解釋＋承重前提台帳（`fable`＋`<fable-ok>`）→ 獨立脈絡批判稽核（`opus`）→ 補查反證 `H`（不用 `X`）→ 修訂定稿；跑 `cite_check.py` 與 `footnotes.py` 核對引文。
   Done when: 承重前提台帳與獨立拆台紀錄皆已落檔，且 `cite_check.py` 已產出對帳結果。
4. **繁中報告交付與日文腳本處理**：若使用者未要求日文，正文與摘要改以**繁體中文**輸出至 `~/Documents/[Topic]_Research_[YYYYMMDD]/report.md`（並可留原目錄複本）。略過未安裝的 3 支外部日文寫作 skill（`yomiyasu`、`japanese-tech-writing-gen`、`cognitive-rhythm-writing`），以及綁死日文欄名／標題的檢查（`claims_diff.py`、`prose_check.py`），摘要下一行標註「引擎：Grove Insight 純 CC 模式（試用），未經本地三票驗證」。
   Done when: 繁中 `report.md` 存在且含摘要、行內引文、未解前提／限制與引擎標註；聊天訊息附可點檔案連結。

## 複選串接（例如 5+2 或 5+1）

當使用者同時勾選選項 5 與選項 2（`deep-research-paced`）或選項 1（本 skill 管線）時，把 Grove 產出的關鍵主張與承重前提列為「Grove Insight 待驗素材」，交由選項 2 做三票對抗驗證或選項 1 併入證據帳本，不繞過既有驗證流程。
