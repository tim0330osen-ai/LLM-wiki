---
title: "圖形文法（Grammar of Graphics）"
category: concept
packages: [ggplot2]
tags: [ggplot2, grammar-of-graphics, aesthetics, geoms, scales, coord, facets]
sources: ["raw/E03-hmwu_R-ggplot2.pdf"]
updated: 2026-11-30
---

# 圖形文法（Grammar of Graphics）

`ggplot2` 實作了 Leland Wilkinson《The Grammar of Graphics》的理念，將任何統計圖表拆解為可獨立組合的語法圖層，而非為每種圖表記憶獨立的函式名稱。

## 1. 核心公式與完整圖層結構

最簡公式：
$$\text{Plot} = \text{data} + \text{aesthetics} + \text{geometry}$$

完整語法骨架：

```r
library(ggplot2)

ggplot(data = <DATA>, mapping = aes(<MAPPINGS>)) +
  <GEOM_FUNCTION>(stat = <STAT>, position = <POSITION>) +
  <SCALE_FUNCTION>() +
  <COORDINATE_FUNCTION>() +
  <FACET_FUNCTION>() +
  <THEME_FUNCTION>() +
  labs(...)
```

---

## 2. 七大語法元件分工

| 元件 | 職責 | 常見代表 |
| :--- | :--- | :--- |
| **Data** | 繪圖資料來源（必須為 `data.frame` 或 `tibble`） | `ggplot(iris, ...)` |
| **Aesthetics (`aes`)** | 資料欄位與視覺屬性（x, y, color, fill, shape, size, alpha）的映射 | `aes(x = wt, y = mpg, color = cyl)` |
| **Geoms (`geom_*`)** | 幾何標記，決定以點、線、長條或箱型呈現資料 | `geom_point()`, `geom_boxplot()`, `geom_col()` |
| **Stats (`stat_*`)** | 資料統計轉換（計數、密度、分位數、迴歸線） | `stat_summary()`, `stat_qq()`, `stat_ecdf()` |
| **Scales (`scale_*`)** | 控制資料值如何對應到座標軸刻度、顏色與圖例標籤 | `scale_fill_brewer()`, `scale_x_date()` |
| **Coordinates (`coord_*`)** | 座標系統與視窗縮放（直角、固定比例、翻轉、極座標） | `coord_flip()`, `coord_cartesian()`, `coord_polar()` |
| **Facets (`facet_*`)** | 依類別變數將資料分割成多格小圖（small multiples） | `facet_grid()`, `facet_wrap()` |
| **Themes (`theme_*`)** | 非資料元素的外觀（背景、格線、字型、圖例位置） | `theme_minimal()`, `theme(legend.position = "bottom")` |

---

## 3. 兩個最容易搞混的觀念

### `aes(color = ...)` vs 圖層外的 `color = "..."`
- 寫在 `aes()` **裡面**：代表「依變數映射顏色」，會產生圖例（例：`aes(color = Species)`）。
- 寫在 `geom_*()` **外面**：代表「固定樣式設定」（例：`geom_point(color = "blue", size = 3)`）。
- 區分 `color`（外框／點／線的顏色）與 `fill`（實心填充色，如長條、箱型、小提琴、密度面積）。

### 縮放座標：`xlim()` / `ylim()` vs `coord_cartesian()`
- `xlim(a, b)` 或 `scale_x_continuous(limits = c(a, b))`：**會直接刪除範圍外的資料點**，進而改變平滑線、箱型圖或統計摘要的計算結果。
- `coord_cartesian(xlim = c(a, b), ylim = c(c, d))`（**優先推薦**）：僅放大檢視視窗，**不裁切資料**。

## 來源與延伸
- 來源：[E03 R 資料視覺化：ggplot2 統計繪圖套件](../sources/e03-hmwu-ggplot2.md)
- 延伸：[ggplot2 套件總覽與生態系](../packages/ggplot2.md)｜[ggplot2 常用統計圖表食譜](../recipes/ggplot2-visualization-recipes.md)
