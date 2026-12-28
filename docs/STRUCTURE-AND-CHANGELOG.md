# Cohesol Intelligence 情報站 — 結構與變更紀錄

定稿日期：2026-12-27（David 拍板）
用途：日後更改前先睇呢份，知道之前結構係點、而家係點、改邊度。

## 一、整體架構（無交集分工）
- 小D／VPS：採集、分析、儲存、同步。唔掂網站 HTML/CSS。
- David／ChatGPT：網站設計同接入（cohesol.com/intelligence/）。
- 介面：獨立公開倉庫 DLo-cloud/cohesol-intelligence（main 分支），
  網站讀 https://raw.githubusercontent.com/DLo-cloud/cohesol-intelligence/main/*.json
- 部署鑰匙只可寫呢個數據倉庫，掂唔到網站倉庫；私鑰只存 VPS，隨時可喺 GitHub 撤銷。

## 二、數據檔案（倉庫根目錄）
- opportunities.json — 招標機會（36 條，六小類各 6）
- buyers.json — 買家（TED 機構＋越南全國進口聚合，聚合有標明）
- suppliers.json — 供應商（TED 中標者）
- history.json — 歷史（TED 獎項＋越南樹脂進口 Comtrade 五 HS）
- 每份格式：{generated_at, count, items[], note}；未知欄位 null，絕不作假數。

## 三、採集管線（VPS）
- 程式：/opt/cohesol-intel/sync_v2.py（本機副本 ~/workspace/cohesol-intel/sync_v2.py）
- 定時：systemd cohesol-intel-sync.timer，每日 23:50 UTC（香港 07:50）
- 來源：TED 歐盟採購 API（法／葡／西，CPV 分類）＋ UN Comtrade（越南 HS3901/3902/3903/3904/3907）
- 六小類 CPV：酒店布草、傢俬、廚房設備、衛浴、高分子材料、化妝品原料
- 標題英／法／中三語（MyMemory 翻譯＋快取）
- 每日照 commit（David 2026-12-26 揀方案 A）：無新內容提交訊息註明
  「checked, no new items」，generated_at 永遠係當日
- 時區（2026-12-29 改）：generated_at／collected_at／新鮮判定一律用
  香港時間 +08:00。改前用 UTC，香港朝早 07:59 跑完頁面顯示前一日
  （UTC 日期），David 以為停更；改後頁面日期同香港日期一致
- 採集失敗保留上一份有效數據，唔覆蓋

## 四、機會排序與狀態（2026-12-27 改，2026-12-29 再改）
- 新鮮（未截標）排最前，按截標日由近至遠；status="Tender"，expired=false
- 2026-12-29 David 定：過期信息不顯示。opportunities.json 只出未截標，
  已截止唔再以 Closed 填滿每類 6 條（某類未截標少就少、冇就冇，
  唔填充）；取代 2026-12-27「Closed 歷史排後」做法。
  history.json（授標歷史）不受影響
- 搜尋池 100、窗口 180 日
- 改前問題：按發布日排，36 條入面 23 條已過期排喺前面（David 截圖指出）
- 改後實測（2026-12-27）：新鮮 21、歷史 15；傢俬、化妝品原料當時無未截標，
  全屬歷史，屬真實情況唔填充

## 五、顯示規格（定稿，2026-12-27 David 拍板）
### 五大分類
1. 全部
2. 酒店設備 = 廚房設備
3. 酒店用品 = 酒店布草 + 傢俬 + 衛浴
   （更正紀錄：原名「酒店裝飾用品」，David 改為「酒店用品」；
    衛浴原歸酒店設備，David 改歸酒店用品）
4. 高分子材料
5. 化妝品原料
### 分類顏色
- 酒店設備：藍 #2563eb
- 酒店用品：深綠 #14532d
- 高分子材料：紫 #7c3aed
- 化妝品原料：紅 #dc2626
- Closed：一律灰 #8a8a8a，蓋過分類色
- 「全部」頁每卡跟自己分類色，Closed 卡灰色
### 卡片（Widget 式）
- 頂部：分類掣（顯示條數）＋新鮮 Tender／歷史 Closed 切換
- 卡：左邊分類色條＋分類標籤＋狀態標籤＋截標日＋標題＋小類／市場
- 撳卡展開詳情（狀態、發布日、可信度、金額、來源連結），再撳收起
- Closed 卡灰階＋半透明，標「已截止 · 歷史」
- 金額未知顯示「未知」（value=null，唔填假數）
### 示範 Widget（對話內，讀真數據）
- v1 新鮮／歷史切換；v2 加五分類；v3 定稿加分類顏色

## 六、高分子材料圖片（進行中，2026-12-26 定方向）
- 方案 B：統一母版手＋真顆粒 clone 上掌心，背景鋪滿同款材料
- 手腕 QR 直接印皮膚（無白底標籤，掃去情報站對應品類頁）
- 掌紋微點暗碼＋全圖隱形水印（編碼 COHESOL|品類|日期|校驗碼）
- 圓形 icon 置中裁，唔含 QR；方形入網站；透明剪切版拼圖
- 每日 10 品類，CSV 進度表打勾，JSON 登記解碼
- 檔案：~/workspace/your_files/cohesol-polymer-images/
  （品類進度表.csv、materials_registry.json、sample/ABS v1–v4）
- ABS 樣板 v4 為現行版式，待 David 確認掃描後開第一批 10 類
- 方案 C（親手拍）已否決：供應商太多、需時太久

## 七、變更歷史
- 2026-12-22：Phase 1 每日 RSS 情報上 VPS（intel.py，23:30 UTC）
- 2026-12-24：V2 採購情報規格定版；無交集分工；真數據原則（未知 null）
- 2026-12-25：V2.1 真數據包上網站；倉庫＋部署鑰匙接通，每日自動 push
- 2026-12-26：網站改讀倉庫 raw 連結；方案 A 每日照 commit；
  高分子圖片方案 B 定方向，ABS 樣板 v1–v4
- 2026-12-27：機會新鮮優先＋Closed 歷史分流；五大分類＋分類顏色定稿
- 2026-12-29：David 指出頁面過期信息仍排最前、最後更新停喺 12月27。
  核實：數據同步正常（12月28 香港 07:59 已推送，21 Tender＋15 Closed），
  問題有三：① generated_at 用 UTC，頁面顯示前一日 → 改 +08:00（小D 已改）；
  ② 前端預設排序「Earliest deadline」純按截標日升序，覆蓋數據層
  「新鮮排前」，15 條 Closed 佔據列表頭部、無歷史分隔，
  「Open opportunities 36」亦計埋 Closed；五大分類／顏色／新鮮-歷史切換
  未落實（現為英文七分類按鈕）→ 待前端按顯示規格改；
  ③ 三語首頁（英／法／繁中）一致：頂部導航無 Intelligence 連結，
  只有頁尾「Cohesion …」連結（品牌名拼錯 Cohesion≠Cohesol），
  WhatsApp 只有文字、無二維碼 → 待前端修。小D 部署鑰匙只可寫數據倉庫，
  掂唔到網站 HTML，②③唔係小D 改動造成

## 八、日後更改守則
1. 改數據結構／分類／顏色前，先更新呢份紀錄嘅「變更歷史」
2. 數據層改動改 sync_v2.py，部署 VPS 後手動跑一次驗證先算完成
3. 顯示層改動更新「機會卡顯示規格_俾前端.md」再轉交前端
4. 真數據原則不變：未知 null、聚合標明、示範數據唔上線
5. 私人數據（供應商聯絡、成交價、策略）永不入公開倉庫，連歷史提交都唔得
