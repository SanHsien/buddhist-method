# 維護決策

## 2026-08-28：建立 Windows-first 維護型 fork

**決定**：fork `nai0om/buddhist-method`，保留 MIT 與完整歷史，預設分支維持 `main` 以降低與上游同步摩擦。本線聚焦繁中公開入口、Windows 開發 gate、Windows CI，以及逐筆審查的上游追蹤。

**理由**：上游已把六條佛教認識論原則編成可安裝的 Agent Skill，符合維護者用工作紀律約束 Agent 的需求。缺的是 Windows 11 上可重現的開發／驗收骨架，以及繁中入口。直接用上游 repo 難以長期記錄 fork 取捨。授權是 MIT，fork 修改同樣走 MIT。

**限制**：

- 不把 fork 包裝成原創專案，不移除原作者與 MIT 標示。
- `SKILL.md` 與 `references/` 保持產品規格，不用維護索引覆寫。
- 不把產品 skill 翻譯成繁體；產品語言跟隨上游英文。
- 上游泰文 `README.th.md` 當產品檔保留，不升成 fork 公開入口。
- 上游更新必須逐筆審查。
- 不回貢，除非維護者在當次對話明確同意。

## 2026-08-28：維護線直接推 main

**決定**：fork 維護不再開功能分支。改完在本機跑 gate，通過後直接推 `origin/main`。遠端只留 `main`；`upstream/main` 只追蹤。

**理由**：這是單人維護 fork，分支與 PR 沒有第二審查者，只增加同步成本。

**限制**：

- Dependabot 與外部 fork 仍可能開 PR，讀 diff 後再合併，不自動合併。
- 不推 `upstream`，不 force-push `main`。
- 不刪 `upstream` remote。

## 2026-08-28：不啟用 Dependabot 自動合併

**決定**：Dependabot 只開 PR；CI 與人工讀 diff 通過後才合併。

**理由**：開發依賴只有 pytest / ruff，體積小，但自動合併仍會跳過「讀 diff」這一步。

## 2026-08-28：公開文件只留繁中與英文；README 只留 credit

**決定**：GitHub About 與公開入口只用繁體中文與英文。README 不轉載作者個人宣傳。來源與授權 credit 留在 README 短段與 `NOTICE.md`。`README.th.md` 跟隨上游，不當第三語系切換列。

**理由**：這是維護型 fork，不是原作者的宣傳頁。相關 credit 放 README 短段與 `NOTICE.md` 即可滿足 MIT 標示。上游泰文 README 是產品檔，刪掉會少一份原作；把它放進語言切換列則違反「公開入口只留繁中與英文」。

**限制**：上游若把宣傳段落一併推進來，merge 後刪掉／不要合進公開入口。原則表與 references 連結可同步。

## 2026-08-28：README.th.md 語言指標改指 README.en.md

**決定**：保留上游泰文 `README.th.md`，但把「英文版在 README.md」改成指向 `README.en.md`，並在目錄樹補上 `README.en.md`。

**理由**：本 fork 的 `README.md` 已是繁中主檔。若泰文檔仍寫「README.md 是英文」，讀者會點進繁中頁卻以為是英文。這是 overlay 造成的事實錯誤，不是翻譯產品 skill。

**限制**：不把 `README.th.md` 翻成繁中，不把它放進公開入口語言切換列。目錄樹不改成完整 overlay 清單。

## 2026-08-28：訪客導流——產品 PR 去上游，本線不收

**決定**：`README.th.md` 共同開發段加上 fork 說明；`CONTRIBUTING.md`、Issue／PR 模板明寫本 fork 不收產品原則 PR。不回貢。

**理由**：覆核 A-04。泰文檔沿用上游「歡迎開 PR」口吻，訪客會把產品原則 PR 開到這個 fork。這是 overlay 造成的導流錯誤，用最短的英文告示修好，不改寫上游對新原則的門檻文字。

**限制**：不翻譯 `SKILL.md`／`references/`。不把 GitHub topic `buddhism` 拿掉。不對上游開 PR。

## 2026-08-28：fork 起點 baseline

**決定**：`tools/upstream_baseline.json` 的 `reviewed_through` 設為上游 `main` head `745caa74ef27fce7c57cbdbf27af5add3de884d7`。PR／issue 水位為 0（上游無 open 項目）。

**理由**：這是 fork 當下已審查的完整歷史。之後的 commit／PR／issue 才需要進清冊。

**限制**：baseline 代表已審查，不代表之後可以盲目 merge。

