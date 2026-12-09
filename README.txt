# 今天穿什麼｜台南智慧穿搭提醒

## App 功能
- 台南天氣即時資訊：氣溫、體感、降雨機率、風速、最高最低溫。
- 依體感溫度、降雨、風勢與早晚溫差提供休閒日常穿搭建議。
- iPhone PWA，可加入主畫面。
- 每日約 07:00 推播：使用 GitHub Actions 排程 + Web Push。排程可能因 GitHub 負載晚幾分鐘，不保證秒級準時。

## 1. 部署到 GitHub Pages
1. 解壓縮 ZIP。
2. 將 `Outfit-remind-main` 資料夾內的**所有內容**上傳到 GitHub 專案 `jordan19880226-wq/Outfit-remind` 的 `main` 分支根目錄（包含 `.github` 隱藏資料夾）。
3. GitHub 專案 Settings → Pages，確認部署來源為 `Deploy from a branch`、`main`、`/(root)`。
4. 等待 Pages 部署完成，網址： https://jordan19880226-wq.github.io/Outfit-remind/

## 2. 建立 VAPID 金鑰（只需一次）
部署後用 Safari 開啟 `https://jordan19880226-wq.github.io/Outfit-remind/vapid-key-generator.html`，按「產生金鑰」。頁面會在你的瀏覽器本機產生 Public Key 與 Private Key。
- 將 Public Key 貼到 `config.js` 的 `OUTFIT_VAPID_PUBLIC_KEY`，再把更新後檔案上傳 GitHub。
- Private Key 只貼到 GitHub Secret `VAPID_PRIVATE_KEY`，不要放進程式碼或公開檔案。

## 3. 設定 GitHub Actions Secrets
GitHub 專案 → Settings → Secrets and variables → Actions → New repository secret，新增：
- `VAPID_PUBLIC_KEY`：同一組 VAPID Public Key
- `VAPID_PRIVATE_KEY`：同一組 VAPID Private Key（機密）
- `VAPID_SUBJECT`：例如 `mailto:your-email@example.com`（換成你自己的聯絡信箱）
- `PUSH_SUBSCRIPTION`：稍後從 iPhone App 複製的訂閱 JSON（機密）

## 4. 在 iPhone 啟用推播
1. 用 Safari 開啟 https://jordan19880226-wq.github.io/Outfit-remind/
2. 分享 → 加入主畫面。
3. 從 iPhone 主畫面圖示開啟 App（不要只留在 Safari 分頁）。
4. 點「啟用每日 07:00 通知」並允許通知。
5. 點「複製推播訂閱資料」，將複製內容貼到 GitHub Secret `PUSH_SUBSCRIPTION`。
6. GitHub → Actions → Daily Tainan outfit push → Run workflow，可手動測試。

## 注意
- iPhone 網頁推播通常要求 iOS 16.4 或更新版本，且必須從加入主畫面的 Web App 內由使用者點擊按鈕授權。
- GitHub Actions 每天依 UTC 23:00 排程（台灣時間 07:00）；GitHub 排程可能延遲數分鐘。
- `PUSH_SUBSCRIPTION` 綁定目前這台 iPhone；若重新訂閱或換手機，需更新該 Secret。
- 不要把 Private Key 或 PUSH_SUBSCRIPTION 放在公開 GitHub 檔案。
