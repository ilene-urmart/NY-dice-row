# 🎲 馬上成為蛋白富翁 (UrMart 新春骰子遊戲)

一個專為 UrMart 設計的新春主題互動骰子遊戲，結合骰子擲骰、機會卡與命運卡，打造流暢的節慶遊戲體驗。

## ✨ 功能特色

- **🎲 雙骰子互動** - 骰子 A 顯示數字（1-6），骰子 B 顯示運動項目與次數，點擊即可擲骰
- **🃏 機會卡與命運卡** - 抽卡翻牌動畫，隨機顯示遊戲事件與命運事件
- **📱 響應式設計** - 針對桌面、平板、手機優化，支援 iOS/Safari 裝置
- **🎨 流暢動畫** - 使用 Framer Motion 與 Swiper 打造流暢的過場與輪播效果
- **🔊 音效支援** - 骰子擲骰音效，自動處理行動裝置音訊解鎖
- **📖 引導流程** - 首次進入顯示介紹彈窗，關鍵圖片預載入確保流暢體驗

## 🚀 快速開始

### 環境需求

- Node.js 18+
- npm

### 安裝與執行

```bash
# 安裝依賴
npm install

# 啟動開發伺服器（預設 http://localhost:3000）
npm run dev

# 建置靜態檔案（輸出至 out/ 目錄）
npm run build

# 本地預覽建置結果
npm run start
```

## 🌐 部署

專案已配置 **GitHub Actions** 自動部署至 GitHub Pages：

- 推送或合併 PR 至 `main` 分支時自動觸發
- 建置完成後將 `out/` 目錄部署至 GitHub Pages
- 部署完成後網站將在 `https://<你的用戶名>.github.io/<倉庫名稱>/` 上線

### 手動部署步驟

1. 將程式碼推送至 GitHub
2. 進入倉庫 **Settings** → **Pages**
3. 選擇 **GitHub Actions** 作為來源
4. 推送至 `main` 分支後，工作流程會自動執行部署

## 📁 專案結構

```
├── app/
│   ├── page.tsx          # 主遊戲頁面（骰子、卡片、彈窗、遊戲流程）
│   ├── layout.tsx        # 根佈局、metadata、Geist 字體
│   └── globals.css       # 全域樣式（骰子、卡片、動畫、響應式）
├── public/
│   ├── audio/
│   │   ├── dice.mp3      # 骰子擲骰音效
│   │   └── README.md     # 音訊使用說明
│   └── (圖片資源)         # title.png、01-*.png、02-*.png 等
├── .github/workflows/
│   └── deploy.yml        # GitHub Pages 自動部署工作流程
├── next.config.mjs       # Next.js 設定（靜態匯出、assetPrefix）
├── tailwind.config.js    # Tailwind CSS 設定
├── postcss.config.mjs    # PostCSS 設定
├── tsconfig.json         # TypeScript 設定
└── package.json          # 依賴與腳本
```

## 🛠️ 技術棧

| 類別 | 技術 |
|------|------|
| **框架** | Next.js 16、React 18 |
| **語言** | TypeScript |
| **樣式** | Tailwind CSS 4、tailwindcss-animate |
| **動畫** | Framer Motion、Swiper |
| **字體** | Geist |
| **部署** | 靜態匯出（`output: "export"`）、GitHub Pages |

## 📝 遊戲說明

1. **擲骰子** - 點擊骰子開始，骰子 A 顯示數字，骰子 B 顯示運動項目與次數
2. **抽卡片** - 點擊機會卡或命運卡，翻牌後顯示隨機事件
3. **查看結果** - 擲骰與抽卡結果會顯示在彈窗中

## 🔧 自訂與開發

可透過以下檔案調整遊戲內容與樣式：

- `app/page.tsx` - 遊戲邏輯、卡片內容、骰子選項
- `app/globals.css` - 樣式、動畫、響應式斷點
- `next.config.mjs` - 部署路徑（如 `basePath`）、靜態匯出設定
- `public/` - 圖片、音效等靜態資源

## 📄 授權

MIT License