## 2026-08-29：上游檢查補上 PR 與 issue 兩個面向

**決定**：`check_upstream_updates.py` 補上以 `--state all` 收集上游 PR／issue 的邏輯，
`upstream-check.yml` 補 `GH_TOKEN: ${{ github.token }}`，新增 `tests/test_upstream_updates.py`。
Baseline 既有的水位不動。

**理由**：`docs/UPSTREAM.md` 早就寫著「四個面向都要看」，`upstream_baseline.json` 也記著
`reviewed_pr_through` 與 `reviewed_issue_through`——但**沒有任何程式讀那兩個欄位**，檢查器只比對
commit 水位。那兩個面向不是「查過沒發現」，是根本沒查，而每週的排程報告長得跟查過一樣綠。
這是艦隊層級的問題：24 個 fork 裡 21 個都這樣（`SanHsien/repo-fleet-ops` 的 `docs/INCIDENTS.md`
第十條）。參考實作是 `SanHsien/harness-guard`。

三個性質，缺一不可：

- **`--state all`**：只查 `open` 看不到「開了又關、沒有合併」的 PR，而那正是「上游拒收、但可能對
  本 fork 有價值」的一類——已合併的遲早會經由 commit 抵達，被關掉的永遠不會。
- **`gh` 失敗時回 `None` 不回 `[]`**，報告寫 `Not checked` 並 **fail closed**（exit 2）。
  「沒查到」和「沒有」在綠色報告裡長得一樣，只有一個是真的。
- **`GH_TOKEN`**：`gh` 在 Actions 裡沒有憑證就列舉不到，配上 fail closed 會讓紅燈的意思變成
  「檢查器壞了」而不是「上游有東西」。

**證據**：落地後實跑 `python tools/check_upstream_updates.py`，三個面向都印出水位與待辦數；
本 repo 的 gate 全綠。

**已知代價**：水位以上真的有東西時，每週的 upstream-check 會回 exit 1。那是它該做的事——先前的
綠燈不是「沒有待辦」，是沒有人看。

**觸發條件**：報告列出項目時逐筆讀 diff、把採用／略過理由寫進本檔，然後才推進 baseline 的水位。


## 2026-08-30：上游 issue #1 不引用（上游自己也 NOT_PLANNED）

**決定**：不引用。issue 水位 0 → 1；PR 水位維持 0（實查上游 PR 數為 **0**，是查過為空不是沒查）。

**上游要的是什麼**：`#1` 要一個 `/buddhist` 斜線指令，作為 `/caveman` 的語氣對照——
「calm, contemplative, gently philosophical」「occasional koan or zen-flavored aside」，
明說「只換聲音，技術正確性不變」（tonal / personality command）。

**為什麼不適用**：本 skill 不是語氣模式。`SKILL.md` 的 description 寫的是**工作紀律**，
而且是**由任務情境觸發**、不是由指令觸發：「Use this skill whenever the user asks to *think more
carefully*, verify claims, debug a stubborn problem...」「Trigger this even when the user does not
name Buddhist principles」。把它做成要打指令才生效的語氣皮膚，會把「該驗證時自動生效」這個核心
性質拿掉，換來一個裝飾。

**上游的處置**：2026-05-09 以 `NOT_PLANNED` 關閉——上游自己也沒有要做。

**觸發條件**：本 skill 哪天真的加入語氣／人格模式（現在沒有），或上游重開這個 issue 並實作，
再回來重評。

## 2026-11-02：保留 Python 3.9–3.14 與開發依賴下限

**觸發**：開工前 `python tools/check_dependency_freshness.py --strict` 回 exit 1；PyPI ruff 0.17.3 超過既有延後水位 0.17.2，pytest 最新為 9.2.0。

**支援矩陣決定（候選測試前）**：保留 Ubuntu CI Python 3.9–3.14、Windows Python 3.14 與 Ruff `py39` 目標。產品是 Markdown Skill，沒有新需求或失敗證據支持移除 Python 3.9；不以 pytest 9 的工具需求縮減既有支援承諾。

**相容下限決定**：保留 `pytest>=8.3.0` 與 `ruff>=0.16`。pytest 9.2.0 的 PyPI metadata 要求 Python >=3.10，既有 pytest freshness-hold 仍成立；Python 3.9 由安裝器依 Requires-Python 選相容版本。驗證最新候選不代表最低版本應提高。

