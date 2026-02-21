# SpeakMate AI 英語陪練

AI 驅動的多場景英語口語練習 PWA 應用。

## ✨ 功能特色

- 🎯 **12 個情境場景** — 從日常寒暄到商務會議、面試模擬
- 🤖 **AI 對話夥伴** — 接入豆包大模型，即時對話與糾正
- 🗣️ **語音輸入** — 瀏覽器語音識別，練習真正的口說
- 🔊 **語音播放** — 支援瀏覽器 TTS 和火山引擎語音合成
- 📊 **即時評分** — 語法、詞彙、流暢度三維評測
- 💡 **快速回覆** — AI 提供 2-3 個建議回覆選項
- 🌐 **中文翻譯** — 每句可即時查看中文翻譯
- 📖 **單字本** — 選取單字一鍵收藏並查詞義
- 📌 **句子收藏** — 收藏好句方便複習
- 📈 **進度追蹤** — 分數趨勢圖、成就徽章、練習記錄
- 📱 **PWA** — 安裝到手機桌面，離線可用

## 🚀 部署方式

### Cloudflare Pages（推薦）

1. Fork 本倉庫到你的 GitHub
2. 登入 [Cloudflare Pages](https://pages.cloudflare.com)
3. 點擊 **Create a project** → **Connect to Git**
4. 選擇你的 repo
5. Build 設定：
   - **Framework preset**: `None`
   - **Build command**: 留空
   - **Build output directory**: `/`
6. 點擊 **Save and Deploy**
7. 完成！你會獲得 `https://xxx.pages.dev` 網址

### 使用設定

部署後打開網站，點右上角 ⚙ 設定：

1. **豆包 API Key** — 在 [火山引擎 ARK](https://console.volcengine.com/ark) 取得
2. **模型 Endpoint** — 建立豆包推理端點取得
3. **TTS App ID / Token**（選填）— 在 [火山引擎語音技術](https://console.volcengine.com/speech/app) 取得

不設定 API Key 也能使用 Demo 模式體驗。

## 📁 檔案結構

```
speakmate/
├── index.html      # 主程式（單一 HTML）
├── manifest.json   # PWA 設定
├── sw.js          # Service Worker 離線快取
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## 🌏 中國使用建議

- 推薦使用 **Edge 瀏覽器**（語音識別走微軟伺服器，不被封鎖）
- Chrome 的語音識別在中國無法使用（需 Google 伺服器）
- 瀏覽器 TTS 在 Edge 上音質較好

## 📄 License

MIT
