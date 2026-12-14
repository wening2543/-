# 泡泡瑪特 AI 策略分析（Gemini + 網站內建資料庫）

一個靜態網站：資料放在網站自己的 `data/` 資料夾，分析時網頁讀取這些資料，連同每個步驟的分析要求一起送給 Gemini。
API Key 由使用者在網頁上輸入，換 Key 不影響資料，所有人看到的資料都一樣。

## 檔案結構
```
index.html            網頁本體
data/manifest.json    資料清單（哪些檔案、用在哪些步驟）
data/*.txt / *.csv    參考資料
data/資料放置說明.md   資料格式與命名規則
```

## 使用方式
1. 資料可以直接在網頁上管理（見下方「在網頁上管理資料」），也可以手動把檔案放進 `data/` 並更新 `data/manifest.json`（寫法見 `data/資料放置說明.md`）。
2. 發布或在本機啟動（見下方）。
3. 開啟網頁 → **API 設定** 貼上 Gemini API Key（https://aistudio.google.com/apikey）→ 儲存。
4. **資料庫** 分頁確認資料都有讀到、步驟對應正確。
5. **策略分析** 分頁勾選步驟後執行。

## 發布到 GitHub Pages（建議）
1. 建立 GitHub repo，上傳 `index.html` 與 `data/` 資料夾。
2. Repo → Settings → Pages → Source 選 `main` branch、根目錄 → Save。
3. 幾分鐘後網址會是 `https://<帳號>.github.io/<repo名稱>/`。
4. 之後要更新資料，只要在 repo 的 `data/` 新增或修改檔案、更新 manifest.json 即可。

**注意：公開 repo 和 GitHub Pages 上的資料任何人都能下載。** 付費年報、內部資料請確認可以公開。

## 在網頁上管理資料
1. 建立 GitHub 權杖：GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token，Repository access 只選這個 repo，Permissions 的 **Contents** 設為 **Read and write**。
2. 網頁「API 設定」→ GitHub 設定：填 repo（例：myname/popmart-ai，放在 GitHub Pages 上會自動帶入）、分支、權杖 → 儲存 → 測試權限。
3. 「資料庫」分頁：新增檔案、勾選每份資料用在哪些步驟、移除不要的資料。
4. 按「儲存到 GitHub」，網頁會上傳檔案並更新 manifest.json，GitHub Pages 約 1–2 分鐘後更新。

權杖只存在你這台電腦的瀏覽器，只有要改資料的人需要設定；只使用分析功能的人不需要權杖。

## 本機測試
直接雙擊 `index.html` 時，瀏覽器不允許網頁自動讀取 data 資料夾，有兩種方式：
- 在「資料庫」分頁選擇 data 資料夾（最簡單，只在這次開啟有效）。
- 或在這個資料夾開終端機執行 `python -m http.server 8000`，再開 http://localhost:8000 。

## 七步驟分析流程
1. 現狀與概述：中、美財務報表 3 年期
2. 公司內部價值分析：價值鏈、VRIO、競爭優勢四大基石、產品生命週期
3. 國內及海外市場環境分析：CR、HHI、鑽石模型、PESTEL
4. 中美競爭者分析：VRIO、價值曲線
5. 判斷公司問題：公司本身、美國、中國
6. 選定市場並解決問題：IR 方格、BCG、安索夫矩陣
7. 公司轉型及長期建議、未來市場預測：短中長期策略

- 每個步驟只送「標記給這個步驟」和「共用」的資料。
- 資料超過設定上限（預設每步 15 萬字，可在 API 設定調整）時，網頁會把資料切段，依該步驟關鍵字挑最相關的段落送出，並標示「節錄」。每份資料的開頭段落（來源、年份）一定會保留。
- 前面步驟的結果會帶入後面步驟（可關閉）；每步可單獨重跑；報告可下載 .md。
- 結果下方會列出這一步送了哪些資料、哪些在回答中被引用。

## 嚴格模式
開啟時會要求 Gemini 只能用送出的參考資料，找不到就寫「資料庫中沒有相關資料」並列出要補的資料。這是用指示約束，無法 100% 保證，可從引用標記檢查。

## 費用
每次分析會把資料一起送出，資料越多越耗額度。免費方案有每分鐘 token 上限，如果出現「超過使用額度」，請降低每步資料上限或稍等再跑。
