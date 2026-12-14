# 原生表格、格式與本機排版操作實例

先讀 [Skill](../SKILL.md)、[備份與 Revision](02-preparation-and-trust-baseline.md)、[Structural Unit](03-boundary-and-structural-planning.md)、[原生編輯](08-operational-native-editing.md)及 [STOP](05-stop-escalation-and-guards.md)。以下保留受控原生操作及本機排版所累積的技術。座標、名稱及示意資料非正式目標；原有實測範圍與當次能力判定不同。不因範例存在而取得施工授權。

<a id="native-table"></a>
## 建立 1×1 原生表格，再寫入 cell

先從指定 tab 的最新原生結構確認空白插入點、原文、Revision、目標及鄰界，備份與准入通過後，單獨送 `insertTable`。原生 Request 形狀：`{"insertTable":{"rows":1,"columns":1,"location":{"index":82,"tabId":"TARGET_TAB"}}}`，以 `writeControl.requiredRevisionId` 綁定最新 revision；Connector 若用 `write_control` 依其實際 schema。

已觀察的單 tab fixture：在 82 插入後新增空段 [82,83)、table [83,88)、cell [85,87)、cell 內 paragraph [86,87)。不要把這些數字當普遍偏移量。重新讀回 table、row、cell、paragraph 的真實 index、rowSpan／columnSpan 與最新 revision，核對原鄰段及表格數量；只在通過後，以 `insertText.location` 寫入真實 cell 內位置（例 index 86，tabId 同上）。寫入六 UTF-16 單位後原 fixture table end 94、cell end 93、下一段起點 88→94。依實際回讀核對字、段尾 LF、table shape、合併、上下文及 index 位移。原連續六次操作各次 requiredRevisionId 均與前一次讀回相符。新建表格與填字是兩個依賴 Unit，不從舊座標猜 cell index。這條證據不自動涵蓋增刪列欄、merge、bookmark、chip、dropdown、多 tab 或其他 Connector；必要欄位缺少即 STOP。

<a id="precise-ranges"></a>
## 文字定位、Revision、有效樣式和備份比對

- 重複字串：曾見 `find_document_text_range` 預設回第一筆、指定 instance 2 回第二筆，未提供 total count；原兩個相鄰範圍仍是兩個命中。使用完整原生結構＋Anchor＋index 枚舉所有命中。字元計數採 UTF-16，歷史兩次 marker 的 UTF-16／code point 長度為 43/42、61/60；先插入不含 LF，立即讀回，再在已核准清除 Unit fresh get／revision，用 `deleteContentRange` 精確刪自己插入的半開範圍，保留 LF；清除後與起始原生 resource 逐欄比較，除 revisionId 外所有已回傳欄位應一致。不得把 cleanup 當任意改動基準的權限。 同一預先核准的插入→清除循環，只有 fresh current（含最新 Revision、原生結構與已回傳欄位）仍等於已驗證的 post-insert 基準、起始備份仍代表整個循環、授權仍有效，才可執行預定清除；這不是新任務免備份或額外 Recovery 授權。未知差異、身分／授權／備份失效即 STOP。若清除已成功但本機紀錄失敗，先讀回與修正紀錄，不重送 delete。原替換 [36,47) 11→14 UTF-16，後續 nested table row/cell/paragraph/run 的 index 也增加 3；驗證全部受影響 index，不只最外層。
- 過期 `requiredRevisionId` 曾回 HTTP 400 INVALID_ARGUMENT；拒絕後 fresh read 並重建定位，不盲重送。原有界拒絕例在回讀核對全部返回欄位（含 revision）未變、測試 marker 不存在，才確認零修改；不可用 HTTP 400 本身推論所有失敗都無副作用。若實際寫入狀態不明，先取得 current。REST `tabs[].documentTab.body` 與 Connector `tabs[].body` 不同；曾見 root body=null 而 tab body 有內容，不能當空文件。追 `childTabs`；unknown inline/partial 必須標不可驗，不當缺失或損壞；不可把 unsupported inline 從比較資料刪掉。必要結構無法解析時 STOP。
- 副本與原件可有已預期的 documentId、document_url、title、revisionId、tabId、tab URL 差異；逐路徑核對，其他結構、文字、樣式仍須比對。讀 parent、MIME、實際可存取性，不能以所有 metadata 不同為合理。null sharing/permissions 不是權限相等，modified_time 延遲不取代實際內容與 revision，匯出前後 fresh read。

