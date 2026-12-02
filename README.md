# FinTech Toolkit（理財工具箱）

> 功能更新紀錄見 [CHANGELOG.md](CHANGELOG.md)。

把四個原本獨立的理財小工具 + 一份理財觀念參考頁，合併成一個共用外殼（導覽列 / 深淺色主題 / 手機版）的靜態網站，部署在 GitHub Pages。

**上線網址：https://sinliongtoo.github.io/FINTECH_plan_check/**
Repo：[SinLiongToo/FINTECH_plan_check](https://github.com/SinLiongToo/FINTECH_plan_check)

> ⚠️ 這個 repo 是**全新的合併專案**。四個原始工具的原始檔案完全不會被修改或搬移，只會被「複製」進來後再套上共用外殼。原始位置：
> - `Projects_antigravity/taiwan stock label drop`（股價下跌追蹤器）
> - `Projects_antigravity/rebalance_FINTECH`（跨市場再平衡計算機）
> - `Projects_antigravity/退休計算 retire`（退休試算）
> - `LOAN INVESTMENT FINTECH TOOL`（貸款 vs 投資試算）

---

## 九個頁面

| 頁面 | 來源 | 資料來源 | 備註 |
|---|---|---|---|
| 📉 [股價下跌追蹤](tools/stock-drop/) | `taiwan_stock_v4.html` | `data/stock_data.json`（見下方管線） | 14 檔內建（台股個股 + TAIEX）+ VT/BND/SOXX + 美股搜尋（55 檔資料庫）；「➕ 加入再平衡」一鍵把目前個股送到再平衡；資料超過 4 天未更新會顯示警示 |
| 📊 [大盤與五大權值](tools/big5/)（新增） | 外部專案「stock inculde big 5」（Antigravity）複製整合 | `data/big5_market_data.json`（`fetch_big5_data.py`，每日自動更新） | 台股加權指數「扣除五大權值股（台積電、聯發科、鴻海、廣達、台達電）」後的真實漲跌、五大權值貢獻點數、波段漲跌天數、連漲連跌、最大回撤、拉積失真日數；美股四大指數與 VT/VTI/BND/TSM/NVDA/GOOGL；CPI／PMI 總經分頁（僅美國 CPI／核心 CPI 為 BLS 官方數據並自動更新，台灣 CPI 與各項 PMI 為原專案示意數據，頁面已標示）。五大權值權重為原專案的固定近似值 |
| ⚖️ [再平衡計算](tools/rebalance/) | `rebalance.html` | `data/stock_data.json` → `data/quotes.json`（全部台股上市櫃 + S&P 500 + 熱門美股 ETF/ADR 最新收盤）→ AllOrigins（目前已不可用）；查不到時畫面會提示手動輸入 | 雙幣別（TWD/USD）獨立投入 or 全球統一再平衡；持股自動儲存在瀏覽器、可匯出／匯入 JSON；開頁自動更新股價；每個價格標示收盤日期，過期顯示警示 |
| 🏖️ [退休試算](tools/retirement/) | `retirement simulation.html` | 純本地試算 | 內建中英文切換、巴菲特金句跑馬燈；可「從再平衡計算帶入投資資產」 |
| 💰 [貸款投資試算](tools/loan/) | `fintech_loan_investment_tool.html` | 純本地試算 | 內建 20 句中英雙語理財金句跑馬燈、Help 按鈕直達說明頁 |
| 📜 [人生財務守則](tools/rules/)（新增） | 全新內容 | 純靜態 | 11 條理財法則（72法則、100減年齡、50-30-20、解套公式、複利成長…，以及 2025 新書的「財富階梯」6 級與「五種財富」），內建中英文切換 |
| 🎙️ [投資名言 2000 句](tools/quotes/)（新增） | 全新內容 | 純靜態 + 瀏覽器內建語音（Web Speech API） | 2000 句中英雙語金句：#1–600 為約 94 位作者／出處的名言（含論語、道德經、史記等中國經典；#501–600 為「夠了、心態、喜悅、花錢的藝術」主題），#601–800 為 20 本 2018–2025 年理財／心態新書的書摘重點，#801–1000 為 20 本 2019–2025 年「情緒穩定」主題新書的書摘重點（皆為改寫而非原文引用，標示「（書摘）」），#1001–1100 為運動員（喬丹、阿里、柯比、費德勒、大谷翔平…）與「韌性」主題名言；#1101–1400 為人生智慧名言（論語、孟子、道德經、莊子、大學、中庸、王陽明、曾國藩、蘇軾、日本諺語、稻盛和夫、賈伯斯、杜拉克、Naval…）；#1401–1600 為 20 本經典理財書書摘、#1601–1800 為 20 本成長與職涯書書摘、#1801–2000 為 20 本健康、人際與家庭書書摘；語音朗讀（中文／英文／中+英）、自動播放、上一句/下一句、隨機、循環、語速/間隔、作者篩選與搜尋；分類標籤（投資名言／理財書摘／情緒穩定書摘／🏅 運動員·韌性／🌏 人生智慧／📈 成長職涯書摘／💚 健康與家庭書摘／⭐ 收藏）與分頁載入；收藏；今日金句（首頁同步顯示）；分享圖卡（PNG）；定時停止與睡前模式；自動播放時螢幕保持開啟（避免手機鎖定後中斷）；未能可靠查證出處的句子標示「（傳）」。資料在 `tools/quotes/quotes-data.js` |
| 🗂️ [個人財產盤點](tools/inventory/)（新增） | 全新內容 | 純本地（資料存在瀏覽器 `localStorage`） | 9 大類（現金、投資、不動產、保險、退休金、版稅與智財、數位資產、其他、負債）逐項記錄估值、年收入、受益人、文件存放位置與確認日期；多幣別（即時匯率換算）；自動算出淨資產、被動收入與各類占比；淨資產年度快照與趨勢圖；流動性分層與緊急預備金月數；資產所在國家與國外資產（美／日／英…當地遺產稅提示與扣抵）；台灣／美國遺產稅粗估（逐步算式）與繼承人稅後可得；預期繼承；不動產公告現值試算；壽險保障缺口；重要聯絡人與「給家人的摘要」列印；每類附台灣稅務重點與「要小心的事」（2025 年度）；可從再平衡帶入投資總值、匯出／匯入、列印存 PDF；明確提醒勿輸入密碼與私鑰 |

四個原始工具都是**單一 HTML、無 build step**，內嵌全部 CSS/JS，天生適合 GitHub Pages；新增的兩個頁面完全用共用設計系統（`assets/shared.css`）新寫。語音使用瀏覽器內建的 `speechSynthesis`，不需要任何外部服務；實際音色取決於使用者裝置上安裝的中/英文語音。詳細個別驗證結果見下方「工具驗證」章節。

---

## 共用外殼功能

- **導覽列**：所有頁面共用，可在 5 個頁面間自由切換，工具頁另外有常駐的「← 返回總覽」按鈕。
- **深/淺色模式**：全站共用一顆切換鈕（存在 `localStorage`），四個原始工具 + 新增頁面全部都支援（Rebalance/Loan 原本就用 CSS 變數管理色彩，直接加一組淺色變數；Retirement 是 Tailwind 工具類寫死深色，改成針對實際用到的類別逐一覆寫；Stock Drawdown Explorer 本來就有 light/dark class，直接接上共用按鈕）。
- **手機版**：所有頁面在 375px 寬度下都可正常操作（表格橫向捲動、輸入區可折疊、股票 chip 列有 ‹ › 按鈕可左右捲動）。
- **可安裝成 App（PWA）**：`manifest.webmanifest` + `sw.js`（由 `assets/shared.js` 自動註冊）。手機「加入主畫面」後像 App 一樣開啟；離線時仍可開啟所有頁面（網路優先、離線才用快取，不會卡在舊版）。修改預先快取清單時記得把 `sw.js` 的 `CACHE` 版本號加一。
- **首頁今日金句**：首頁上方顯示與名言頁相同的「📅 今日金句」，點擊直接跳到該句。
- **工具間串接（皆存在使用者自己的瀏覽器 `localStorage`）**：

  | key | 寫入者 | 讀取者 | 內容 |
  |---|---|---|---|
  | `ftk-rebalance-v1` | 再平衡 | 再平衡、退休試算 | 持股、加碼金額、匯率 |
  | `ftk-rebalance-pending` | 股價下跌追蹤 | 再平衡（下次開啟時合併後清除） | 待加入的股票 |
  | `ftk-quotes-*` | 投資名言 | 投資名言 | 語音設定、上次位置、分類、收藏（`favs`） |
  | `ftk-assets-v1` | 個人財產盤點 | 個人財產盤點 | 財產項目清單（讀取 `ftk-rebalance-v1` 帶入投資總值） |
  | `ftk-theme` | 全站 | 全站 | 深／淺色 |

- **首頁最後更新時間**：用 `document.lastModified` 讀取 GitHub Pages 回報的實際檔案更新時間，不需要手動維護日期字串。

---

## 投資名言：手機上的自動播放

語音朗讀使用瀏覽器內建的 Web Speech API（`speechSynthesis`），不需要外部服務，但受手機系統限制：

| 情況 | iPhone（Safari／加入主畫面的 App） | Android（Chrome／App） |
|---|---|---|
| 螢幕開著、頁面在前景 | ✅ 正常自動播放 | ✅ 正常自動播放 |
| 螢幕鎖定或關閉 | ❌ 立刻停止 | ❌ 可能多念一兩句後停止 |
| 切到其他 App | ❌ 停止 | ❌ 停止（背景計時器也會被放慢） |

這是手機系統對網頁的限制，網頁本身無法繞過。因此：

- **自動播放時螢幕保持開啟**：按下「▶ 自動播放」後，頁面會透過 Screen Wake Lock API 要求螢幕不要自動變暗、鎖定，狀態列顯示「🔆 螢幕保持開啟」；按停止、播完或「⏲ 定時停止」時間到就自動解除，恢復手機原本的鎖定設定。建議把亮度調到最低放在旁邊聽，搭配「🌙 睡前模式」使用。
- **支援度**：Android Chrome、iPhone iOS 16.4 以上（Safari 與加入主畫面的 App）。不支援的瀏覽器照常播放，只是不會顯示 🔆、螢幕仍會依手機設定自動鎖定。省電模式下系統可能拒絕保持螢幕開啟。
- **切到其他 App 或手動按鎖定鍵**，系統仍會停止朗讀；回到頁面後按「▶ 自動播放」即可從同一句繼續（頁面會記住目前位置）。
- **播放時間沒有上限**：「⏲ 定時停止」選「關閉」時會一直播下去（開著「🔁 循環」就會不斷重頭播），螢幕也會一直保持開啟，直到按停止；也可以選 10／20／30／60 分鐘後自動停止。「🌙 睡前模式」只是一鍵設定為語速 0.8x、間隔 5 秒、20 分鐘後停止，按下後仍可改成其他時間或關閉。
- **離線使用**：
  - **頁面與名言內容可以離線**：只要有網路時打開過一次（或已加入主畫面安裝成 App），2000 句名言與頁面都會存在手機裡，沒有網路也能開啟、瀏覽、搜尋與收藏。
  - **語音朗讀能否離線，取決於裝置的語音引擎**：

    | 裝置 | 離線朗讀 |
    |---|---|
    | iPhone | ✅ 可以，iOS 內建的中英文語音存在手機上 |
    | Android | ⚠️ 通常可以，但要先到「設定 → 文字轉語音 → Google 語音服務」下載**中文（台灣）**與**英文**語音資料 |
    | 電腦 Chrome | ⚠️ 頁面可能選到需要網路的「Google 國語（臺灣）」等線上語音，離線時可能沒有聲音 |

- **若需要真正在螢幕關閉時播放**（例如通勤放口袋），必須改成預先產生的語音檔（`<audio>` 搭配 Media Session，鎖定畫面可顯示播放控制）。代價是 1100 句的語音檔約 30–100 MB、每次新增名言都要重新產生、聲音固定為同一種，目前未採用。

## 股價資料策略：為什麼選 GitHub Actions + yfinance

GitHub Pages 只能放靜態檔案，不能跑 Python，所以「即時抓股價」（含美股搜尋）不能直接沿用原本工具裡的 `server.py`（本機 CORS 代理）。討論過程中比較了 4 種做法：

| 方案 | 做法 | 優點 | 缺點 | 是否採用 |
|---|---|---|---|---|
| A. 雲端代理 (Cloudflare Worker) | 部署一個免費 Worker，功能等同 `server.py`，前端即時呼叫 | 使用者輸入任意美股代號都能「當下」即時查 | 需要額外的 Cloudflare 帳號、多一個服務要維護 | 否 |
| B. 純靜態、無即時資料 | 比照 `update_prices.py`，本地先跑腳本把股價寫死進 HTML | 零額外服務、最穩定 | 股價不即時，美股搜尋功能有限 | 否（當作內建 fallback 資料，見下） |
| C. 公開 CORS Proxy | 直接呼叫 `corsproxy.io` / `allorigins` 等公開代理轉發 Yahoo Finance | 最快實作 | **實測證實不穩定**：Rebalance 用這個當備援時，同一批請求裡部分代號成功、部分 `net::ERR_FAILED`，且失敗時沒有任何提示，會靜默顯示舊資料 | 僅保留給不在方案 D 資料庫裡的自訂代號當最後備援 |
| **D. GitHub Actions + yfinance（主要方案）** | 排程 Action 在 GitHub 自己的伺服器上用 `yfinance` 抓資料，寫成靜態 `data/stock_data.json` 並 commit 回 repo；網頁只讀這份預先算好的 JSON，同源請求、無 CORS 問題 | 不需要額外帳號/服務、完全留在 GitHub 生態系內、同源不受 CORS/流量限制 | 資料是「排程快取」而非使用者輸入當下即時抓，最多落後到下一次排程；覆蓋範圍限定在內建的 55 檔 ticker map | ✅ 是，Stock Drawdown Explorer 與 Rebalance Engine 兩個工具共用 |

**方案 D 的實際運作方式**：

1. `fetch_stock_data.py` 用 `yfinance` 抓每檔股票的**週線**完整歷史（`period="max", interval="1wk"`），計算 52 週高低、漲跌幅，寫進 `data/stock_data.json`。改用週線而非日線是刻意的選擇：跟兩個工具內建的「Weekly GBM data」粒度一致，也讓檔案大小可控（55 檔股票、完整歷史，約 7 MB）。內建 ticker map 涵蓋 Stock Drawdown Explorer 的 14 檔台股 + TAIEX、Rebalance 的 VT/BND/0050 預設持股，再加 6 檔大盤 ETF 與美股大型股（共 55 檔）作為美股搜尋的資料庫。
2. GitHub Actions 排程在台股收盤（UTC 06:30）與美股收盤（UTC 22:00）各跑一次，也可手動觸發（`workflow_dispatch`）。
3. 因為抓資料的動作發生在 **GitHub Actions 的伺服器**、不是使用者瀏覽器，完全沒有 CORS 問題。
4. Action 用 `github-actions[bot]` 身分把更新後的 `data/stock_data.json` commit + push 回 repo；GitHub Pages 上線的網頁純粹讀取這份 JSON，頁面載入時不即時打 API。
5. **Stock Drawdown Explorer**：頁面一載入就在背景把所有內建股票的資料換成這份即時資料（不用手動按 Refresh），「Refresh current / Refresh all」按鈕偵測不到本機伺服器時也會自動用這份資料當備援；美股搜尋框直接在這份資料集裡比對代號/公司名稱。
6. **Rebalance Engine**：「🔄 自動抓取即時股價」按鈕依序嘗試本機伺服器 → 這份靜態資料 → AllOrigins 公開代理（僅限資料庫沒收錄的自訂代號）。
7. **`current_price` 額外用每日資料補新鮮度**：週線本身偶爾會被 Yahoo 延遲 1–2 天才發布最新一週的資料（見下方已知限制），如果「目前股價」也只看週線，會跟著卡住。`fetch_stock_data.py` 另外抓一段短天期的日線，只要比週線新就優先拿來當 `current_price`／`day_change`／`day_change_pct`，並記錄一個 `quote_date` 欄位標明這個價格實際對應哪一天；週線歷史本身（畫圖表用）維持不變。
8. **`data/quotes.json`：廣覆蓋的最新收盤表**（`fetch_quotes_universe.py`，同一個 workflow）。再平衡工具讓使用者自行新增任意代號，但瀏覽器無法直接呼叫 Yahoo / TWSE（沒有 CORS 標頭），公開 CORS 代理（AllOrigins、corsproxy.io、codetabs 等）實測也已全數失效。因此改在 Action 端多抓一份只含「名稱 + 最新收盤 + 日期」的輕量表：TWSE 與 TPEx 官方 Open Data 各一次請求涵蓋全部上市櫃股票/ETF，美股為 S&P 500 成分股 + 約 250 檔熱門 ETF/ADR（一次 yfinance 批次下載）。任一來源失敗時保留上一次的值，不影響主要的 `stock_data.json` 更新。

### 各頁面的自動更新

三個用到股價的頁面，都由**同一支** GitHub Actions 排程（`.github/workflows/daily_stock_update.yml`，「Daily Stock Data Update」）更新，週一到週五每天兩次，週末不更新：

| | 📉 股價下跌追蹤 | ⚖️ 再平衡計算 | 📊 大盤與五大權值 |
|---|---|---|---|
| 誰負責更新 | GitHub Actions「Daily Stock Data Update」 | 同一支排程 | 同一支排程（步驟 `fetch_big5_data.py`） |
| 更新時間 | 週一至週五每天兩次：台股收盤後（台灣時間 14:30）、美股收盤後（台灣時間隔天 06:00） | 同左 | 同左 |
| 資料檔 | `data/stock_data.json` | `data/stock_data.json` ＋ `data/quotes.json` | `data/big5_market_data.json` |
| 抓取程式 | `fetch_stock_data.py` | `fetch_stock_data.py` ＋ `fetch_quotes_universe.py` | `fetch_big5_data.py` |

頁面打開時會讀取最新的資料檔，不需要手動按更新。

**「超過 4 天未更新」只是故障警報，不是更新頻率。** 平常不會出現；只有在更新流程出問題（例如 Yahoo 暫時故障、排程執行失敗）時才會顯示「⚠ 已 N 天未更新」，避免把舊價格誤當成今天的價格。門檻定在 4 天，是因為一般週末加上一天連假，最多就是 3–4 天沒有新收盤價，這屬於正常情況，不會觸發警報。三個頁面都有這個警報。

### 已知限制

- **資料新鮮度取決於 Yahoo Finance 自己的發布節奏，不是排程有沒有跑**：實測發現台股個股（如台積電、鴻海）通常比 TAIEX 指數或美股 ETF 更新得快；某週的資料有時要等 1–2 天才會出現在 Yahoo 的回應裡（查詢當下是 `NaN`），不是我們的 pipeline 壞掉。這個延遲通常在 1–2 天內就會自行解除（實測驗證過），`current_price` 已經用每日資料墊高新鮮度（見上），只有週線歷史圖表本身還是要等 Yahoo 補資料。
- 再平衡工具可自動報價的範圍是 `stock_data.json` + `quotes.json`（全部台股上市櫃、S&P 500、熱門美股 ETF/ADR）；範圍外的美股小型股需手動輸入價格，畫面會列出查不到的代號。
- 美股搜尋侷限在 `fetch_stock_data.py` 內建的 ticker map（目前 55 檔），沒有做到「輸入任意代號都能即時查」——如果需要，可以改用方案 A（Cloudflare Worker）擴充。

---

## 工具驗證（Verification）

四個原始檔案在複製進來之前先做過結構檢查，確認是否為「可直接搬遷」的自包含檔案：

### 📉 Stock Drawdown Explorer (`taiwan_stock_v4.html`)
- ✅ 完全自包含：股價資料以 `const RAW = {...}` 直接內嵌在 `<script>` 裡。
- ✅ 頁面載入時自動把所有內建股票換成 `data/stock_data.json` 的即時資料（不用手動按 Refresh），「Refresh current / Refresh all」在部署站上一樣能正確 fallback。
- ✅ 美股搜尋：chip 列下方新增搜尋框，即時比對美股代號/公司名稱，選取後動態加一個 chip 並載入真實歷史跌幅分析。
- ✅ chip 列加了左右 ‹ › 捲動按鈕（原本靠隱藏捲軸手動滑動，容易滑過去後不知道怎麼滑回來）。
- ✅ RANGE 篩選（3M/6M/1Y…）改成以資料本身最後一筆日期為基準往回算，而不是用瀏覽當下的真實時間——避免資料略舊時篩窄範圍會整個顯示空白。新增 1W / 1M 兩個更短的範圍選項。
- ✅ 已有 light/dark class 機制，已接到全站共用的主題切換鈕上。

### ⚖️ Rebalance Engine (`rebalance.html`)
- ✅ 完全自包含：只依賴外部 CDN（Chart.js + Google Fonts）。
- ✅ 「🔄 自動抓取即時股價」已接上 `data/stock_data.json`（見上方資料策略章節），不再只依賴不穩定的公開 CORS 代理。
- ✅ 新增淺色模式（含修正一處寫死深色、沒有跟著變數換色的頁首列背景）。

### 🏖️ Retirement Simulator (`retirement simulation.html`)
- ✅ 完全自包含：只依賴 Chart.js CDN，純本地試算。
- ✅ 新增淺色模式：這個工具是用 Tailwind CDN 工具類寫死深色（沒有集中的 CSS 變數），改成針對實際用到的深色工具類逐一覆寫，另外處理了 4 個用漸層做視覺效果的元素。

### 💰 Loan Investment Simulator (`fintech_loan_investment_tool.html`)
- ✅ 完全自包含：只依賴 Chart.js CDN，純本地試算。
- ⚠️ Service Worker 用 Blob URL 動態產生並註冊，不是外部 `sw.js` 檔案；部分瀏覽器可能靜默不支援，離線快取屬於錦上添花，不影響主功能。
- ✅ 新增淺色模式、常駐的「❓ 使用說明 Help」按鈕（直接跳到原本就有、但藏在 9 個分頁裡容易被忽略的 README/Changelog 分頁）、20 句中英雙語理財金句跑馬燈。

**四個工具都是可以直接複製進新專案、不需要修改內部邏輯的自包含檔案**，唯一的串接工作是把兩個工具裡「呼叫本機 `localhost` 代理」的按鈕改接方案 D 的 `data/stock_data.json`。

---

## 部署

- Repo/GitHub Pages 建立在 **SinLiongToo** 這個 GitHub 帳號下
- 上線網址：https://sinliongtoo.github.io/FINTECH_plan_check/
- 靜態站台（`index.html` + `tools/*`）由 GitHub Pages 直接發布
- 股價資料管線（`fetch_stock_data.py` + `.github/workflows/daily_stock_update.yml`）與站台在同一個 repo 內，排程自動更新、自動 commit

詳細分期實作步驟與每個修正的完整脈絡，見 [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md)。
