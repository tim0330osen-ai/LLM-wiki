# R 語言 LLM Wiki 操作日誌（Log）

> Append-only 時間軸紀錄。每筆條目以 `## [YYYY-MM-DD] <operation> | <title>` 開頭，便於檢索近期變更。

## [2026-11-29] init | 初始化 R 語言 LLM Wiki 知識庫
- **操作說明**：依使用者確認之目標與規範建立 `AGENTS.md` 並初始化 `wiki/` 與 `raw/` 目錄骨架（保留既有 `asset/` 未動）。
- **新增檔案**：`AGENTS.md`、`wiki/index.md`、`wiki/log.md`
- **建立目錄**：`raw/`、`wiki/sources/`、`wiki/concepts/`、`wiki/packages/`、`wiki/recipes/`、`wiki/comparisons/`、`wiki/syntheses/`、`wiki/figures/`

## [2026-11-30] ingest | 完整匯入 raw/ 五份 R 語言教材並產生驗證圖表與學習地圖
- **操作說明**：完整讀取 `raw/` 下五份 PDF（A02, A03, A04, B02, E03），建立來源摘要、核心概念、套件總覽、比較表、實戰食譜與「學習 R 語言」整合學習路徑；並使用本機 R 4.5.1 實測機率模擬／向量化效能及生成圖表至 `wiki/figures/`。
- **新增頁面**：
  - `wiki/sources/a02-hmwu-r-object.md`、`a03-hmwu-r-data-io.md`、`a04-hmwu-r-programming.md`、`b02-hmwu-r-prob-distribution.md`、`e03-hmwu-ggplot2.md`
  - `wiki/concepts/r-objects-and-types.md`、`r-control-flow-and-functions.md`、`probability-distributions-and-clt.md`、`grammar-of-graphics.md`
  - `wiki/packages/base-r-io-and-apply.md`、`ggplot2.md`
  - `wiki/recipes/r-data-io-and-encoding.md`、`r-probability-simulation-and-qq.md`、`ggplot2-visualization-recipes.md`
  - `wiki/comparisons/r-subsetting-and-apply-family.md`、`r-legacy-vs-modern.md`
  - `wiki/syntheses/learning-r-roadmap.md`
- **新增圖表**：`wiki/figures/normal-distributions-demo.png`、`wiki/figures/clt-unif-demo.png`
- **更新頁面**：`wiki/index.md`、`wiki/log.md`

## [2026-11-30] query | 依據 Wiki 內容產製「學習 R 語言」簡報室投影片
- **操作說明**：彙整 `wiki/` 全部五個模組內容與 R 4.5.1 實測圖表，產製獨立互動式 16:9 HTML 簡報檔。
- **產出檔案**：`slides/learning-r.html`（共 18 頁投影片，內含章節快速跳轉、縮圖總覽、明暗主題切換、全螢幕與程式碼一鍵複製）

## [2026-11-30] query | 依 Graph 流程（Outline → Storyboard → HTML）重製「學習 R 語言」簡報
- **操作說明**：依使用者確認之 Graph Blueprint v1 執行三階段產製與兩道人工關卡（Gate 2b 大綱確認、Gate 3b 逐頁內容確認），補齊 `qqplot-shapes-demo.png` 並通過 Gate 3a 密度檢查與 Gate 4 HTML 檢驗。
- **新增檔案**：
  - `slides/learning-r/outline.md`
  - `slides/learning-r/storyboard.md`
  - `slides/learning-r/learning-r.html`（21 頁 16:9 簡報室投影片）
  - `wiki/figures/qqplot-shapes-demo.png`
- **更新頁面**：`wiki/recipes/r-probability-simulation-and-qq.md`、`wiki/log.md`