<a id="native-style"></a>
## 原生段距、Heading、字級、保護色彩與局部修正

以下數字為已用過的受控格式方案，不是通用預設。先取得原 paragraph、原 run、同 tab Named Style、有效屬性、核准的 paragraph/text range 與 guard；同一 Unit 可以先 `updateParagraphStyle` 再 `updateTextStyle`，明列各自 fields，tabId 與半開 range。不可用 `*` 代替精確 mask。

| 操作實例 | Request 與驗收重點 |
|---|---|
| 六個普通段落各一 Unit | `spaceAbove:{magnitude:0,unit:"PT"}`, `spaceBelow:{magnitude:6,unit:"PT"}`, `lineSpacing:115`；fields `spaceAbove,spaceBelow,lineSpacing`。讀回合法 Dimension `unit:PT` 省略已請求的零 magnitude，在已確認表示下可等價，不代表缺整個 Dimension 也等於零。 |
| H1 | `namedStyleType:HEADING_1`, spaceAbove 12PT、spaceBelow 6PT、keepWithNext true；再 `fontSize:{magnitude:20,unit:"PT"}`, fields `fontSize`，text range 不含 LF。核對 headingId、outline、有效字級；若 run 的 textStyle 為空，以同 tab Named Style 驗證有效值，不憑空補值。 原有 H1 的 explicit fontSize 檢查先得 false，後以同 tab Named Style 唯讀確認有效 20PT；保留原顯式檢查失敗與獨立有效樣式 PASS，不把兩層證據混為同一結果，也不為空欄位再送寫入。 |
| TITLE／H2／H3 | 曾核准 TITLE 22PT／H2 16PT／H3 14PT、lineSpacing 120、above 10PT、below 6PT、keepWithNext、keepLinesTogether、avoidWidowAndOrphan true、pageBreakBefore false；TITLE CENTER，另明列原 `alignment,indentStart,indentEnd,indentFirstLine`（各依原方案值）、Arial weight 400、核准 bold 和 RGB。各欄位列入相應 mask。新 headingId 僅在核准的角色變更可接受。 |
| 空白間隔段 | 保留全部原字元；字級 4PT、lineSpacing 50、spaceAbove/Below 0PT、兩個 keep flags false；不能為了縮短高度刪空白文字。 |
| NORMAL_TEXT 引導段 | 保留角色，精確更新 keepWithNext、keepLinesTogether、avoidWidowAndOrphan=true，pageBreakBefore=false；原對齊和縮排受保護。 |

大文件原生操作發現：重新指定 NORMAL_TEXT 時若 mask 未列 alignment，原 CENTER 曾消失；確認全部 §07.3 Eligibility 後以 fresh revision 單獨 `updateParagraphStyle`、`paragraphStyle:{alignment:"CENTER"}`、fields `alignment` 修正一次。另有兩個已保存的粗體消失案例，原文、索引、原有效粗體及鄰界皆有 Before：第一例 `updateParagraphStyle` 重派 `NORMAL_TEXT`，再 `updateTextStyle` 只改 `fontSize,weightedFontFamily`，原 bold=true 消失；確認 §07.3 資格與 fresh revision 後，一次 `updateTextStyle`、`textStyle:{bold:true}`、fields `bold` 修正原核准段落範圍，包含該次已核准的 LF，讀回原粗體恢復且其他受保護欄位不變。第二例 `updateParagraphStyle` 的 mask 不含 `namedStyleType`，文字 mask 同樣只含 `fontSize,weightedFontFamily`，仍發生粗體消失及 run 合併；再依原範圍與核准 LF 做一次 bold-only 修正，receipt 確認除 revision 與獲准 bold 外其他已回傳欄位保持。保留兩次原異常及驗收，不能由第一例歸因 Named Style 或由第二例歸因字型；沒有單因隔離實驗。LF 未核准、存在其他差異或資格不符仍 STOP。後續受控寫入按原 effective run 明列 `fontSize,weightedFontFamily,bold,foregroundColor`：`weightedFontFamily:{fontFamily:"Arial",weight:400}`、`bold:false/true`、`foregroundColor:{color:{rgbColor:{red:0,green:0,blue:0}}}` 等核准值。不得假定所有正文為黑色或非粗體。原 813 個普通段落拆成 1770 個原有效色／粗體 span（125 粗體、1645 非粗體），11 個混合粗體段；另有 97 個標題 Unit。歷史方案 910 Unit 展開為 1867 個文字樣式 Request，而實際原生操作只到 Unit 0–24；不能把規劃數量當已執行數量；依實際原 run 展開，Heading 另按核准方案。驗收同一 UTF-16 範圍的實際有效樣式及連續覆蓋，允許合法 split/merge，但禁止缺口、重疊、零長度 span 或漏保護。weight 900 不是 400；缺 foregroundColor/color 容器不是黑色。 已保存的驗證反例拒絕 weight=900；只有回應含已確認的 `weightedFontFamily` 容器與正確 `fontFamily`，且該合法表示確定省略的 weight 為預設 400 時，才可將省略值正規化成 400。容器／fontFamily 不見、未知繼承或不同有效 weight 不可補成預設。核對完整有效樣式，保留原始回傳。已觀察 120.00001 vs 120，當時有界唯讀重驗採 0.0001 絕對容差，僅該有證據的數值表示，不泛用於所有欄位。

