# Google Docs AI Editing Skill

[English](README.md) | [繁體中文](README.zh-TW.md)

[![請我喝杯咖啡](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/dingyunstudio)

**讓 AI 有方法地操作 Google Docs：先讀規則、先做備份，再精確修改與驗證。**

由定沄整合設計工作室整理，這套 Skill 收錄實際使用累積的文件修改方法、排錯經驗及驗證方式，適用於精確文字修改、文件排版、原生表格、受控全文修改及錯誤復原。

> 版本：0.1.0｜包含 SKILL.md、八章操作規則、兩份操作參考及兩份模板。

**快速導覽：** [主要特色](#features) · [快速開始](#usage) · [功能情境](#capabilities) · [操作流程](#workflow) · [操作文件](#chapters) · [授權商用](#license)

<a id="features"></a>

## 主要特色

- **先讀規則：** 開始前完整取得 SKILL.md、本次適用章節及具體操作方法，不靠印象動手，不猜索引或工具能力。
- **修改前備份：** 依 §04.2 建立並驗證必要備份。每個 Work Package 第一次修改某份正式文件前均需驗證備份；新高風險任務、基準改變及 Recovery 另依適用規則處理。
- **精確修改：** 確認文件、tab、實際目標與保護邊界，依需要使用最新索引與 Revision，保留周邊文字、格式、連結及表格。
- **立即回讀：** 每個 Write Unit 後依適用驗證深度檢查實際文字、結構及相鄰內容，不把工具成功當成驗收通過。
- **文件排版與格式：** 運用既有原生格式及表格操作方法；適合採本機 DOCX 或渲染預覽時，將視覺檢查與線上 Google Docs 驗收分開。
- **有方法地排錯：** 遇到不符、段落消失或回應中斷，先查現況，再依條件做有界修正或停止並提出復原方案，不盲目重送。

<a id="usage"></a>

## 快速開始

### 第一次使用

將本 repository 或完整 Skill 資料夾提供給能讀取的 AI，再提供文件連結與需求。例如，在具備 GitHub 與 Google Drive 連接工具的環境中：

```text
@github 使用 dingyunstudio/google-docs-ai-skill。
請先完整讀取 SKILL.md、總覽與本次適用的章節及操作參考，再依規則執行。
@google drive 這是我的 Google 文件：[文件連結]
先讀內容並提出更清楚的排版方案，文字不要改，先不要修改文件。
```

### 同一對話繼續使用 DYS

首次載入後，同一對話可用「DYS」指稱這套 Skill，不必每次重複完整指令。

```text
用 DYS 處理這份文件：[文件連結]
這句話出現兩次，只修改後面那一處，其他不要動。
```

承接已確認的限制。更換文件、tab 或範圍時重新確認目標，每個新 Write Task 都重新執行 Current State Verification。新對話須重新取得 Skill 與目前狀態。同時使用 Docs 和 Sheets 方法時，依文件連結及實際任務選擇，不只依 DYS 品牌名稱分流。

<a id="capabilities"></a>

## 可以怎麼幫你修改 Google Docs？

| 需求 | 你可以怎麼說 | Skill 如何引導 AI |
|---|---|---|
| 唯讀探索 | 「先讀一下這份文件，提出比較好看的排版，先不要改。」 | 辨識內容、結構、工具及限制；規劃保持唯讀。 |
| 精確文字修改 | 「只改第二段最後一句，其他不要動。」 | 唯一定位並驗證指定文字與前後內容。 |
| 重複文字與全文換字 | 「只改第二次出現的那句」，或「把所有『草稿』換成『定稿』。」 | 區分唯一與重複目標，選擇有界替換方式，檢查覆蓋、格式及連結網址。 |
| 接續使用者更新 | 「我剛才有改過，你重新看一下再繼續。」 | 重新取得目前內容、Revision 與索引，不沿用舊稿。 |
| 標題與排版 | 「把排版整理得更好讀，文字、連結、表格保留。」 | 規劃視覺調整、保護內容與結構，檢查實際結果；必要時做渲染或視覺 QA。 |
| 原生表格 | 「在這個位置插入一個小表格，填入確認好的文字。」 | 確認插入點、建立表格、重新讀取實際 cell index，再執行核准寫入與驗證。 |
| 新文件或核准替換 | 「另建新版供我審查」，或「這份新稿定案了，換掉原內容但保留原連結。」 | 比較可用操作路徑，確認文件身分、連結、內容及替換範圍；正式採用需另有有效授權。 |
| 排錯與復原 | 「剛改完下一段不見了，先幫我查怎麼救。」 | 停止後續寫入，對照現況與可信基準，依復原的獨立核准閘門提出方案。 |

以上為 Skill 提供的操作方法；實際執行依當次工具、權限、授權及驗證能力。保留原連結、另建文件、正式採用及修改分享設定，均依核准方案處理。

<a id="workflow"></a>

## AI 會怎麼處理你的需求

1. **先讀方法：** 完整取得 [SKILL.md](SKILL.md)、[總覽](references/00-overview.md) 與本次適用的規則和操作參考。不能只看檔名或摘要便開始執行。
2. **確認目標與授權：** 由 AI 用現有工具查明文件、tab、Revision、索引、結構、範圍、風險及驗證要求，以白話提出具體方案並取得明確核准。唯讀及規劃任務不寫入。[任務契約](templates/task-contract.md) 是 AI 的工作紀錄，不是使用者必填表；可由工具查到的技術資料由 AI 取得。
3. **先確認現況、再備份：** 依[準備與信任基準](references/02-preparation-and-trust-baseline.md)的 §04.1 → §04.2 → §04.3，將必要修改前 Backup Copy 建立在指定且已驗證的 Google Drive 備份資料夾。寫入前回報實際備份 ID 或連結、位置及驗證結果。必要備份或其他前提未通過，不寫入。本機匯出或版本歷史不可代替必要的長期備份。
4. **精確修改及回讀：** 選擇核准且符合風險的操作路徑及 Write Unit；依需要使用最新索引和 Revision。每 Unit 後立即檢查實際結果與保護邊界，依規則進行完整結構驗收及必要視覺檢查；異常只依允許的修正或停止規則處理。
5. **回報成果：** 使用[證據報告](templates/verification-report.md)記錄實際修改、備份、Revision、保護範圍、回讀證據、已驗證與未驗證事項及最終結果或停止點。必要證據不足不宣稱完成。

<a id="verification"></a>

**驗收以本次實際結果為準。** AI 依既有操作方法工作，確認當次工具支援、授權及適用條件，並在每次適用的修改後核對文件實際結果。

## 使用環境

- 能讀取完整 Skill 及適用章節的 AI 環境。原方法為 ChatGPT Chat 應用而整理；實際能力取決於可用工具與權限，而不只取決於訂閱方案名稱。
- 具備必要 Google Drive／Docs 原生讀取、編輯、備份、回讀工具及權限。
- 能取得 Heading、List、Table、Link、樣式、tab 與 Revision 的結構證據；版面敏感工作另需適用本機文件工具及渲染或視覺證據。

本套件不自帶連接工具、編輯程式、自動排版引擎或文件精靈，也不保證 AI 永不出錯。純文字讀取可用於理解及規劃，不等於原生寫入或結構驗證能力。GitHub 載入需有 repository 讀取權限，本機安裝依各 AI 工具支援而定。請一起保留 SKILL.md、references、templates、LICENSE、LICENSES 與 COMMERCIAL.md。

<a id="chapters"></a>

## 操作文件

從 [SKILL.md](SKILL.md) 與總覽開始，再依任務讀取適用路徑，包括必要 Write 規則。操作參考提供具體 Request、回讀、排錯及已累積的實用操作模式，不是獨立授權。

| 檔案 | 正文節號／用途 |
|---|---|
| [00 總覽](references/00-overview.md) | 流程、規則索引與依需求導航 |
| [01 治理與任務控制](references/01-governance-and-task-control.md) | §00–03：身分、授權、Current evidence、強制報告 |
| [02 準備與信任基準](references/02-preparation-and-trust-baseline.md) | §04–06：CSV、Backup、Revision、風險與驗證深度 |
| [03 邊界與結構規劃](references/03-boundary-and-structural-planning.md) | §07：Boundary、Structural Unit、兩種修正模型 |
| [04 執行與驗證](references/04-execution-and-verification.md) | §08：逐 Unit、Readback、Integrity、Evidence |
| [05 停止與防護](references/05-stop-escalation-and-guards.md) | §09–10：Stop、Recovery Source、Connector Guards |
| [06 操作模式與清單](references/06-operating-modes-and-checklists.md) | §12–14：A／B／C、失敗模式與 Checklist |
| [07 維護與工作責任](references/07-maintenance-and-cross-sop.md) | §15–16：Rule Reuse、唯讀 Review、輸入責任 |
| [08 原生編輯操作](references/08-operational-native-editing.md) | 精確定位、逐處換字、原生結構與 Recovery |
| [09 格式與表格操作實例](references/09-operational-format-and-table.md) | 建表與 cell、段距字級、短表格跨頁、Render QA、續接 |

操作章節及模板以繁體中文撰寫，英文 README 提供使用介紹。封裝章序與正文原節號、Rule ID 不同；L0–L5、V1–V5、邊界檢查、例外、Stop／Recovery 及 §09.3 導航仍適用。任務契約與證據報告承接原私人跨冊輸入，不需其他私人手冊。本公開版保留定沄整合設計工作室實際使用累積的方法。

<a id="license"></a>

## 授權與商用

### 非商用使用

© 2026 定沄整合設計工作室。文字文件與模板採 [CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt)。逐檔範圍見 [LICENSE](LICENSE)。

### 商用授權與聯絡

本專案定位為原始碼公開／非商用免費，非 OSI 定義的開源授權。需要商用許可請見 [COMMERCIAL.md](COMMERCIAL.md)，聯絡 [dingyun.studio@gmail.com](mailto:dingyun.studio@gmail.com)。

目前歡迎提出問題與改進建議。合入第三方實質內容前，需先釐清其授權及商用再授權安排。

## ☕ 贊助支持

如果這套 Skill 對你有幫助，歡迎[請我喝杯咖啡](https://ko-fi.com/dingyunstudio)，支持後續維護。

贊助為自願支持，不包含商用授權；商用需求請見 [COMMERCIAL.md](COMMERCIAL.md)，另外聯絡工作室。
