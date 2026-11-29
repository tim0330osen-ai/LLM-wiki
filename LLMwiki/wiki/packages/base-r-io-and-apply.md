---
title: "Base R 資料讀寫、Apply 家族與文字處理"
category: package
packages: [base, utils, stats]
tags: [base-r, io, apply, regex, sorting, sets]
sources: ["raw/A03-hmwu_R-DataIn&Out.pdf", "raw/A04-hmwu_R-Programming.pdf"]
updated: 2026-11-30
---

# Base R 資料讀寫、Apply 家族與文字處理

即使不使用外部套件，R 內建的 `base`、`utils`、`stats` 已具備完整的資料進出、隱含迴圈、正規表達式與排序集合工具。

## 1. 標準輸出入與文字表格 I/O

| 函式 | 用途與特性 |
| :--- | :--- |
| `cat(..., file = "", sep = " ")` | 純文字串接輸出至螢幕或檔案；僅吃原子向量，回傳 `NULL` |
| `print(x)` | 泛型函式，會依 `class(x)` 格式化印出（支援 `data.frame`, `table`），並回傳原物件 |
| `sprintf(fmt, ...)` | C 風格格式化字串（如 `sprintf("name_%03d", 1:5)`、`sprintf("%.2f%%", 66.7)`） |
| `scan()` / `readline()` | 互動輸入或高速讀取大型純數值矩陣（`matrix(scan(...), ncol, nrow, byrow = TRUE)`） |
| `read.table()` / `read.csv()` / `read.delim()` | 讀取矩形表格（`read.csv` 預設 `sep = ","`、`header = TRUE`；`read.delim` 預設 `sep = "\t"`） |
| `write.table()` / `write.csv()` | 匯出純文字表格（注意 `append = TRUE` 時通常設 `col.names = FALSE`） |
| `save(..., compress = FALSE)` / `load()` | R 專屬二進位 `.Rdata` 讀寫（無壓縮二進位比 `.txt` 與 `.gz` 快數十倍） |
| `sink()` | 將原本輸出至主控台的結果導向文字檔或 `textConnection()` |

---

## 2. 隱含迴圈：Apply 家族

| 函式 | 輸入對象 | 回傳類型 | 典型用途 |
| :--- | :--- | :--- | :--- |
| `apply(X, MARGIN, FUN)` | 矩陣 / 陣列 | 向量或矩陣 | `MARGIN = 1` 按列、`MARGIN = 2` 按欄計算（如 `apply(mat, 2, mean)`） |
| `lapply(X, FUN)` | List / 向量 / Data Frame | **List** | 對各元素／各欄位套用函式（例：`lapply(iris, class)`） |
| `sapply(X, FUN)` | List / 向量 / Data Frame | 向量或矩陣（盡量簡化） | 挑出數值欄位：`iris[, sapply(iris, is.numeric)]` |
| `tapply(X, INDEX, FUN)` | 向量 + 因子分組 | 陣列 / 表格 | 分組摘要（例：`tapply(iris$Sepal.Width, iris$Species, mean)`） |
| `by(data, INDICES, FUN)` | Data Frame + 分組 | `by` 物件（List） | 對分組後的子資料框套用多欄運算（如 `colMeans`） |
| `mapply(FUN, ...)` | 多個等長引數 | 向量或矩陣 | 多參數平行配對呼叫 |
| `replicate(n, expr)` | 重複執行表達式 `n` 次 | 向量或矩陣 | 蒙地卡羅抽樣模擬（如 `replicate(500, mean(runif(20)))`） |
| `aggregate(x, by, FUN)` | Data Frame / Formula | Data Frame | 分組統計並直接回傳整齊表格 |

> 效能提醒：矩陣列／欄加總與平均優先使用 `rowSums()`、`colSums()`、`rowMeans()`、`colMeans()`，速度遠快於 `apply()`。

---

## 3. 樣式比對與索引搜尋

- **正規表達式搜尋**：
  - `grep(pattern, x, value = FALSE)`：回傳符合位置的索引（`value = TRUE` 回傳字串本身）。
  - `sub()` / `gsub()`：取代第一個／全部符合的樣式。
  - `regexpr()` / `gregexpr()`：找出符合樣式的起始字元位置與長度（未符合回傳 `-1`）。
  - 字串切割與擷取：`substr()`、`substring()`、`strsplit()`、`strtrim()`。
- **索引與條件定位**：
  - `which(cond)`：找出為 `TRUE` 的索引（矩陣加 `arr.ind = TRUE` 可得列欄座標）。
  - `which.min(x)` / `which.max(x)`：回傳**第一個**最小值／最大值的位置。
  - `match(x, table)` 與 `%in%`：比對元素出現位置或成員資格。

---

## 4. 排序、集合運算與效能計時

- **排序三兄弟**：
  - `sort(x)`：直接回傳排序後的值（預設遞增，`decreasing = TRUE` 遞減）。
  - `order(x)`：回傳**排序後的原始索引排列**，最常用來排序 Data Frame：`df[order(df$price), ]`（`x[order(x)]` 等同 `sort(x)`）。
  - `rank(x)`：回傳每個元素在數列中的名次（預設從小到大）。
- **集合運算**：`union(A, B)`、`intersect(A, B)`、`setdiff(A, B)`、`setequal(A, B)`、`is.element(el, set)`。
- **執行時間與效能分析**：`system.time({ ... })`、`proc.time()`、`Sys.time()`，以及視覺化效能剖繪套件 `profvis`。

## 來源與延伸
- 來源：[A03 資料的輸入與輸出](../sources/a03-hmwu-r-data-io.md)｜[A04 R 程式設計](../sources/a04-hmwu-r-programming.md)
- 比較：[R 索引語法與 Apply 家族對照](../comparisons/r-subsetting-and-apply-family.md)