段尾 LF 是獨立保護條件。曾有 26→22PT 的字級修改雖 range 排除 LF，Actual 仍改到 LF，維持 STOP、不重送。只有已明確核准的段尾格式變更，才能按方案驗收其 LF，例如普通段落的 text end 包含 LF、paragraph request 的 end 為 end−1；Heading 非空時 text request 排除 LF 但仍查 Actual LF。歷史另一個 TITLE STOP 經唯讀重新核對候選明確授權的段落標記 22PT／bold／color 及有界浮點表示；只在原已授權條件完整驗證後記 PASS_AFTER_READ_ONLY_REEVALUATION，沒有重送；保留舊 STOP，不用後見證據宣稱當時寫入自動 PASS。保留 bullet metadata、非 style 屬性、link target、相鄰段及完整文字。字面 • 或 URL 不是 native list/hyperlink。 一個既有段落的 URL 為純文字且無 link 屬性；另四個含字面 • 加空格的段落，原三個 runs 合併為一個 run，仍為字面 bullet，非 native list。核對文字、UTF-16 bounds、有效樣式與原生 metadata，真正的 list/link 另讀 ID、層級與 target；不得把視覺外觀或 run 合併視為原生元素驗證。已核准新增連結的例：`updateTextStyle` range [62,68)、tabId、`textStyle:{link:{url:"https://example.com"}}`、fields `link`；原 [62,69) run 曾分成 link run [62,68) 及 LF run [68,69)，link 同時出現 underline=true 和 RGB(0.06666667,0.33333334,0.8)。核對 URL、合法連帶樣式及 guard，不只查 link 欄位。

<a id="local-layout"></a>
## 短表格跨頁、小標／引導段孤懸：本機 DOCX Candidate

本機 Mode C 的 Candidate 和原生 Docs 不共用寫入契約。匯出若遇 DNS 失敗，先確認該次唯讀操作沒有副作用，再依核准範圍有界重試，不由匯出成功推論寫入能力。保留原文件、已驗證備份和 Candidate SHA-256，按 [Mode C](06-operating-modes-and-checklists.md)執行。純排版只改核准的 pPr/rPr/tblPr/trPr/tcPr；property container 放在其 schema 位置，依既有函式庫的屬性順序（歷史用 `_tag_seq` 檢查，屬版本敏感內部資訊）插入，不把格式修改混入內容。短單格表格可用 `w:trPr/w:cantSplit=1`，格內 `w:keepLines=1`、`w:keepNext=0` 避免整串 cell 跟著移動；保護表格形狀、文字和未授權 margin。真正短標籤和冒號引導段使用 keepNext，短段 keepLines；歷史 <130 字元只為 fixture 的角色判定，長引導段 keepNext=1／keepLines=0 讓前幾行可以換頁。保留原 Heading 語意，不全域套用。

