---
title: "舊版與現代 R 寫法對照（Legacy vs Modern R）"
category: comparison
packages: [base, readr, readxl, dplyr, tidyr, ggplot2, scales, haven, DBI]
tags: [deprecated, modern-r, tidyverse, ggplot2, io, best-practices]
sources: ["raw/A02-hmwu_R-Object.pdf", "raw/A03-hmwu_R-DataIn&Out.pdf", "raw/A04-hmwu_R-Programming.pdf", "raw/E03-hmwu_R-ggplot2.pdf"]
updated: 2026-11-30
---

# 舊版與現代 R 寫法對照（Legacy vs Modern R）

原始講義編寫橫跨數年，部分函式與套件預設值在 R 4.x 與現代 `tidyverse` / `ggplot2 3.4+` 中已有更安全、無外部相依或未棄用的替代方案。整理如下表，供學習與實作時對照。

## 1. R 基礎環境與資料讀取（A02 / A03）

| 舊版講義寫法 | 潛在問題 / 現況 | 現代推薦寫法 |
| :--- | :--- | :--- |
| `read.csv(...)` 預設字元變因子 | R 4.0.0 起 `stringsAsFactors` 預設已改為 **`FALSE`**（舊講義輸出顯示 `Factor`） | 若明確需要因子再手動 `factor()`；或直接用 `readr::read_csv()` |
| `xlsx::read.xlsx()` | 依賴 Java / `rJava`，跨平台常失敗 | **`readxl::read_excel()`**（無 Java 相依、自動轉 UTF-8）、寫出用 `writexl::write_xlsx()` 或 `openxlsx::write.xlsx()` |
| `foreign::read.spss()` | 不支援新版 `.sav` 或中文變數名／標籤 | **`haven::read_sav()`** / `haven::read_sas()` |
| `RODBC` / `RMySQL` | `RODBC` 需 Windows DSN 設定；`RMySQL` 漸由 `RMariaDB` 接手 | **`DBI` + `RMariaDB`**（或 `RSQLite` / `odbc`） |
| `memory.limit()` / `--max-mem-size` | R 4.2+ 在 Windows 已改用系統動態記憶體管理，`memory.limit()` 已棄用 | 直接依靠 64-bit R 與系統分頁檔，或用 `data.table` / `arrow` 處理大資料 |

---

## 2. 資料整理與管線運算（A04 / E03）

| 舊版講義寫法 | 潛在問題 / 現況 | 現代推薦寫法 |
| :--- | :--- | :--- |
| `plyr::ddply()` | `plyr` 已進入退休維護狀態，效能較低且與 `dplyr` 名稱衝突 | **`dplyr::group_by()` + `mutate()` / `summarise()`** |
| `reshape2::melt()` / `cast()` | `reshape2` 已退休（superseded） | **`tidyr::pivot_longer()` / `tidyr::pivot_wider()`** |
| `tidyr::gather()` / `spread()` | 自 `tidyr 1.0` 起已標註 superseded | **`tidyr::pivot_longer()` / `tidyr::pivot_wider()`** |
| `magrittr` `%>%` | 仍廣泛使用，但需載入套件 | R 4.1+ 內建原生管線 **`|>`**（無需額外載入套件，搭配匿名函式 `\(x) ...`） |

---

## 3. `ggplot2` 視覺化語法（E03 / A04）

| 舊版講義寫法 | 現況（ggplot2 3.4.0+） | 現代推薦寫法 |
| :--- | :--- | :--- |
| `qplot(x, y, data = mpg)` | 已棄用（deprecated in ggplot2 3.4.0） | 一律使用 **`ggplot(mpg, aes(x, y)) + geom_point()`** |
| `geom_line(size = 2)` / `geom_vline(size = 1)` | 線條使用 `size` 會觸發警告（deprecated） | 線寬一律改用 **`linewidth = 2`**（點大小仍用 `size`） |
| `aes(y = ..density..)` | `..var..` 語法已標註過時 | 改用 **`aes(y = after_stat(density))`** |
| `geom_bar(stat = "identity")` | 仍可用，但較囉唆 | 直接使用 **`geom_col()`** |
| `aes(x = 1:nrow(iris), y = iris[, x])` | 在函式中用索引取出欄位易受環境影響 | 改用 tidy evaluation：**`aes(x = seq_len(nrow(iris)), y = .data[[col]])`** |
| `scales::percent` / `dollar` | 舊版傳函式物件寫法 | 改用工廠函式 **`scales::label_percent()`** / `scales::label_dollar()` |
| `gridExtra::grid.arrange()` | 仍可用，但對齊座標軸較繁瑣 | 複雜排版推薦 **`patchwork`** 套件（`p1 + p2` / `(p1 | p2) / p3`） |

## 來源與延伸
- 來源：[A03 資料輸入輸出](../sources/a03-hmwu-r-data-io.md)｜[A04 R 程式設計](../sources/a04-hmwu-r-programming.md)｜[E03 ggplot2](../sources/e03-hmwu-ggplot2.md)
