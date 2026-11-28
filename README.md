# SMC 跨市場行情面板

> 📘 中文說明書（2026-11-28 整理）｜狀態：🟡 7 月後沒更新
> 全部 29 個 repo 的總表與封存建議：[repo 地圖](https://github.com/jay0916746661/jimframe-site/blob/main/docs/repo地圖與封存建議.md)

## 這是什麼
用 Smart Money Concept 看盤的面板原型：美股、台股、加密幣同時掃描，TradingView 即時 K 線、SMC 標記（Liquidity、BOS、OB…）、白話解釋、派網部位。單檔 `smc-market-dashboard.html`。

## 怎麼用／怎麼改
瀏覽器直接開 HTML。持倉資料寫在檔案裡，要更新就改那一段。

## 要注意
TradingView 元件載不出來通常是網路或廣告阻擋器。**這是學習工具，不是投資建議。**

### 怎麼修（不用 Claude 也做得到）
1. 小改字：在 GitHub 網頁打開檔案 → 右上角鉛筆 ✏️ → 改完按 Commit changes。
2. 大改：用 Antigravity（Gemini）開這個 repo，第一句貼：「先讀 README.md，照裡面的說明改，改完給我分支名＋PR 連結，不要直接改 main。」
3. 改壞了：GitHub 網頁 → Commits → 找到改壞前那一版 → 點 `<>` 看舊檔，複製回來。**不要刪 repo、不要 force push。**

## 封存建議（只是建議，沒有動任何東西）
可封存（如果已改用派網／券商 App 看盤）。

---

## 原本的 README（保留原文）

# SMC Market Dashboard

一個用 Smart Money Concept 架構設計的跨市場行情追蹤面板原型。

## 內容

- 大行情總覽：美股、台股、加密市場同時掃描
- 市場清單：SPY、QQQ、NVDA、加權指數、台積電、電子期、BTC、ETH、SOL
- 即時行情：透過 TradingView 元件載入可縮放、可切週期的即時 K 線與 ticker tape
- SMC 線圖分析：依目前標的/劇本重畫 Liquidity、BOS/MSS、OB、Entry、SL、TP
- 白話解釋：線圖旁同步顯示劇本說明、不要做的情況與 SMC 名詞速查
- 派網部位：顯示目前持倉、權重、前五大集中度、分類配置與 24h 漲跌
- SMC 策略圖解：畫出趨勢延續做多、掃高反轉做空、盤整等待突破三種交易路徑
- 標的分析：加入使用者美股持倉與台股觀察池，點 watchlist、分析卡或持倉列可切換即時圖
- SMC 圖表標註：BOS、MSS、Liquidity Grab、Order Block、Premium / Discount
- 盤前檢查清單與 setup score
- 交易計畫與 session journal

## 使用

直接打開 `smc-market-dashboard.html` 即可使用。

即時圖表需要瀏覽器能連線到 TradingView 的外部元件。

派網部位目前是依使用者貼上的快照資料呈現；若要自動刷新持倉、成本與即時損益，需要另外串接派網 API。
