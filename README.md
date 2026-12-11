# 工管情境系統與情境模擬遊戲（初版程式）

本 repo 是教育部教學實踐研究計畫「生成式 AI 普及下的系統分析教學：以系統查證與階段性檢核培養工管系學生系統分析能力之行動研究」的參考資料，收錄計畫書〈工管情境系統與模擬遊戲〉一節所述六套工管情境系統與六款情境模擬遊戲的**初版程式**，對應計畫書附件第 5 項（範例系統）與第 6 項（情境模擬遊戲），並附上期末報告使用的修改需求提案書。

配合課程為元智大學工業工程與管理學系「系統分析與設計」（IE226，二年級必修，3 學分）。

## 一、在計畫中的角色

本計畫要求學生以實際系統為依據進行系統分析：期中分析既有系統的需求、流程、功能與資料，期末針對同一系統的一項變更需求提出修改建議。分析結論須附可回查的系統證據，例如系統畫面、操作結果或 SQLite 資料表。

工管情境系統是學生的分析對象與查證來源。五套系統以抽籤分派給各小組，一套（工廠訪客進出登記）由教師課堂示範。

情境模擬遊戲讓學生先經歷具體的業務事件，再回到實際系統查證並建立模型。遊戲分為兩種內容：

| 內容 | 使用時機 | 呈現內容 |
|---|---|---|
| 現況理解關卡（期中模式） | 第 3 至 5 週，操作實際系統之前，約 10 至 15 分鐘 | 一項主要業務流程與一項例外情境；學生在關卡中預測操作後資料的變化，再操作模擬畫面 |
| 修改需求情境（期末模式） | 第 11 至 12 週，閱讀修改需求提案書時，約 5 至 10 分鐘 | 現有系統的限制、需求提出者的說明，以及影響範圍的引導問題與查證方向 |

遊戲不提供分析模型或設計答案。修改需求情境只呈現問題，不出現修改後的畫面、資料表或流程。結算頁分為四個區塊：觀察到的業務事件、利害關係人的新要求、可能受影響的項目、要回到實際系統確認的地方，最後一個區塊作為學生操作實際系統的查證清單。

## 二、系統與遊戲對照

