# J.A.R.V.I.S. iPhone Starter

這是一個可安裝到 iPhone 主畫面的 PWA 介面原型。

## 目前已經能做什麼
- iPhone 直式科技 HUD 介面與動畫核心
- 即時日期、時間與網路連線狀態
- 對話視窗與快捷指令
- 裝置語音朗讀（若 Safari 支援）
- 離線快取（首次以 HTTPS 開啟後）

## 目前還沒連接的功能
- 真正的 AI 模型：目前是 DEMO MODE
- 即時天氣
- iOS 捷徑／系統控制
- 穩定的網頁語音辨識：iPhone Safari 的 SpeechRecognition 支援有限；可以先使用 iOS 鍵盤上的語音輸入。

## 如何安裝到 iPhone
1. 將整個資料夾部署到支援 HTTPS 的網站空間。
2. 用 iPhone 的 Safari 開啟部署後的網址。
3. 點「分享」→「加入主畫面」。
4. 開啟「以網頁 App 方式開啟」（若有顯示），再點「加入」。

## 安全提醒
真正的 AI 連線需要伺服器端 API。不要把任何 AI API key 放進 `index.html`、公開 GitHub repository 或瀏覽器程式碼。API key 應只放在伺服器環境變數中。

## 下一階段
可以新增安全的 `/api/chat` 後端，讓前端送出 `messages` 並接收 `{ "reply": "..." }`。目前前端已預留這個路徑；如果後端不存在，就會自動回到示範模式。
