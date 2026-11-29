---
title: "R 索引語法與 Apply 家族對照"
category: comparison
packages: [base]
tags: [subsetting, indexing, apply, list, data.frame, vectorization]
sources: ["raw/A02-hmwu_R-Object.pdf", "raw/A04-hmwu_R-Programming.pdf"]
updated: 2026-11-30
---

# R 索引語法與 Apply 家族對照

R 初學者最常混淆的兩大主題：一是 `[`、`[[`、`$` 在不同物件上的回傳型別差異；二是何時該用哪個 `apply` 函式（或直接向量化）。

## 1. `[` vs `[[` vs `$` 索引行為對照表

| 物件類型 | `x[i]` | `x[[i]]` | `x$name` | 關鍵提醒 |
| :--- | :--- | :--- | :--- | :--- |
| **Vector** | 回傳子向量（保留名稱） | 取出單一元素（移除名稱） | ❌ 不適用 | `x[-2]` 排除第 2 個元素；`x[0]` 回傳長度 0 |
| **Matrix** | `m[r, c]`；單欄預設降維成向量 | 依線性位置取單一純量 | ❌ 不適用 | 若不要降維成向量，加上 `drop = FALSE` |
| **List** | 回傳**仍為 `list` 的子表列** | 取出該格內的**實際物件** | 等同 `x[["name"]]` | `lst[1]` 是貨櫃；`lst[[1]]` 是貨櫃裡的貨物 |
| **Data Frame** | `df[1]` 回傳 **1 欄的 `data.frame`**；`df[, 1]` 預設回傳**向量** | 取出第 1 欄的**向量** | 取出指定欄位**向量** | `df[1, ]` 仍是 `data.frame`，要轉向量需 `as.numeric(df[1, ])` |

### `iris` 實測對照
```r
class(iris[1])               # "data.frame"
class(iris[[1]])             # "numeric"
class(iris["Sepal.Length"])  # "data.frame"
class(iris[, "Sepal.Length"])# "numeric"
```

---

## 2. 該用哪一種迴圈／Apply？

| 情境需求 | 最佳選擇 | 不建議的做法 | 原因 |
| :--- | :--- | :--- | :--- |
| 向量逐元素運算或條件取代 | 直接向量化：`z[z < 0] <- 0`、`ifelse()` | `for (i in 1:length(z))` | 向量化執行速度快上數十倍且程式碼更簡潔 |
| 矩陣每列／每欄加總或平均 | `rowSums()`, `colSums()`, `rowMeans()`, `colMeans()` | `apply(mat, 1, sum)` | C 層級最佳化實作（實測 `rowSums` 可比 `apply` 快約 30 倍） |
| 矩陣每列／每欄套用自訂統計 | `apply(mat, 1, sd)` / `apply(mat, 2, quantile)` | 雙層 `for` 迴圈 | 語意清晰，可傳遞額外參數 |
| 對 `data.frame` 各欄檢查型別或套用函式 | `sapply(df, is.numeric)` 或 `lapply(df, class)` | `apply(df, 2, is.numeric)` | `apply()` 會先把 `data.frame` 強制轉成 `matrix`（若含文字欄，全部欄位會變 `character`，導致 `is.numeric` 全為 `FALSE`！） |
| 依類別因子分組統計 | `tapply(x, group, mean)` 或 `aggregate()` | 手動切子集再算 | 自動處理各 level 組合 |
| 多次重複隨機模擬 | `replicate(500, my_sim())` | 預先開矩陣配 `for` 迴圈（視複雜度） | 語法簡潔且自動整理維度 |

> [!IMPORTANT]
> **經典地雷**：千萬不要對含有文字／因子欄位的 `data.frame` 執行 `apply(iris, 2, is.numeric)`，因為 `apply` 會先轉成同質矩陣，全部欄位變成字元後回傳全 `FALSE`！請改用 `sapply(iris, is.numeric)`。

## 來源與延伸
- 來源：[A02 物件](../sources/a02-hmwu-r-object.md)｜[A04 R 程式設計](../sources/a04-hmwu-r-programming.md)
- 延伸：[R 物件、資料結構與型別系統](../concepts/r-objects-and-types.md)