內容驗收逐字、逐段、表格 cell、順序、section geometry；保留 `w:t/tab/br/cr`，只對已知 U+000B soft break 做表示映射，不能全域壓縮空白。核對非格式 document.xml、ZIP 成員名及未改 members exact bytes。若 ZipInfo offset 錯誤，重新開啟兩份 archive 比對。中文缺字先查 renderer 字型配置，曾只設 `FONTCONFIG_FILE` 指向可用現有字型的設定後以同 DOCX 同 renderer 重出，不改文件字型或安裝系統字型。保留缺字的失敗預覽及新版本身分，不拿失敗預覽充當 PASS。使用可用的 PDF reader／Poppler 輔助；若 fitz 不可用可用既有 pypdf／Poppler。PDF 與頁面圖綁 exact Candidate hash，核對頁數、逐頁圖檔、頁面空白／裁切、表格、標題邊界；`-bbox-layout` 可輔助文字框、非空白 glyph inventory（Counter 非順序），不能取代全頁實際視覺檢查。歷史排版 69→70→71 頁：先修 6 處短表格／標籤，再修 3 處引導段孤懸；每版重新 Render、案例報告記載最後 71 頁原尺寸逐頁驗收，另有 5 頁視覺抽查。逐頁驗收與抽查是不同證據，不可以抽查代替全頁驗收。歷史 PDF 文字抽取曾重排 emoji，並見 3 個額外 U+0001 控制字元；非空白 glyph Counter 只是輔助 inventory，不證明原文順序或容許任意控制字元，仍須逐字比對來源 XML 與逐頁實際視覺 QA。內容與視覺證據分離。本機候選 PASS 不外推原生線上版面 PASS；最終風格取捨仍由使用者確認。

原生匯入從核准原稿而非任意已排版檔開始；驗 MIME、parent、段落、表格、文字及 UTF-16 bounds。原本 910 段、8 單格表格的例：匯入文字與 bounds 相等但 runs 1121→1964、42980 codepoints 新增顯式 Arimo weight400、8 tableStyle 固定寬 451.45PT，NORMAL_TEXT spacingMode 從 COLLAPSE_LISTS 變為 NEVER_COLLAPSE；本機字型 Arial Unicode MS、原生 Arial／Arimo 分開讀。 該次兩份原生資源比較的 explicit paragraph style 及 page style 保持相同；按文字／bounds、runs 與字型、段落屬性、Named Style、表格及頁面樣式各層驗收，不能將部分差異推成全部格式改變或推定唯一匯入根因。不可把匯入保真等同原生排版保真。依核准候選將 OOXML `w:sz` ÷2 PT、before/after ÷20 PT、該 auto line spacing ÷2.4 轉原生 percent，映射 Title/Heading、keepNext/keepLines；移除原生單一段末 LF 僅用於內容比較；保護 alignment/indent 及 run。原單 tab、每個 1×1 table 的 cell 只有一 paragraph 的已保存計畫，核准非表格段落 `pageBreakBefore:false` 時才以精確 paragraph mask 設定；cell paragraph 不寫此欄。由最新 native paragraph/run/table indices 建 range，不用 OOXML offset 猜；若遇未知 run、table shape、順序或文字不匹配即 STOP。使用 native `updateTableRowStyle` 時，Request 參數配置為 `tableStartLocation:{index,tabId},rowIndices:[0],tableRowStyle:{preventOverflow:true},fields:"preventOverflow"`，實際 index、tabId 與 rowIndices 依最新原生結構及核准範圍設定。本機 cantSplit 的驗收不能取代原生 Google Docs 的驗收；cell paragraph 不寫 pageBreakBefore。線上另做實際 Render/Visual QA。 施工須取得授權，並分項讀回 `tableRowStyle.preventOverflow`、實際 row indices、table shape（row/cell 數與 span）、cell 文字、所有受影響原生 indices、相鄰及其餘欄位；逐頁線上 Render/Visual QA 另驗，不以 row style PASS 代替版面。缺必要欄位即依適用 STOP，不以參數範例或本機排版結果代替實際原生寫入與讀回證據。

<a id="verification-discipline"></a>
## 中斷續接與驗證器邊界

首次及續接 dispatch 前是硬門檻：確認無未解決 `pending`／`halted`；存在時先 fresh read 判明 Actual、已保存 request／receipt 與原授權，不能進入新寫入。核對核准 Candidate SHA-256、Plan hash、chunk、cursor、最新 revision、documentId／tabId、目前 Unit 文字、實際 index、順序與 guard；任一未知或不一致即 STOP，保留現況。僅在全部相符且授權、備份仍有效時執行原核准 Unit。這是操作契約；本機紀錄不能作為交易原子性的證明。

