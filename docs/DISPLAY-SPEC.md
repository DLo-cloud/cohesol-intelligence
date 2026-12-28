# Cohesol Intelligence 機會卡顯示規格（David 2026-12-27 拍板）

數據：https://raw.githubusercontent.com/DLo-cloud/cohesol-intelligence/main/opportunities.json
（每日自動更新，內容不變亦照 commit，generated_at 為當日）

## 排序（數據層已做好，前端唔使再排）
- 新鮮（未截標）排最前，按截標日由近至遠
- 2026-12-29 David 定：過期信息不顯示。數據層只出未截標，
  前端唔使再處理 Closed；某類條數少／冇係真實情況，唔好填充
- ⚠️ 2026-12-29 核實：前端預設「Earliest deadline」純按截標日升序，
  會將 Closed 排返最前，覆蓋數據層次序——預設必須跟 JSON 原次序
  （或先 Tender 後 Closed），唔好用純截標日升序做預設
- 「Open opportunities」統計只計 Tender，唔好計埋 Closed
  （2026-12-29 頁面顯示 36，實際未截止只有 21）
- generated_at 已改香港時間 +08:00，頁面日期直接顯示即可

## 狀態欄位
- `status: "Tender"`、`expired: false` → 未截標，正常顏色
- `status: "Closed"`、`expired: true` → 已截止，灰色顯示，標籤「已截止 · 歷史」

## 卡片（Widget 式）
- 頂部切換掣：新鮮 Tender／歷史 Closed
- Closed 卡：灰階＋半透明，一眼分得出
- 撳卡展開詳情（狀態、發布日、金額、來源連結），再撳收起
- 金額未知顯示「未知」，唔好填假數（value 為 null）

## 注意
- 傢俬、化妝品原料兩類目前無未截標招標，全部為歷史，屬真實情況，唔好填充
- 數據每日自動分流：截標日一過自動變 Closed 沉底，新招標自動升前

## 五大分類（David 2026-12-27 定）
1. 全部
2. 酒店設備 = 廚房設備
3. 酒店用品 = 酒店布草 + 傢俬 + 衛浴（David 2026-12-27 更正：叫酒店用品唔叫裝飾用品，衛浴亦歸酒店用品）
4. 高分子材料
5. 化妝品原料
分類掣顯示該類條數；同新鮮／歷史切換疊加使用。

## 分類顏色（David 2026-12-27 定）
- 酒店設備：藍色 #2563eb
- 酒店用品：深綠色 #14532d
- 高分子材料：紫色 #7c3aed
- 化妝品原料：紅色 #dc2626
- Closed（已截止）：一律灰色 #8a8a8a，蓋過分類色（共同點）
- 「全部」頁：每張卡跟返自己分類色，Closed 卡灰色
- 用法：卡片左邊色條＋分類標籤同色；分類掣邊框同色，選中填色
