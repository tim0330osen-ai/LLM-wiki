---
title: "ggplot2 常用統計圖表食譜"
category: recipe
packages: [ggplot2, dplyr, tidyr, ggrepel, scales]
tags: [ggplot2, boxplot, histogram, density, scatterplot, barplot, heatmap]
sources: ["raw/E03-hmwu_R-ggplot2.pdf"]
updated: 2026-11-30
---

# ggplot2 常用統計圖表食譜

彙整 [E03 ggplot2 講義](../sources/e03-hmwu-ggplot2.md) 中最常用的統計圖表範例，並統一採用現代 `ggplot2 (>= 3.4.0)` 與 `tidyverse` 寫法（例如 `linewidth`、`after_stat(density)`、`geom_col()`、`pivot_longer()`）。

> **執行說明**：以下範例皆需安裝並載入 `ggplot2`（`library(ggplot2)`）；若本機尚未安裝，可於 R Console 執行 `install.packages(c("ggplot2", "dplyr", "tidyr", "ggrepel", "scales"))`。

---

## 1. 盒型圖、小提琴圖與統計摘要（Box / Violin + `stat_summary`）

```r
library(ggplot2)

# 盒型圖＋平均值標記＋點圖疊加
ggplot(iris, aes(x = Species, y = Sepal.Length, fill = Species)) +
  geom_boxplot(alpha = 0.7, outlier.colour = "red", outlier.shape = 8) +
  stat_summary(fun = mean, geom = "point", shape = 17, size = 3, color = "black") +
  scale_fill_brewer(palette = "Set2") +
  theme_minimal() +
  theme(legend.position = "none")

# 小提琴圖＋平均與加減一個標準差
ggplot(iris, aes(x = Species, y = Sepal.Length, fill = Species)) +
  geom_violin(trim = FALSE, alpha = 0.6) +
  stat_summary(fun.data = mean_sdl, fun.args = list(mult = 1),
               geom = "pointrange", color = "purple")
```

---

## 2. 直方圖與機率密度圖疊加（使用現代 `after_stat(density)`）

```r
library(ggplot2)

# 單變數直方圖＋密度曲線（ggplot2 3.4+ 使用 after_stat(density) 取代 ..density..）
ggplot(iris, aes(x = Sepal.Length)) +
  geom_histogram(aes(y = after_stat(density)),
                 bins = 20, color = "black", fill = "lightblue") +
  geom_density(alpha = 0.25, fill = "red", linewidth = 0.8) +
  theme_classic()

# 分組並搭配垂直平均線與分面
ggplot(iris, aes(x = Sepal.Length, color = Species, fill = Species)) +
  geom_histogram(aes(y = after_stat(density)), alpha = 0.4, position = "identity", bins = 20) +
  geom_density(alpha = 0.2, linewidth = 0.9) +
  facet_grid(Species ~ .)
```

---

## 3. 長條圖：並排比較與數值標籤

```r
library(ggplot2)
library(dplyr)

cyl_df <- mtcars |>
  count(cyl) |>
  mutate(cyl = factor(cyl))

# 已有統計數字時直接用 geom_col()（取代舊版 geom_bar(stat = "identity")）
ggplot(cyl_df, aes(x = cyl, y = n, fill = cyl)) +
  geom_col(width = 0.5) +
  geom_text(aes(label = n), vjust = -0.4, size = 4) +
  labs(x = "汽缸數 (cyl)", y = "車輛數") +
  theme_minimal()
```

---

## 4. 散佈圖、迴歸線與防重疊文字標註（`ggrepel`）

```r
library(ggplot2)
library(ggrepel)

mtcars_sub <- mtcars[1:12, ]

ggplot(mtcars_sub, aes(x = wt, y = mpg, color = factor(cyl))) +
  geom_point(size = 3) +
  geom_smooth(method = "lm", se = FALSE, linewidth = 0.9) +
  geom_text_repel(aes(label = rownames(mtcars_sub)), size = 3.2, show.legend = FALSE) +
  labs(
    title = "車重與油耗關係",
    x = "車體重量 (wt)",
    y = "耗油量 (mpg)",
    color = "汽缸數"
  ) +
  theme_bw()
```

---

## 5. QQ-plot、ECDF 與座標不裁切縮放

```r
library(ggplot2)

# 常態 QQ-plot（搭配理論對角參考線）
ggplot(airquality, aes(sample = Wind)) +
  stat_qq() +
  stat_qq_line(color = "red", linewidth = 0.8) +
  labs(title = "QQ-plot for airquality$Wind")

# 經驗累積分佈函數 (ECDF)
ggplot(airquality, aes(x = Wind)) +
  stat_ecdf(geom = "step", linewidth = 0.8) +
  labs(title = "Empirical CDF", y = "F(Wind)", x = "Wind")

# 放大特定視窗而不刪除資料（使用 coord_cartesian 而非 xlim/ylim）
ggplot(airquality, aes(x = Temp, y = Wind)) +
  geom_point() +
  geom_smooth(method = "lm") +
  coord_cartesian(xlim = c(65, 90), ylim = c(5, 15))
```

---

## 6. 寬轉長與多線折線圖（`tidyr::pivot_longer`）

```r
library(ggplot2)
library(tidyr)

set.seed(42)
df_wide <- as.data.frame(matrix(rnorm(100), ncol = 4))
df_wide$id <- seq_len(nrow(df_wide))

# 使用 pivot_longer() 取代舊版 reshape2::melt() 與 tidyr::gather()
df_long <- df_wide |>
  pivot_longer(cols = -id, names_to = "series", values_to = "value")

ggplot(df_long, aes(x = id, y = value, color = series)) +
  geom_line(linewidth = 0.8) +
  geom_point(size = 1.8) +
  theme_minimal()
```

## 來源與延伸
- 來源：[E03 ggplot2 講義](../sources/e03-hmwu-ggplot2.md)
- 概念：[圖形文法（Grammar of Graphics）](../concepts/grammar-of-graphics.md)｜[舊版與現代 R 寫法對照](../comparisons/r-legacy-vs-modern.md)
