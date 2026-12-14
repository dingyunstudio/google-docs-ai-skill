# Google Docs 原生編輯操作參考

從 [Skill 入口](../SKILL.md#operational-navigation) 依遇到的問題查閱本頁。施工前先按 [CSV／備份／Revision](02-preparation-and-trust-baseline.md) 和 [Structural Unit](03-boundary-and-structural-planning.md) 確認准入。各操作的即時讀回與停止依 [§08](04-execution-and-verification.md) 和 [§09–10](05-stop-escalation-and-guards.md)。下列 JSON 為虛構座標與資料，依 Google API schema 示範原方法。個別 Connector 的參數包裝、讀寫權限及驗證能力須在當次確認。

<a id="target-and-index"></a>

## 相同文字有多處，或只讀到純文字

1. 用文件連結唯一確認 Document ID，取得最新 revision、目標 `tabId`、segment 與原生結構。讀取多分頁時檢查目標所在的 document tab 和子 tab。原生 REST 讀取啟用 tab 內容時，依 `tabs[].documentTab.body` 與 `childTabs` 找到目標。若 Connector 把它展平為 `tabs[].body`，依實際結構判讀。缺少 body、metadata 或回應截斷時先補讀。本文、頁首／頁尾與註腳各自有 index 空間，先確認是本任務核准的區域。
2. 從最新結構讀取 paragraph、text run、table 或其他元素的 `startIndex`、`endIndex`。同一句可能跨數個 text run，依同一段內的順序檢查完整文字及前後 Anchor。把所有候選位置和授權範圍對照。搜尋 helper 的第一筆命中只能供定位。
3. 用 UTF-16 code units 計算同一 segment 內的半開範圍。emoji 等補充平面字元可能佔兩個單位。保留段尾換行、相鄰 Heading／List／Table 邊界，並在 Before Snapshot 記錄原文、前後內容、實際格式與 revision。定位、來源或保護範圍仍不唯一時停止。
4. 指定唯一一處時使用已確認的 index；`replaceAllText` 只有在 §10 GD-04 的唯一性要求成立且 Connector 可以證明目標範圍時才使用。工具可解析 paragraph range 時，用來交叉核對同一 tab、段落與 revision；若只有文字檢索，結構敏感寫入維持唯讀。

<a id="write-unit"></a>

## 在同一段落插入或替換文字

在已核准單一 paragraph unit 內修改。先核對是否有需保留的連結、強調樣式或原生元素。若用原生 `documents.batchUpdate`，Document ID 由路徑指定。Connector 如提供 `batch_update_document`，依其 schema 傳送文件識別、`requests` 和 revision 控制。

假設已在目標 tab 定位，`[25, 31)` 為需替換的片段，不含換行。先刪除該段，再插入同一個起點。僅插入時，依核准操作省略 delete。先確認刪除後的插入點仍在原 paragraph 內。

```json
{
  "writeControl": {"requiredRevisionId": "CURRENT_REVISION"},
  "requests": [
    {"deleteContentRange": {"range": {"tabId": "TARGET_TAB", "startIndex": 25, "endIndex": 31}}},
    {"insertText": {"location": {"tabId": "TARGET_TAB", "index": 25}, "text": "已確認"}}
  ]
}
```

同一批內依序套用各 request。刪除或插入後，後續 range 使用更新後 index。這個組合只處理同一 Structural Unit。跨段、下一節及使用到前一寫入結果的後續 Unit，先完成上一 Unit 的即時回讀，再依 fresh revision 與結構重新定位。區分 Google API 的 `writeControl` 與 Connector 的實際頂層參數名稱。若 revision mismatch，回到 CSV、重新讀取並定位，舊 index 作廢。若回應中斷，有實際 Write 送出證據才記錄 `WRITTEN_UNVERIFIED`，送出未知則明記未知；先讀目前文件，確認目標、文字唯一性、前後結構及實際 revision，再依 §09 判定。

若操作符合 GD-04 且只在一個 tab 進行，原生 `replaceAllText` 的單一 request 形狀為 `{"replaceAllText":{"containsText":{"text":"唯一舊詞","matchCase":true},"replaceText":"新詞","tabsCriteria":{"tabIds":["TARGET_TAB"]}}}`。修改前核對完整適用範圍的唯一性與保護區，寫後使用實際段落讀回。不指定 `tabsCriteria` 時可能涵蓋全部 document tabs；查不到目標 tab 或範圍時維持唯讀。

**已核准全文換字且同一詞出現多次時**，先於全部核准 tabs 和相應原生容器枚舉命中，包括表格 cell 與連結顯示文字。逐處記錄 Anchor、舊／新文字、允許修改的文字範圍和需保留的原生屬性。用一個命中作一個 Structural Unit，逐次以最新回讀 revision 和重新確認的 index 寫入；每次讀回已改該處、仍未改的其餘位置和相鄰結構。最後重跑原範圍的文字枚舉，並核對樣式／URL／表格。

在受控單 tab 短文件的一字替換中，也曾先在待換字的結束 index 插入新字，再刪除原字的半開範圍。以原字位於 `[25,26)` 為虛構示例，先送 `insertText.location: {"tabId":"TARGET_TAB","index":26}`，再送 `deleteContentRange.range: {"tabId":"TARGET_TAB","startIndex":25,"endIndex":26}`。兩個 requests 在同一已核准 Unit 使用同一批 `writeControl`。原案例逐處保留了連結 URL、表格結構、樣式與換行。插入點與原 text run／link 邊界必須先核對，其他長度、跨 run 或多 tab 需要各自讀回及證據。

<a id="format-and-native-elements"></a>

## 樣式繼承、表格與原生元素

- **段落樣式**：先讀同文件中一個已驗證且同角色的段落，核對 `paragraphStyle.namedStyleType` 與段落的實際屬性。Heading 用段落樣式保留 outline。若需修正指定 paragraph 的 named style，`updateParagraphStyle` 使用該 Unit 的 `range`、`paragraphStyle`、`fields`。例如設定 `paragraphStyle: {"namedStyleType":"HEADING_2"}` 時，`fields` 為 `namedStyleType`。讀回同一段及鄰段的 outline 與實際樣式。
- **文字樣式與連結**：只調整核准的 run；`updateTextStyle.range` 指定已讀回的 UTF-16 範圍，`textStyle` 填實際要套用的屬性，`fields` 只列該屬性，如 `bold`。樣式 span 的 end 隨插入文字長度更新。要保留連結時同時核對連結文字及 link target，檢查是否影響相鄰 runs。只看到 `NORMAL_TEXT` 或文字存在時，繼續查實際 run、段落與連結資料。原一次標題縮小雖以不含段末換行的 range 送出，回讀仍顯示樣式延伸到換行。若換行列入保護，視為與 Expected 不符，依 §09 停止；不可用請求的 endIndex 當作實際格式影響範圍。原大文件試作另從讀回發現既有對齊、粗體或文字顏色可能因樣式更新而改變。以已確認的原 run 值核對和保留，只使用核准欄位的 mask。
- **列表與表格**：定位到原生元素的邊界。表格須逐層核對 table → row → cell → paragraph，確認列欄位置、合併與標題列，使用實際 cell 內的文字索引。表格單元格純文字編輯與新增、刪除、合併列欄屬不同 operation。列表讀回 list 屬性、層級、項目內容與順序。原生元素或必要欄位不透明時保持唯讀，依 §10 交代缺口。表格、連結或 list 的純文字展平不能充當結構或樣式證據。
- **讀回**：每個 Unit 讀取同一 tab／segment 的 Expected 與 Actual，依 §08 深度比對前後句、相鄰 Unit、下一 Heading／Catalog、順序與保護範圍。影響頁面或表格呈現時另按任務驗收做 Render／Visual QA。只有可逆、已知、唯一的局部格式缺陷且符合 §07.3 全部條件時，才有一次 bounded correction。

<a id="tool-and-recovery"></a>

## 工具無法取得結構、版面敏感或寫入結果不明

- 純文字讀取不足時，在已准許的唯讀範圍先查能回傳 document tab、paragraph/run、table、revision 的原生讀取方式。先比對實際工具 schema 與所需證據，再判斷是否需要換環境。即使已能從匯出看到排版，原生 index 和 revision 仍須從對應文件的有效讀取取得。
- 大範圍或版面敏感且保留 Document ID 的任務，依 [Mode C](06-operating-modes-and-checklists.md) 使用 native backup → DOCX export → Candidate → 內容與版面 QA → 結構 diff → fresh read → 逐 Unit native patch → online readback。若來自匯出時點的 revision 或 Boundary 已漂移，停止並重做差異規劃。Drive raw bytes 更新屬不同工具契約。需要新檔、cutover 或權限變更時回原授權範圍確認。
- Heading 消失、段落黏接、截斷、未授權變更或不明損壞時，依 [§09](05-stop-escalation-and-guards.md) 停止寫入並保存現況。先用當前讀取界定損壞，逐 Unit 指派文字與格式來源。完整的舊匯出或核准草稿可支援逐字來源，仍需檢查時點、格式、完整性與權威；事故後副本只能保留現場。實際復原依 Gate 1／Gate 2 承接各自授權。

歷史實證包括單 tab 的原生短句插入／精確清除、唯一命中後句及 UTF-16 替換、七個單元的段落／Heading 樣式、逐處換字及保留既有表格和 URL。樣式延伸到保護換行的案例維持 STOP。大文件原生操作須逐 Unit 驗收，局部成功不代替全文件驗收。原方法依據為文件結構、唯一定位、樣式繼承、逐 Unit 讀回與 Recovery guards。表格結構修改、其他原生控制項或特定 Connector 的完整支援需各自確認。Google API 欄位可查 [Docs Requests](https://developers.google.com/workspace/docs/api/reference/rest/v1/documents/request) 與 [documents.batchUpdate](https://developers.google.com/workspace/docs/api/reference/rest/v1/documents/batchUpdate)。

具體的 [1×1 表格與 cell 寫入](09-operational-format-and-table.md#native-table)、[原生格式修正](09-operational-format-and-table.md#native-style)、[本機排版與逐頁 QA](09-operational-format-and-table.md#local-layout) 及 [中斷續接](09-operational-format-and-table.md#verification-discipline) 保留更完整操作例。
