---
title: "E03 來源摘要：R 資料視覺化——ggplot2 統計繪圖套件"
category: source
packages: [ggplot2, gridExtra, ggrepel, ggthemes, RColorBrewer, scales, tidyr]
tags: [ggplot2, visualization, grammar-of-graphics, facets, themes]
sources: ["raw/E03-hmwu_R-ggplot2.pdf"]
updated: 2026-11-30
---

# E03 來源摘要：R 資料視覺化——ggplot2 統計繪圖套件

- **原始檔案**：`raw/E03-hmwu_R-ggplot2.pdf`（共 77 頁）
- **作者**：吳漢銘（國立政治大學 統計學系）
- **核心主題**：以 Grammar of Graphics 為基礎的 `ggplot2` 繪圖語法、統計圖形實作、配色主題、分面排版與圖表輸出。

## 章節脈絡
1. **Grammar of Graphics 核心架構（p.2–9, 69–77）**：`Plot = data + aesthetics + geometry`，並結合 `stat_*`、`scale_*`、`coord_*`、`facet_*`、`theme_*`、`labs()`；附 RStudio Cheat Sheet 速查與延伸套件（`gganimate`、`ggthemes`、`esquisse`、`ggstatsplot`）。
2. **分布與統計摘要圖（p.11–28, 55–56）**：Index plot、`geom_boxplot()`（`notch`、`coord_flip`）、`geom_violin()`、`geom_dotplot()`、`stat_summary()`、`geom_histogram()`、`geom_density()`、`stat_qq()`、`stat_ecdf()`。
3. **類別、時間與關係圖（p.29–48, 53–54, 57）**：`geom_bar()` vs `geom_bar(stat = "identity")`、`position = "dodge"`、堆疊標籤、`geom_line()` + `scale_x_date()`、`geom_point()`、`geom_hline()`/`geom_vline()`/`geom_abline()`/`geom_segment()`、`coord_polar("y")` 圓餅圖、`geom_raster()` 熱圖。
4. **進階控制與多圖排版（p.23–25, 42–52, 58–68）**：`coord_fixed()`、`coord_cartesian()` 不裁切縮放 vs `xlim()`、`scale_color_brewer()` / `scale_color_gradient2()`、`theme_*()`、`ggrepel::geom_text_repel()`、`facet_grid()`、`gridExtra::grid.arrange()`、`sec_axis()` 雙 Y 軸、`ggsave()`。

## 舊版寫法提醒（於 Wiki 中已補註現代寫法）
- `..density..` → `after_stat(density)`（ggplot2 3.4.0+）
- 線寬 `size = ...` → `linewidth = ...`（ggplot2 3.4.0+）
- `qplot()` → 已過時，統一用 `ggplot()`
- `plyr::ddply()`、`reshape2::melt()`、`tidyr::gather()` → 改用 `dplyr` 與 `tidyr::pivot_longer()`
- `geom_bar(stat = "identity")` → 可直接用 `geom_col()`

## 延伸閱讀
- [圖形文法（Grammar of Graphics）](../concepts/grammar-of-graphics.md)
- [ggplot2 套件總覽與生態系](../packages/ggplot2.md)
- [ggplot2 常用統計圖表食譜](../recipes/ggplot2-visualization-recipes.md)
- [舊版與現代 R 寫法對照](../comparisons/r-legacy-vs-modern.md)
