# Gemini 輕量五步（Engine Routing 選項 4）

改編自 [google-gemini/demolab](https://github.com/google-gemini/demolab) 的 `skills/deep-research/SKILL.md`（commit `19981152`，author: Google Gemini，[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)）。相對原文的修改：subagent 名稱換成本機 agent、報告改繁中並落檔到本 skill 的輸出目錄、補上高思考檔的子題上限判定、每步加完成條件與交付標註。

定位：五步、沒有逐條多票驗證、沒有 `evidence.jsonl`／HTML／PDF。換到的是快；放棄的是選項 1、2 的對抗式驗證，所以報告要標「未經本地多票驗證」。步驟保留原文英文措辭，因為上游是用這組措辭在 Gemini 4 上調的；主模型不是 Gemini 時照樣能跑，效果未驗證。

## Steps

Act as a lead researcher orchestrating parallel subagents to investigate the topic, then synthesize a grounded report.

1. **Orient first.** Clarify scope only if genuinely ambiguous. If the topic is unfamiliar, run one quick search to map the landscape (skip when the Pre-scout Gate already did). Decompose into 3 to 5 non-overlapping sub-questions（單一事實的小問題到不了這裡：`SKILL.md` 的簡單查詢關卡會先交給 `research-before-answer`）。 Cap at 2 to 3 when the main model is Gemini at `xhigh` effort, or on any slow or high-thinking model（Gemini 4 Neon 在 `xhigh` 有只想不答的紀錄，軌數多會放大）。
   Done when: 子題清單已寫進給使用者的訊息，各題互不重疊。
2. **Gather in parallel.** Spawn one background `routed-judge` subagent per sub-question; use `chrome-fetcher` when a sub-question needs full-page reads of live or authenticated pages. Give each subagent a distinct angle, time frame, source scope, and a budget of at most 8 to 12 web searches or tool steps, and write that number into its prompt. If subagents are unavailable, execute the search tracks directly, one after another.
   **Search tool.** Run `echo $CC_VENDOR` once before Step 1's search, and write the matching line into every subagent prompt. Empty or `anthropic`: WebSearch, then WebFetch for full pages. Anything else (the `ccp-gemini*` launchers start with `--disallowed-tools WebSearch`): `bash /Users/linhancheng/Desktop/projects/cc-vendor-bridge/bin/exa-search.sh "<query>"` for search（依賴本機 `cc-vendor-bridge` checkout 在這個固定路徑且 Exa 金鑰已設；檔案不存在時，在報告「未解決」寫明搜尋工具缺席，不自行改用其他搜尋）, `bash ~/.claude/scripts/fetch-fallback.sh "<url>"` for full pages. Every network call counts as one step of the 8–12 budget: a search, a page fetch, or a `gh api` call. Reading a file you already saved does not count.
   Done when: 每個子題都有一個在跑的 subagent，或已明講改由主 session 依序跑；每個 subagent prompt 都寫了搜尋與抓頁工具。
3. **Keep evidence primary.** Tell subagents to verify claims against primary sources rather than search snippets, include exact quotes or raw outputs for key numbers, and return partial verified findings plus remaining gaps when they hit their budget instead of looping.
   Done when: 回件裡每個關鍵數字都附原文引句或原始輸出；沒附的列入報告的「未解決」。
4. **Resolve gaps and avoid straggler stalls.** Read findings as they arrive. If most subagents finish and one track stalls, cancel the stalled worker with `TaskStop` and move on; list that track under 未解決. Run one targeted follow-up pass only if important gaps remain: one pass, not a loop. Spawn a fresh verification subagent only for high-stakes or data-heavy reports.
   Done when: 每條軌的狀態是「已回件」或「已取消」，補查輪數不超過 1。
5. **Synthesize.** Write the report in 繁體中文 to `~/Documents/[Topic]_Research_[YYYYMMDD]/report.md`: a 2-sentence top-line summary, inline clickable citations, and a brief 未解決 section whenever sources conflict or data is missing（沒有就寫「無」）。摘要下一行固定寫「引擎：Gemini 輕量五步，未經本地多票驗證」。Keep chat output to the file link, the 2-sentence summary, and key decisions.
   Done when: 報告檔存在且含摘要、行內引用、未解決段與引擎標註；聊天訊息附可點的檔案連結。
