# AI 行銷策略產生器（Gemini + 限定檔案庫）

一個單一 HTML 網頁：輸入品牌與行銷資料，由 Google Gemini 只參考你上傳到「檔案庫」的文件，產出行銷策略。

## 怎麼開始
1. 直接用 Chrome / Edge 打開 `index.html`（雙擊即可，不需要安裝任何東西）。
   - 若之後要放到網站上，把 `index.html` 上傳到任何靜態網站空間（GitHub Pages、Netlify 等）即可。
2. 到 **API 設定** 分頁貼上 Gemini API Key（從 https://aistudio.google.com/apikey 取得），按「測試連線」再按「儲存設定」。
3. 到 **檔案庫** 分頁建立一個檔案庫，上傳參考資料（PDF、Word、Excel、PowerPoint、TXT、CSV…）。等文件狀態變成「可使用」。
4. 回到 **產生策略** 分頁填資料，按「產生行銷策略」。

## API Key 不寫死
- Key 只存在使用者自己的瀏覽器（可選「記在這台電腦」或「只在此分頁」），程式碼內沒有任何 Key。
- 換 Key：到「API 設定」貼上新的、按儲存；或按「清除 Key」。
- 注意：這是純前端網頁，Key 會從使用者瀏覽器直接送到 Google。若要開放給外部客戶使用、又不想讓他們看到 Key，需要改成後端代理版本。

## 「限制檔案庫」是怎麼做到的
- 使用 Gemini 官方的 **File Search**（RAG）功能：文件上傳到你 Google 帳號下的 File Search Store，Gemini 回答時只從「使用中」的檔案庫搜尋。
- 嚴格模式（預設開啟）會要求模型：事實、數據、案例只能來自檔案庫，找不到就明說「檔案庫中沒有相關資料」，並在結果下方列出引用來源。若這次沒引用到任何文件，頁面會顯示警告。
- 這是靠指示＋引用檢查來約束，無法 100% 保證模型完全不用自身知識，但可從「參考來源」檢查每次的依據。

## 模型
預設 `gemini-3.8-flash`；可在設定改成 `gemini-4-argon`、`gemini-3.6-flash`、`gemini-3.5-flash-lite` 或自訂代碼（依 2026 年 12 月 Google 官方文件）。

## 費用與限制
- File Search 免費方案檔案庫總容量 1 GB，單檔 100 MB。建立索引時會依 embedding 收費，查詢時依模型 token 收費，詳見 Google 官方價目。
- 歷史紀錄（最近 10 筆）只存在瀏覽器。