| 工管情境系統 | 情境模擬遊戲 | 領域 | 系統內容說明 | 期末變更需求 |
|---|---|---|---|---|
| 品質異常回報管理系統<br>[`quality`](example-systems/quality/README.md) | 《毛邊又回來了》<br>`quality-game`<br>[線上遊玩](https://billy1125.github.io/teaching-practical-research-sad-yzu/example-systems-games/quality-game/index.html) | 品質管理 | 射出成型廠品保課登記異常、指派責任單位、登錄對策並結案；9 個畫面、5 張資料表 | 對策確認與退回：登錄對策即結案，無人確認對策是否有效<br>[修改需求提案書](change-proposals/quality-change-proposal.md) |
| 倉庫盤點管理系統<br>[`inventory`](example-systems/inventory/README.md) | 《帳上說有幾個》<br>`inventory-game`<br>[線上遊玩](https://billy1125.github.io/teaching-practical-research-sad-yzu/example-systems-games/inventory-game/index.html) | 物料與倉儲 | 家具製造廠資材倉庫登錄出入庫，建立盤點單、輸入實盤數量並結案調帳；7 個畫面、5 張資料表 | 覆盤與差異核准：重新輸入會蓋掉前次數字，盤差不論大小都整張調帳<br>[修改需求提案書](change-proposals/inventory-change-proposal.md) |
| 設備保養紀錄管理系統<br>[`maintenance`](example-systems/maintenance/README.md) | 《下次保養是哪天》<br>`maintenance-game`<br>[線上遊玩](https://billy1125.github.io/teaching-practical-research-sad-yzu/example-systems-games/maintenance-game/index.html) | 設備維護 | 金屬加工廠設備課設定保養計畫、登錄保養結果並算出下次應保養日；8 個畫面、5 張資料表 | 年度保養計畫與逾期紀錄：排不出全年計畫，逾期保養做完後看不出曾經逾期<br>[修改需求提案書](change-proposals/maintenance-change-proposal.md) |
| 員工教育訓練紀錄系統<br>[`training`](example-systems/training/README.md) | 《誰上過這堂課》<br>`training-game`<br>[線上遊玩](https://billy1125.github.io/teaching-practical-research-sad-yzu/example-systems-games/training-game/index.html) | 人力資源與工安 | 金屬加工廠管理部開設訓練梯次、受理報名並登錄結訓結果；8 個畫面、4 張資料表 | 應受訓與到期追蹤：不知道誰缺哪門訓練、誰的訓練已過期<br>[修改需求提案書](change-proposals/training-change-proposal.md) |
| 工單分派管理系統<br>[`workorder`](example-systems/workorder/README.md) | 《這張單做到哪》<br>`workorder-game`<br>[線上遊玩](https://billy1125.github.io/teaching-practical-research-sad-yzu/example-systems-games/workorder-game/index.html) | 生產管理 | 自行車零件加工廠生管課開立工單並派工，組長回報開工、完工與良品及不良數；8 個畫面、4 張資料表 | 分批報工與工時：生產中看不到進度，完工只有總數，也沒有工時紀錄<br>[修改需求提案書](change-proposals/workorder-change-proposal.md) |
| 工廠訪客進出登記系統（教師示範）<br>[`visitor`](example-systems/visitor/README.md) | 《今天誰還在廠》<br>`visitor-game`<br>[線上遊玩](https://billy1125.github.io/teaching-practical-research-sad-yzu/example-systems-games/visitor-game/index.html) | — | 電子零件廠櫃台登記訪客來訪、發證與離廠；9 個畫面、5 張資料表 | 三項，供第 10 週示範：來訪預約與受訪員工確認、未離廠追蹤、當日訪客總覽與匯出<br>[修改需求提案書](change-proposals/visitor-change-proposal.md) |
| 工廠訪客進出登記系統（修改版）<br>[`visitor-revised`](example-systems/visitor-revised/README.md) | — | — | `visitor` 依上列三項變更需求修改後的版本，供教師示範修改實作；12 個畫面、7 張資料表 | — |

系統程式位於 `example-systems/`，遊戲程式位於 `example-systems-games/`，修改需求提案書位於 `change-proposals/`。

## 三、工管情境系統

各系統以簡單的工業工程管理流程為主，每套最多 5 張資料表、2 個角色（修改版除外）。畫面以 HTML、CSS 與 JavaScript 撰寫，由 Node.js 程式讀寫 SQLite 資料庫，為離線系統，可在學生自己的電腦上執行。

執行環境為 Node.js 22.13 以上，只使用內建模組，不需要安裝其他套件：

```bash
cd example-systems/inventory
node server.js            # 開啟 http://localhost:8080
```

測試帳號、操作方式與資料表說明見各系統資料夾的 `README.md`。資料庫為系統資料夾中的 `database.db`，操作系統會改動其內容，需要保留原始資料時，先複製系統資料夾再執行。

## 四、情境模擬遊戲

遊戲為純網頁，以 Chrome 或 Edge 開啟遊戲資料夾中的 `index.html`，或點選上表的「線上遊玩」即可開始，不需要安裝，也不需要啟動 Node.js。建議使用電腦，視窗至少 1280×720，不適用手機。

本 repo 收錄的是期末版程式，標題畫面同時列出現況理解關卡與修改需求情境。期中版由建置程式移除修改需求情境後產生，建置程式不在本 repo 中。

| 按鍵 | 作用 |
|---|---|
| `WASD` 或方向鍵 | 移動一格，只能上下左右 |
| `E` | 和旁邊的人或物件互動，例如對話、使用電腦、接電話 |
| `Esc` | 關閉對話或表單；在場景中按會開啟暫停選單 |
| 滑鼠、`Tab`、`Enter` | 操作表單、選單與問題 |
| 右上角「音樂」「音效」 | 分別開關背景音樂與音效 |

角色頭上出現「！」時，與該角色對話可推進劇情。暫停選單提供完整操作說明，也可以重新開始該關。

遊戲的設計限制如下：

| 項目 | 說明 |
|---|---|
| 遊戲不是證據 | 學生報告中的流程、功能、資料表與欄位，須以實際系統的畫面、操作結果和資料庫為依據，遊戲截圖不能作為系統現況的證明 |
| 遊戲有簡化 | 為使關卡順利進行，遊戲有時以「教學提示」阻擋某些操作。提示框均標明「不是系統訊息」，實際系統不一定阻擋 |
| 資料為虛構 | 遊戲中的人名、單號與數量另行編寫，與實際系統的種子資料不同 |
| 不存檔、不連網 | 遊戲不上傳也不儲存任何資料，重新整理即回到標題，關卡重開會回到相同的初始狀態 |
| 不一致時以系統為準 | 遊戲與實際系統或修改需求提案書不一致時，以實際系統與提案書為準 |

各遊戲資料夾中的 `tools/` 為開發用的自動化測試程式，遊玩時不需要。

## 五、修改需求提案書

修改需求提案書是期末系統需求變更建議報告的題目說明。各小組以期中分析過的同一套系統為對象，依提案書的修改需求提出修改建議。五個抽籤題目各有一項修改需求；示範系統的提案書有三項，供教師課堂示範。

每份提案書包含系統現況、修改需求、原有系統的缺點、可以改進的內容、改完之後要解決的問題、待小組決議的問題、修改時的限制、報告要交出的內容與名詞解釋。提案書只說明要解決什麼問題，不說明要怎麼改；待小組決議的問題沒有標準答案，由小組在報告中寫出決議與理由。

提案書中的期末範例報告、報告範本與加分規則，連結到課程教材 repo，不在本 repo 中。

## 六、版本狀態

本 repo 為初版。依計畫書規劃，計畫開始後、正式授課前，將先完成系統與遊戲的測試，再邀請三位工業工程管理專家檢視其合理性，修訂後凍結教學版本。因此正式授課使用的版本可能與本 repo 不同。

本 repo 不包含系統規格書。各子資料夾文件中指向規格書的連結，在本 repo 中無法開啟。

## 七、作者與授權

作者：呂卓勲（Cho-Hsun Lu），元智大學工業工程與管理學系。

本 repo 的程式與文件採 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hant)（姓名標示—非商業性—相同方式分享）授權，條款全文見 [`LICENSE`](LICENSE)：

- **姓名標示**：使用時須標示作者姓名，並註明出處與授權條款。
- **非商業性**：不得用於商業目的。
- **相同方式分享**：改作或轉換後的內容，須以相同授權條款散布。

## 八、AI 協作揭露

本 repo 的程式碼與文件，在開發過程中使用 Anthropic 公司的 Claude Code 協作完成。Claude Code 是以大型語言模型 (Large Language Model, LLM) 為基礎的程式開發代理工具，可依文字指示讀寫檔案、執行程式與修改程式碼。

作者與 Claude Code 的分工如下：

| 工作 | 作者 | Claude Code |
|---|---|---|
| 設計 | 決定各系統的業務情境、功能範圍、角色、資料表與變更需求，以及遊戲的關卡與情境內容 | 依作者指示整理規格文件 |
| 實作 | 提出修改指示，審閱並決定是否採用產出 | 依規格產生與修改程式碼、測試程式與說明文件 |
| 驗證 | 操作系統畫面並核對 SQLite 資料庫；試玩遊戲 | 撰寫遊戲的自動化測試程式（各遊戲的 `tools/`） |

作者對本 repo 全部內容的正確性負最終責任。本 repo 為初版，系統與遊戲將於正式授課前完成測試與專家檢視（見〈六、版本狀態〉）。開發時提供給 Claude Code 的專案指示檔 (`CLAUDE.md`) 未收錄於本 repo。

修改需求提案書中的情境插圖由 ChatGPT 生成，已由作者審核內容正確性，各圖下方另有標示。
