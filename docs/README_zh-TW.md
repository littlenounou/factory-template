# Feature Factory 樣板(Plan A:逐 repo 安裝、版本控制)

**Language 語言:** [English](../README.md) · 繁體中文

可重複使用、與程式語言無關的 Claude Code 流水線。一份模板複製進每個 repo，行為由該 repo 的
清單檔（`.claude/factory/project.json`）驅動。全端、純前端、純後端專案皆適用。

## 延伸閱讀
- **[訓練指南](https://littlenounou.github.io/factory-template/factory-training_zh-TW.html)** — 單頁導覽：設計哲學、裝配線，以及核心與
  進階機制（供新人上手）。
- **[速查表](factory-cheatsheet_zh-TW.md)** — 單一畫面快速參考：安裝、命令流程、卡住狀態對照表、
  不可妥協事項（供日常使用）。

## 環境需求
- Claude Code（CLI）**2.1.295 以上**。agents／commands／hooks 只在其中生效。
  hooks 設定了 `onFailure: "block"`：hook 無法執行（script 不見、找不到 `bash`）時會擋下
  該次工具呼叫，而不是略過檢查。安裝程式偵測到較舊版本時會提出警告。
- PATH 上要有 `bash` 與 `jq`（hooks 會用到）。在 Windows 上請從 Git Bash 或 WSL 啟動
  Claude Code 以便 hooks 能執行，並安裝 `jq`。缺少 `jq` 時 hooks 會安全降級（放行）並印出
  提示——亦即略過強制檢查，不會壞掉任何東西。在 Git Bash 下，hooks 接受 Windows 路徑
  （`C:\repo\src\a.ts`，磁碟代號大小寫不拘）以及原生 `jq.exe` 的 CRLF 輸出；
  `.claude/.gitattributes` 讓 repo 以 `core.autocrlf=true` checkout 時，hook script 仍維持 LF。

## 安裝進 repo
```
# macOS / Linux
./install.sh /path/to/your/repo
# Windows PowerShell
./install.ps1 C:\path\to\your\repo
```
安裝程式會把 `.claude/` 複製進 repo，並讓 hooks 具備執行權限。若 repo 已有 `CLAUDE.md`，
它**不會**被修改——安裝程式會把 `CLAUDE.factory-snippet.md` 放在旁邊供你自行合併。若沒有
`CLAUDE.md`，則直接以該 snippet 作為起始檔。安裝後的預期數量：8 個 agents、20 個 commands、
3 個 hooks。

重新執行安裝程式（升級）會更新模板的檔案，並保留 repo 自己的檔案：
- `.claude/factory/MEMORY.md` 只在 repo 還沒有時才安裝，之後絕不覆蓋。若 `artifactsDir`
  不是預設值，則完全不安裝：記憶層位於 `<artifactsDir>/MEMORY.md`。
- `.claude/settings.json` 會被合併（`install.sh` 使用 `jq`）：`hooks` 取自模板，其他所有鍵
  （`permissions`、`env`…）都保留。若你的 `hooks` 與模板不同，舊檔會另存為
  `.claude/settings.json.bak`，請從中補回你自己的 hooks。無法合併時（`install.sh` 缺少
  `jq`，或檔案不是有效的 JSON），會先備份成同一個 `.bak` 再整份取代，並印出警告。

`.claude/.gitattributes` 屬於模板，每次安裝都會被覆蓋。它只把 `*.sh` 固定為 LF；repo
根目錄的 `.gitattributes` 不會被動到。

## 在 repo 內的首次設定（3 步驟）
1. 把 `CLAUDE.factory-snippet.md` 合併進你的 `CLAUDE.md`：在檔案上方加入它的兩行 `@import`
   （`CONVENTIONS.md` 與 `terminology-zh-tw.md`），合併就只有這樣。若你讓 snippet 直接當起始檔
   則可略過。從 2026-09-20 之前的版本升級：請刪除「Project-Specific Rules」底下舊的
   「### Feature Factory」區塊——那些規則現在都在 `CONVENTIONS.md` 裡。`.claude/factory/`
   底下的四份伴隨文件是以 pointer 觸達、不匯入的，請勿把它們列入 `@import`。
2. 在 repo 內開啟 Claude Code 並執行 `/feat-init`（偵測技術堆疊或詢問你；寫出
   `project.json`，含 `docsDir`；**不會**產生任何程式碼骨架）。
3. 確認產出的清單檔。有兩個選用欄位不會自動寫入：`baseBranch` 是 `/feat-validate` 比對差異的
   分支（預設：有 `develop` 就用它，否則用 `main`）；`docsTest` 是從 repo 根目錄執行、用來檢查
   使用者文件的指令（例如釘住文件用字的測試）：`/feat-docs` 在 doc-writer 之後執行它，未設定
   則略過。

## 跑一個功能
```
# 選用，適合超過一個 feature 的大型工作——先在產線上游做規劃：
/feat-epic <epic> "你想要什麼"  # 繪製 map：終點 + 決策 ticket
/feat-epic <epic>       # 解決下一張 ticket；重複執行，直到 map 清空、產出
                        # 可直接貼上的 /feat-new 指令（每個 feature 一行）

/feat-new <slug> "你想要什麼"
/feat-research <slug>
/feat-grill <slug>      # 逐輪次訪談 -> decisions.md（story 以此為前置條件）
/feat-story <slug>      # 審閱 story.md，然後：
/feat-spec <slug>       # 審閱 brief.md，然後：
/feat-backend <slug>    # 若後端軌道啟用
/feat-frontend <slug>   # 若前端軌道啟用
/feat-ship <slug>       # 選用：在單一 /goal 下收斂 verify→validate→fix
/feat-verify <slug>
/feat-validate <slug>
/feat-fix <slug>        # 僅在有發現時；受 loopMaxRetries 限制
/feat-unblock <slug>    # `blocked` 之後：人工授權復工——重置 retry 額度
/feat-docs <slug>       # validate 乾淨後：README + 指南／範例（先英文，再 zh-TW）
/feat-distill <slug>    # 收尾步驟——把已驗證的教訓存入 MEMORY.md
/feat-status <slug>     # 任何時候（feature 或 epic 皆可）

# 維護指令（產線之外——無 slug、無 state.json）
/feat-recomment [path]  # 把舊的交錯式雙語註解轉成區塊形式
/feat-sweep [path]      # 唯讀掃描淺模組 -> sweep-report.md
/feat-retro [session|slug]  # 唯讀回顧 session 的工作環境 -> retro-report.md
```
整體設計與每個機制背後的理由（包括模型路由、classifier 拒絕處理、記憶層、收斂迴圈），
請見 `.claude/factory/CLAUDE-rationale.md`。

## 代理恆常載入什麼，又在何時去取用什麼

`CLAUDE.md` 承載行為契約並 `@import` 兩份文件，因此這三份每一輪都在 context 內——主 session
如此，每個 factory agent 也再載入一次，因為每個 subagent 都會重新載入 `CLAUDE.md` 與其匯入檔。
所以 `CONVENTIONS.md` 只放跨指令的內容（流水線、其不變式、證據與遮蔽、classifier 拒絕）；
各指令與 agent 的流程由各自的檔案負責。另有四份文件放在它們旁邊，只在對應分支觸發時才被取用：

| 檔案 | 何時被取用 |
|---|---|
| `.claude/factory/EXPLORE-MODE.md` | 開始探索性工作時（`explore mode`／`spike`／POC） |
| `.claude/factory/PHASE-BOUNDARIES.md` | 你正站在階段邊界、決定這份 context 該怎麼處理時 |
| `.claude/factory/WRITING-FOR-AGENTS.md` | 任何人要編輯 `CLAUDE.md` 或 `.claude/` 底下的檔案時 |
| `.claude/factory/CLAUDE-rationale.md` | 由人判斷某條規則或機制是否仍值得保留時——代理永遠不讀這一份 |

每條規則與每個機制的**設計理由**都在 `CLAUDE-rationale.md`。修改前先讀它；修改時在同一個
PR 內一併更新它。

## 註解、文件與台灣術語
`.claude/factory/terminology-zh-tw.md`（由 `CLAUDE.md` 匯入）是以下三件事的單一真實來源：
- **雙語註解** — 先寫完整的英文區塊，中間以一行空註解作為分隔，再寫完整的繁體中文（台灣）
  區塊。切勿逐行交錯。
- **文件語言政策** — `.claude/factory/<slug>/` 底下的流水線產出物一律英文；面向使用者的文件
  （`README.md` 與 `docsDir` 底下的全部內容）先英文，再加上 `_zh-TW` 譯本，兩個版本頂端各放
  一條語言切換連結。
- **台灣術語辭典** — 只用台灣主流用語（不使用中國大陸的變體）。

在區塊規則之前寫下的程式碼，可用 `/feat-recomment [path]` 就地遷移，該命令驅動
`.claude/factory/comment-migrate.py` —— 一支確定性腳本，只**重新排序**既有的註解行與整個段落，
並把同時含兩種語言的單行在句子邊界拆成兩行（絕不翻譯或改寫），任何有疑義的部分都留給人處理，並列在
`comment-migration-report.md` 內。它不會更動程式碼：寫入檔案前，先檢查程式碼沒有改變、註解行
完全相同，且每段註解仍位於同一段程式碼上方（所有語言）；Python、C#、Java、JavaScript 與
TypeScript 再由 tokenizer 或 lexer 檢查程式碼與字串常值都沒有改變（Python docstring 除外）。
任一項檢查失敗的檔案不會寫入，而是列在報告中交給人處理。此命令會先產出完整 diff（`--diff`），
等人讀完才套用。`--check` 在仍有需要遷移或審閱的區塊時以非零狀態結束，可作為 CI 守門。
迴歸測試案例位於 `tests/comment-migrate/`（僅在 template repo 中，不會安裝）。

`/feat-docs`（**doc-writer** agent）會用 **Mermaid** 圖表產出上述面向使用者的文件
（flowchart／sequence／Gantt／mindmap／class／state）。它**不會**移動或封存各 slug 的產出物
——那些留在原處，作為流水線的紀錄。


本模板刻意不自動 commit，也不自動開 PR。PR 描述可搭配
[mattpocock/skills](https://github.com/mattpocock/skills) 的 `pr` skill（Claude Code
plugin `mattpocock-skills`），它在產線之外運作：摘要圖示、修改前後的證據，以及合併風險判斷。
它不屬於工廠產線，也不需要修改任何工廠設定。validator 已在 `validation.md` 結尾寫出
**Merge danger** 段落（one-way 或 two-way door、影響範圍），可直接帶進 PR 描述。

## Template repo 檢查
這些檢查只守護模板本身，不會安裝。`bash tests/run-all.sh` 會跑完所有檢查，任一項失敗即以 1
結束；CI（`.github/workflows/template-checks.yml`）在每個以 `develop` 或 `main` 為目標的
pull request、以及推送到這兩個分支時執行同一支腳本。需要 Python 3（僅用標準函式庫）、`bash`
與 `jq`。
- **交叉引用**（`tests/check-refs.py`；可辨識的引用形式列在檔案開頭）：文件指名的段落必須存在於
  所指的檔案中；連結、錨點、`@import` 與反引號內的 repo 路徑必須存在；每份英文文件與其 zh-TW
  翻譯的結構必須一致。`CHANGES.md` 不檢查。`--root DIR` 可檢查另一份目錄樹，例如舊的 commit。
- **迴歸測試案例**：`comment-migrate.py` 的案例（`tests/comment-migrate/`）。
- **語法**：所有 `.sh`（`bash -n`）與 `.py` 檔。
- **`install.sh` 煙霧測試**（`tests/install-smoke.sh`）：在暫存 repo 中全新安裝與重新安裝、
  執行權限，以及兩支安裝程式預期的數量。
- **Hooks 煙霧測試**（`tests/hooks-smoke.sh`）：同一組 `scope-track.sh`、`protect-secrets.sh`
  與 `quality-gate.sh` 案例，分別以原生環境與模擬的 Git Bash（反斜線路徑、CRLF 的 `jq` 輸出）
  執行；另外以 `core.autocrlf=true` checkout 一個已安裝的 repo，hook script 必須維持 LF。

遇到誤判時，修正文件或檢查程式。