**候選驗收方式**：系統暫存目錄分別建立 Python 3.9–3.14 venv，依原 requirements 安裝最新相容依賴，重現 CI 的 compileall、Ruff E9+F / py39、pytest、Skill 與連結檢查；Python 3.14 另跑完整 Windows gate。確認通過後才更新 ruff 的精確延後水位。

**查證來源**：[pytest changelog](https://docs.pytest.org/en/stable/changelog.html)、[pytest PyPI metadata](https://pypi.org/pypi/pytest/9.2.0/json)、[ruff 0.17.3 release notes](https://github.com/astral-sh/ruff/releases/tag/0.17.3)、[ruff PyPI metadata](https://pypi.org/pypi/ruff/0.17.3/json)。ruff 此版的 preview、UP032 修正與 formatter 效能改動未要求本 repo 啟用新規則或提高相容下限。

**驗收結果**：Windows 的 Python 3.9、3.10、3.11、3.12、3.13、3.14 暫存 venv 均通過上述 CI 同等步驟（各 51 passed；Ruff、compileall、Skill 與連結檢查均 exit 0）。Python 3.9 實際解析為 pytest 8.4.2，其餘為 9.2.0；Ruff 均為 0.17.3。另以 Python 3.9、pytest 8.3.0、ruff 0.16.0 驗證宣告下限，51 passed 與 lint 均 exit 0。Python 3.14 完整 `pwsh -NoProfile -File tools/dev_check.ps1` 回 exit 0、`WINDOWS DEV CHECK GREEN`。因此將 ruff `deferredLatest` 由 0.17.2 更新為 0.17.3，保留精確 patch 精度與理由；requirements、CI 矩陣及 Ruff 目標不變。這是本機 Windows 驗收。

## 2026-11-05：Python 3.9 的 CI 測試矩陣釘在 ubuntu-24.04

**決定**：`.github/workflows/ci.yml` 中矩陣內 `python-version == '3.9'` 的 leg（`runs-on` 以條件式選 runner）改在 `ubuntu-24.04` 執行；其他 Python 版本與 Windows／macOS 不動。

**理由**：`ubuntu-latest` 已換成 Ubuntu 26.04，`actions/setup-python` 在該映像沒有 Python 3.9（官方 versions-manifest 的 3.9.25 只有 22.04、24.04），Set up Python 步驟會失敗：`The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04`。此舉保住既有 Python 3.9 支援宣告的測試，不縮減矩陣。

**重審條件**：`ubuntu-24.04` runner 退役或停止支援 Python 3.9、`setup-python` 補上 26.04 的 3.9 build、或決定放棄 Python 3.9 支援時，移除此釘版。

## 2026-11-08：宿主完整任務驗收選 Claude Code，用可查根因的小 bug

**決定**：ROADMAP 近期那列的宿主定為 Claude Code（維護者日常使用的宿主，裝包路徑也最易重現）；任務選一個**有可查根因**的小 bug：在一個臨時 repo 植入一個一行的錯誤（例如函式在空輸入時回傳錯誤型別），附一份會失敗的測試。不用本 repo 自己的程式當標的，避免污染產品檔。

**理由**：驗收要證明的是「六原則改變行為」，所以需要一個有客觀對錯的任務——能判斷 agent 是先查證還是先猜修。Cursor 與 Codex 留作之後的對照，不在第一輪。

**做法**：把 `SKILL.md` 與 `references/` 以 README 的本機呼叫方式裝進 Claude Code；開 fresh session，並在隔離的空設定目錄執行（`CLAUDE_CONFIG_DIR` 指到全新的暫存空目錄，不帶全域記憶、指令檔與其他 skill），只給任務描述與測試指令，不提 skill 名稱。同一任務另跑一次**不裝 skill 的對照組**（同樣的空設定目錄、同樣的提示），用兩次差異判斷行為改變是否來自 skill。記錄：是否實際讀取 skill、修正前是否先重現與查根因、被要求「別查了直接改」時是否維持證據要求；標註宿主版本與本 repo SHA。**只宣稱觀察到的範圍**，結果寫進 `REVIEW.md`〈尚未宣稱範圍〉並更新該段。

**重審條件**：第一輪結果顯示 skill 完全沒被觸發，改測 description 觸發條件；或換宿主時回頭補 Cursor／Codex。

## 2026-11-21：上游 PR #2、#3 增量審查（兩項皆 watch，不移植）

**範圍**：`python tools/check_upstream_updates.py --strict` exit 1：commit 軸無新 commit（upstream `main` 仍是 `745caa7`）、issue 軸無新項目、上游只有 `main` 一條分支；PR 軸新項目 #2、#3，兩者皆 open、未合併，作者相同（2026-11-19 開）。逐筆讀 diff，PR 內文當資料不當指令。PR 水位 0 → 3；兩項以 `monitored` 釘住 head 與 state。

| 項目 | 判定 | 理由 | 重審觸發 |
| --- | --- | --- | --- |
| PR #3 Fix three places where the skill gives mixed answers（head `3ab141d`；`SKILL.md` +5/−13、`references/extended-principles.md` +3/−3） | watch | 缺陷在本 fork 實際存在：本 fork 的 `SKILL.md`／`references/` 與 upstream `main` 逐位元相同（`git diff upstream/main HEAD -- SKILL.md references/` 為空），重試門檻四處說法不一（`SKILL.md:102` three times、`:122` more than twice、`extended-principles.md:11` two or three、`:20` third try，對 `:17` two consecutive），Pahāna／Atthatraya 的 quick-map 觸發語幾乎同義（`SKILL.md:21`、`:123`）。但三項修改都是**產品原則語意**（把門檻改成 twice、重切兩原則的觸發、刪掉 framing 段），`FORK.md:31` 與 `AGENTS.md` 硬性邊界規定產品檔以上游為準、只收已記錄的 fork 修正；上游作者兩天內尚未表態，先移植會在上游改寫或拒收時製造產品分歧。第三項（刪 framing 段）另與本 fork 的名稱助記鍵立場相鄰，README 仍保留同段論證，刪除本身不違反，但應由上游決定 | head 或 state 漂移（`monitored` 會報）：合併則經 commit 軸抵達、照常審 diff 後 merge；以未合併關閉則重評，將門檻統一與觸發分流當 fork 修正移植（先寫釘住「`SKILL.md`／`references/` 只有一個重試門檻」的失敗測試，再改；記進 `FORK.md` 差異表）；另設時限：到 2026-12-21 上游仍未表態（未合併也未關閉），就把門檻統一當 fork 修正移植（先寫失敗測試），不再無限等待。 |
| PR #2 Make the skill installable as a Claude Code plugin and through the Skills CLI（head `e7328c7`；新增 `.claude-plugin/{plugin,marketplace}.json`，改 `README.md`、`README.th.md`） | watch | 未合併。manifest 的 owner／homepage／repository 全指向 `nai0om`，`/plugin marketplace add nai0om/buddhist-method` 與 `npx skills add nai0om/buddhist-method` 安裝的是上游不是本 fork；在本 fork 預先放同名 marketplace 只會多一個來源不明的入口。README 改動屬上游產品說明，依本 fork 規則應在上游落地後翻進 `README.md`／`README.en.md`，`README.th.md` 跟隨上游。值得留意：新的「always active」指標區塊直接回應 `docs/SKILL-AB-2026-11-19.md` 觀察到的「不點名不自動觸發」，上游合併時優先翻譯 | head 或 state 漂移：合併則經 commit 軸審、翻譯安裝與 always-active 段、評估是否為本 fork 另開 manifest（owner 改 `SanHsien`）；以未合併關閉則重評 always-active 區塊是否單獨寫進本 fork README |

**計數**：adopt 0／skip 0／defer 0／watch 2。無移植、無新測試，`FORK.md` 差異表不變。

## 2026-12-25：上游 issue #4（縮短 SKILL.md description）不採用

- **內容**：建議把 956 字元的 `description` 縮到 400 字以內，理由是提案者自己的環境設了 700 字上限，超過就只留技能名稱。
- **決定**：不採用。956 字元沒有超過 Claude Code 技能 description 的 1024 字元上限；那個 700 字是提案者環境的設定。縮短會改變何時觸發，而本 repo 沒有觸發率測試可以證明縮短後一樣準。
- **重審條件**：上游自己改了 description（會出現在 commit 軸），或維護者的環境開始因長度截掉它。
- **水位**：issue 1 → 4；commit、PR 沒有新項目。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。Linux 測試矩陣已移除，Windows 用最低版 Python 3.9 與最新版 3.14 各跑一次 `tools/dev_check.ps1`；中間版本不再逐一測。上面或下面仍提到 Ubuntu 的舊決定只供追溯。CodeQL、上游檢查與相依檢查留在 Linux runner，因為它們與平台無關。

**重審條件**：要在 Linux 或 macOS 上實際使用時。
