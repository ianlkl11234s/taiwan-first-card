# 我先是台灣人｜社群圖卡產生器

**在瀏覽器裡做社群圖卡，文字和照片都不會離開你的裝置。**

這個網站是為 2026 年 11 月 28 日投票日做的。輸入你的身分，就會產生「成為＿＿前，我先是台灣人」的圖卡。
免費，不必註冊。

### [▶ 做一張圖卡](https://taiwan-first-card.pages.dev/)

網站以手機操作為主。

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/taiwan-first-card/issues)

[![圖卡編輯畫面，右邊是預覽](docs/images/editor.jpg)](https://taiwan-first-card.pages.dev/)

## 你可以做什麼

- **寫字**：用現成的標語，或自己輸入。
- **設計**：有四種版型和七組配色，也可以自訂顏色。
- **裝飾**：加上照片和貼紙。
- **存圖**：匯出 PNG，可選正方形、直式貼文、限時動態或橫向圖卡。

## 你的隱私

- 網站沒有伺服器程式和資料庫，也不追蹤訪客。
- 文字和照片只留在你的瀏覽器裡，重新整理就會消失。
- **字型來自 Google Fonts。** Google 可以得知你的 IP 位址，以及載入了哪些字元組。
- 網站主機 Cloudflare 可能保留基本的存取紀錄，裡面不含你寫的內容。

## 值得參考的部分

如果你也想做類似的東西，這幾個地方花了最多功夫：

- [中文斷行](src/core/layout.ts)：不拆開詞語，也避免最後一行只剩一個字
- [共用的繪圖流程](src/core/render.ts)：預覽和匯出的圖片用同一套畫法
- [在手機上存圖](src/core/export.ts)：包括 Instagram、LINE 和 Threads 的內建瀏覽器

## 在自己的電腦執行

你需要 [Node.js](https://nodejs.org) 22，不需要任何金鑰。

```bash
git clone --depth 1 https://github.com/ianlkl11234s/taiwan-first-card.git
cd taiwan-first-card
npm ci
npm run dev
```

使用 React、TypeScript、Vite 和 Canvas 製作。程式結構、測試和部署方式，請看[技術文件](docs/TECHNICAL.md)。

## 授權

這個 repo 目前還沒有授權條款。你可以閱讀程式碼；如果想拿去使用，請[先詢問](https://github.com/ianlkl11234s/taiwan-first-card/issues)。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
