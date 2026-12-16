# 管理學 CH1＋CH9 刷題工具

依 CH1+9.docx 題庫製作的單頁選擇題練習工具，共 28 題（CH1 12 題、CH9 16 題）。

## 功能

- 全部題目或單章節練習
- 順序／隨機出題
- A–D 即時批改與正確答案
- 作答進度、成績統計與錯題複習
- 錯題重刷與裝置最佳成績紀錄
- 響應式版面，支援手機與電腦

## 使用方式

這是純 HTML、CSS、JavaScript 單頁工具，不需安裝套件或架設伺服器。直接開啟 `index.html`，或透過 GitHub Pages 使用。

## 啟用 GitHub Pages

1. 開啟專案的 **Settings → Pages**。
2. 在 **Build and deployment** 選擇 **Deploy from a branch**。
3. Branch 選擇 **main**，資料夾選擇 **/(root)**，按 **Save**。
4. 部署完成後，網址為 `https://6f2ch574rd-hash.github.io/management-quiz/`。

## 修改題庫

題目集中在 `index.html` 內的 `QUESTIONS` 陣列。每題包含章節、題號、題幹、四個選項與答案。
