---
title: "ggplot2 套件總覽與生態系"
category: package
packages: [ggplot2, ggrepel, gridExtra, ggthemes, RColorBrewer, scales]
tags: [ggplot2, visualization, geoms, themes, colors, extensions]
sources: ["raw/E03-hmwu_R-ggplot2.pdf"]
updated: 2026-11-30
---

# ggplot2 套件總覽與生態系

`ggplot2` 是 R 生態系中最核心的統計視覺化套件（屬於 `tidyverse` 核心成員），透過統一的圖層語法取代傳統散落的 Base Graphics 指令，便於繪製出版級多變量統計圖表。

## 1. 依變量數量選擇幾何物件（Geoms 速查）

| 資料型態 | 常用 Geom / Stat | 說明 |
| :--- | :--- | :--- |
| **單變量・連續** | `geom_histogram()`, `geom_density()`, `geom_freqpoly()`, `geom_dotplot()`, `stat_qq()`, `stat_ecdf()` | 觀察分布形狀、偏態與常態性 |
| **單變量・離散** | `geom_bar()` | 自動計數類別頻率（`stat = "count"`） |
| **雙變量・連續 × 連續** | `geom_point()`, `geom_jitter()`, `geom_smooth()`, `geom_line()`, `geom_quantile()`, `geom_rug()` | 散佈圖、趨勢線、時間序列 |
| **雙變量・離散 × 連續** | `geom_col()`, `geom_boxplot()`, `geom_violin()`, `geom_dotplot(binaxis = "y")` | 群組平均比較與分布比較 |
| **雙變量・二維密度 / 誤差** | `geom_bin2d()`, `geom_hex()`, `geom_density2d()`, `geom_errorbar()`, `geom_pointrange()` | 高密度散佈與信賴區間 |
| **三變量・網格 / 等高線** | `geom_raster()`, `geom_tile()`, `geom_contour()` | 熱圖（Heatmap）與地形等高線 |
| **輔助圖形與參考線** | `geom_hline()`, `geom_vline()`, `geom_abline()`, `geom_segment()`, `annotate()` | 平均線、迴歸線、箭頭與文字標註 |

---

## 2. 顏色、主題與多圖排版

### 配色 Scale
- **離散型**：`scale_color_manual()` / `scale_fill_manual()`、`scale_*_brewer(palette = "Set2")`（搭配 `RColorBrewer::display.brewer.all()`）、`scale_*_hue()`、`scale_*_grey()`。
- **連續型**：`scale_*_gradient(low, high)`（漸層）、`scale_*_gradient2(midpoint, low, mid, high)`（雙向發散）、`scale_*_gradientn()`。

### 佈景主題（Themes）
- 內建常用：`theme_gray()`（預設灰底）、`theme_bw()`、`theme_minimal()`、`theme_classic()`（白底無格線，常用於論文）、`theme_void()`（圓餅圖常用）。
- 細部控制：`theme(legend.position = "bottom" | "none", axis.text.x = element_text(angle = 45), plot.title = element_text(...))`。

### 常用延伸套件（Extensions）
- **`ggrepel`**：`geom_text_repel()` 與 `geom_label_repel()` 自動推開重疊的資料點文字標籤。
- **`gridExtra`**（或現代推薦 **`patchwork`**）：`grid.arrange()` / `marrangeGrob()` 將多張 `ggplot` 物件排成網格。
- **`ggthemes`**：提供 `theme_economist()`、`theme_tufte()`、`theme_wsj()` 等雜誌風格主題。
- **`scales`**：格式化座標軸標籤，如 `scales::label_percent()`、`scales::label_dollar()`、`scales::label_scientific()`。
- **其他生態系**：`gganimate`（動態圖）、`esquisse`（拖拉式互動介面）、`ggstatsplot`（內建統計檢定結果的圖表）。

## 3. 新舊版本語法重點提醒
- 線條寬度改用 `linewidth = ...`（取代舊寫法 `size = ...`）。
- 取用統計層計算變數改用 `after_stat(density)`（取代 `..density..`）。
- 數值長條圖直接用 `geom_col()`（取代 `geom_bar(stat = "identity")`）。
- 詳見：[舊版與現代 R 寫法對照](../comparisons/r-legacy-vs-modern.md)。

## 來源與實作
- 來源：[E03 R 資料視覺化：ggplot2 統計繪圖套件](../sources/e03-hmwu-ggplot2.md)
- 概念：[圖形文法（Grammar of Graphics）](../concepts/grammar-of-graphics.md)
- 食譜：[ggplot2 常用統計圖表食譜](../recipes/ggplot2-visualization-recipes.md)