每 Unit 先存 Before、Request、Candidate/plan identity、cursor/revision，再標記 pending；只有實際送出才記 dispatch。單一 batch 後立即 fresh read、核對，PASS receipt 保存後才推 cursor/revision 並清 pending。未取得 After 不能證明已寫或未寫，勿重播。檢查 document/tab identity、revision、唯一位置、boundary、index 位移、run/span、link target、protected metadata、完整證據。FAIL 與 UNVERIFIABLE 分開；正面措辭、聚合分數、初審、自測或中斷的獨立審查均不能替代各項實際狀態。歷史離線反例揭露 false-PASS（錯 identity、漏欄、partial、重複定位、run 缺口、權重等）；不為配合檢查器偽造 replace_text plan 或降低 V，改以人工逐欄核對及經授權的原生操作。能力或 After 缺失保留 U，不把其他欄位 PASS 抹去，也不宣稱完整 PASS。操作案例中 9 個反例被拒絕、21 Unit 回歸通過；直接原生 per-Unit 方法完成 25/910 Unit，當時沒有未決寫入。局部 Unit 通過與全文件線上驗收分開判定。AI 自行取得可查證技術資料，只有目標、範圍或取捨需要使用者確認；不讓使用者填工具資料表。

<a id="bounded-regressions"></a>
## 歷史修正與規劃邊界的補充

- 一次字級延伸到 LF 的 STOP 後，另案獨立核准的逐處替換仍須保護當時已觀察的 22PT LF 與原 URL；枚舉標題、正文、連結顯示文字、table 共四處，各自更新、讀回。原字串命中 4→0、新字串 0→4；不倒推前一 STOP 為 PASS。
- OOXML 行距換算僅適用來源已核實的 auto lineRule；exact 或 atLeast 不套相同公式。匯入文字等價、候選版面以及後續 native patch 是不同驗收。
- 規劃任務先讀原生結構與 Skill，釐清目標版面及是否須保留同一 Document ID；「內文不可改」是保護條件，不是施工許可。比較合法路徑、提出 Candidate＋有界 native patch 方案、等待授權。歷史多輪唯讀規劃報告所述前後可見資料相等，不等於其後寫入或全部工具能力已驗證。
- 驗證前須判斷工具是否支援該類格式，逐欄讀回而不硬套 replace_text；結構 FAIL 與 style/link UNVERIFIABLE 分開。人工判定若有獨立依據，另列而不將工具結果改成 PASS。曾在固定離線反例中比較兩種方法，各有 8/8 有界判斷，未增加正確案例；12 份保存的輸出及 exit code 只支持當次比較，不支持普遍正確性、速度優勢或執行時重跑。

### 核對範圍與失敗證據補充

- L5／V5 大文件原生格式作業，每 paragraph／單格 table 依核准 plan 一 Unit，使用最新 revision，立即 full `get_document` 比對 identity、全文、index、段落、有效 run/span、鄰界、順序、原生元素及其他已回傳欄位。符合 §07.3 才有一次局部修正；未通過不得進下一 Unit。案例中 25 段落 receipt 及 28 次 revision 鏈對應已完成的 25/910 Units；最終快照另核對未改 top-level 元素。中間完整 resource 與全文件線上版面須各自驗收。
- 離線資料無法證明目前授權、freshness、備份可開啟、或缺少原生 Named Style 的有效繼承；原反例包括 Heading 最低 V 不足、unsupported inline 被丟棄、partial 被誤判損壞、nullable bullet、未知 intent、table 內文字被任意套 L2 下限。依實際風險與證據分類，不自造更低或更高的等級；核對 FAIL 與 UNVERIFIABLE，無自動 repair。
- 只改重複句的後一句：以兩個原生命中及 Anchor 定位核准後一處，假設要改一字的 `[73,74)`，同一 Unit `deleteContentRange` 再 `insertText` at 73、fresh revision；核對前句、LF、最終文件 index 不變，以及除核准一字和 revision 外實際 resource 無差異。
- 純排版歷史三個 DOCX 版本逐一比對，保持 910 paragraphs、1121 runs、854 個直接 rFonts、44655 個 w:t 字元、8 個 1×1 tables、7 個未改 ZIP parts exact；逐層核對非格式 XML 與 section geometry，不僅比對文字。原 fixture 沒有原生 hyperlink，不作原生連結保真的實證。
