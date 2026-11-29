---
title: "學習 R 語言完整學習路徑（Synthesis）"
category: synthesis
packages: [base, stats, utils, readr, readxl, dplyr, tidyr, ggplot2]
tags: [roadmap, learning-r, synthesis, overview]
sources: ["raw/A02-hmwu_R-Object.pdf", "raw/A03-hmwu_R-DataIn&Out.pdf", "raw/A04-hmwu_R-Programming.pdf", "raw/B02-hmwu_R-ProbDistribution.pdf", "raw/E03-hmwu_R-ggplot2.pdf"]
updated: 2026-11-30
---

# 學習 R 語言完整學習路徑（Synthesis）

本頁整合目前知識庫內所有五份核心教材（A02、A03、A04、B02、E03），建立一條從「認識物件」到「統計模擬與出版級視覺化」的結構化學習地圖，也是製作「學習 R 語言」簡報的內容骨幹。

## 五階段學習路線圖

### 第一階段：理解 R 的物件世界（Foundation — A02）
- 掌握賦值習慣（`<-`）、大小寫敏感性與工作空間管理（`ls()`, `rm()`, `str()`）。
- 分清六大結構：**Vector**（同質一維）→ **Factor**（類別標籤）→ **Matrix / Array**（同質多維）→ **List**（異質萬用容器）→ **Data Frame**（表格核心）。
- 避開兩大初學陷阱：`[` vs `[[` vs `$` 的回傳型別差異（[索引與 Apply 對照](../comparisons/r-subsetting-and-apply-family.md)），以及 `NA` / `NaN` / `Inf` / `NULL` 與 Factor 轉數值的地雷（[R 物件與型別系統](../concepts/r-objects-and-types.md)）。

### 第二階段：資料進出與中文編碼防雷（Data I/O — A03）
- 建立 **RStudio Project** 工作流，以相對路徑管理專案，避免中文資料夾路徑。
- 依資料特性選工具：純文字與大矩陣（`read.table()`, `scan()`）、高速快取（`save(..., compress = FALSE)`）、現代介面（`readr`、`readxl`、`jsonlite`、`haven`、`DBI`）。
- 解決 Windows 常見 Big5 / UTF-8 亂碼：`Encoding()`、`iconv()`、`enc2utf8()`、`Sys.setlocale("LC_ALL", "cht")`（[資料讀寫與編碼食譜](../recipes/r-data-io-and-encoding.md)）。

### 第三階段：程式設計、向量化與風格指引（Programming — A04）
- 流程控制：`if / else` 語法結構與 `ifelse()` 向量化條件、`switch()`、迴圈控制 `next` / `break`。
- 函式設計：預設引數、早退 `return()`、`list()` 多值回傳、作用域與 `...`、`do.call()`。
- **R 的思考轉折**：盡量用**向量化**與 **Apply 家族**（`apply`、`lapply`、`sapply`、`tapply`、`replicate`）取代巢狀 `for` 迴圈；並遵循 **Tidyverse Style Guide** 寫出乾淨可讀的程式（[流程控制、函式與風格](../concepts/r-control-flow-and-functions.md)）。

### 第四階段：統計分佈、QQ-plot 與模擬思維（Statistics & Simulation — B02）
- 記住 `d / p / q / r` 四大家族前綴（密度、累積機率、分位數、亂數抽樣），統一操作所有統計分佈。
- 使用 `qqnorm()` + `qqline()` 透過圖形診斷常態性與偏態／尾重特徵。
- 用 `replicate()` 結合統計圖表親自驗證**中央極限定理（CLT）**與蒙地卡羅機率模擬（[機率分佈與 CLT 概念](../concepts/probability-distributions-and-clt.md)｜[實戰食譜](../recipes/r-probability-simulation-and-qq.md)）。

### 第五階段：圖形文法與 `ggplot2` 視覺化（Visualization — E03）
- 以 `Plot = data + aesthetics + geometry` 思維層層疊加 `stat`、`scale`、`coord`、`facet`、`theme`。
- 熟悉單雙三變量圖表選擇，區分 `coord_cartesian()`（縮放不裁切）與 `xlim()`（裁切資料）。
- 與時俱進：採用 `after_stat()`、`linewidth`、`geom_col()`、`pivot_longer()` 等現代寫法取代教材中的舊版指令（[舊版與現代 R 寫法對照](../comparisons/r-legacy-vs-modern.md)｜[ggplot2 食譜](../recipes/ggplot2-visualization-recipes.md)）。

---

## 知識庫對應頁面總覽
- 概念：[R 物件與型別系統](../concepts/r-objects-and-types.md)｜[流程控制與函式](../concepts/r-control-flow-and-functions.md)｜[機率分佈與 CLT](../concepts/probability-distributions-and-clt.md)｜[圖形文法](../concepts/grammar-of-graphics.md)
- 套件：[Base R I/O 與 Apply](../packages/base-r-io-and-apply.md)｜[ggplot2](../packages/ggplot2.md)
- 比較：[索引與 Apply 對照](../comparisons/r-subsetting-and-apply-family.md)｜[舊版與現代 R 寫法對照](../comparisons/r-legacy-vs-modern.md)
- 食譜：[資料讀寫與編碼](../recipes/r-data-io-and-encoding.md)｜[機率模擬與 QQ-plot](../recipes/r-probability-simulation-and-qq.md)｜[ggplot2 圖表食譜](../recipes/ggplot2-visualization-recipes.md)
