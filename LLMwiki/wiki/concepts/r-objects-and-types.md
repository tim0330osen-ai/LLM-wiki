---
title: "R 物件、資料結構與型別系統"
category: concept
packages: [base, stats]
tags: [objects, vector, factor, matrix, list, data.frame, dates, na]
sources: ["raw/A02-hmwu_R-Object.pdf", "raw/A04-hmwu_R-Programming.pdf"]
updated: 2026-11-30
---

# R 物件、資料結構與型別系統

在 R 中，幾乎所有東西都是物件（Object）。每個物件都有底層儲存方式（`mode()` / `typeof()`）、抽象類別（`class()`）以及可附加的中繼資料（`attributes()`）。

## 1. 六大核心資料結構

| 結構 | 維度 | 元素型別 | 建立函式 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| **Vector（向量）** | 1D | 同質（atomic） | `c()`, `seq()`, `rep()` | R 最基本單位；單一純量也是長度 1 的向量 |
| **Factor（因子）** | 1D | 類別（整數＋標籤） | `factor()`, `ordered()` | 儲存分類或順序資料，具 `levels` 屬性 |
| **Matrix（矩陣）** | 2D | 同質（atomic） | `matrix()`, `cbind()`, `rbind()` | 預設按欄（column-major，`byrow = FALSE`）填充 |
| **Array（陣列）** | nD | 同質（atomic） | `array(x, dim = ...)` | 具 `dim` 屬性的高維向量 |
| **List（表列）** | 1D | **異質**（recursive） | `list()` | 可混合向量、矩陣、函式與其他 `list`；統計模型回傳值多為 `list` |
| **Data Frame（資料框）** | 2D | **各欄可異質** | `data.frame()` | 本質上是「每個元素長度相等、且設了 `class = "data.frame"` 的 `list`」 |

> 進階對照見：[R 索引語法與 Apply 家族對照](../comparisons/r-subsetting-and-apply-family.md)。

---

## 2. 向量、強制轉型與遺失值

### 同質性與自動轉型（Coercion）
向量內所有元素必須為同一模式；混用時 R 會依序向上轉型：`logical < integer < double < character`。

```r
c(1:3, "next")   # 全部轉為 character: "1" "2" "3" "next"
1 == TRUE        # TRUE（logical 轉為 1/0 參與數值比較）
```

### 規律序列與運算子優先權
冒號 `:` 優先權高於算術運算，撰寫區間時務必加括號：

```r
n <- 10
1:n - 1      # 0, 1, ..., 9（先做 1:n 再減 1）
1:(n - 1)    # 1, 2, ..., 9
seq(-5, 5, by = 0.2)
rep(1:4, each = 2)
```

### `NA`、`NaN`、`Inf` 與 `NULL` 的區別
- **`NA`（Not Available）**：一般遺失值。任何與 `NA` 的比較（如 `x == NA`）皆回傳 `NA`，必須用 `is.na(x)` 判斷。
- **`NaN`（Not a Number）**：未定義數值運算結果（如 `0/0`、`Inf - Inf`）。注意 **`is.na(NaN)` 為 `TRUE`**，但 `is.nan(NA)` 為 `FALSE`。
- **`Inf` / `-Inf`**：無窮大（屬於數值），可用 `is.infinite()` 或 `x == Inf` 判斷。
- **`NULL`**：代表「物件不存在」，長度為 `0`，無法附加屬性，測試用 `is.null()`。

---

## 3. Factor 因子與類別陷阱

`factor()` 預設依字母順序排列 `levels`，可用 `levels = ...` 或 `ordered = TRUE` 自訂順序。常見工具函式：
- `levels()`、`nlevels()`、`relevel()`（設定基準類別）、`reorder()`、`droplevels()`（清除未使用的 level）。

> [!WARNING]
> **Factor 轉數值的經典陷阱**：若因子儲存數字字串（如 `factor(c("10", "20"))`），直接呼叫 `as.numeric()` 會取得底層整數編號 `1, 2` 而非原數值！正確做法為 `as.numeric(as.character(f))`。

---

## 4. 日期與時間物件

- **`Date`**：只存年月日，內部以自 `1970-01-01` 起算的天數表示（`as.Date("2019/02/17")`, `as.Date("2/15/2011", format = "%m/%d/%Y")`）。
- **`POSIXct` vs `POSIXlt`**：
  - `POSIXct`（calendar time）：以自 1970-01-01 UTC 起算的**秒數**儲存，適合放進 `data.frame` 與計算。
  - `POSIXlt`（local time）：以 **list** 儲存年、月、日、時、分、秒等欄位（如 `$year + 1900`、`$mon` 由 0 起算），由 `strptime()` 產生。
- **`ts` 時間序列**：`ts(data, start = c(1959, 2), frequency = 4)` 儲存等間隔時間序列（多變數為 `mts`）。

---

## 5. 物件內省與強制轉換

- **`mode(x)` / `typeof(x)`**：記憶體底層類型（`"numeric"`、`"character"`、`"list"`、`"function"`）。
- **`class(x)`**：S3 抽象類別（`"data.frame"`、`"factor"`、`"lm"`、`"formula"`），決定 `print()`、`plot()`、`summary()` 如何分派行為。
- **`str(x)`**：檢視複雜物件（如 `lm()` 回傳結果）內部結構的最重要工具。
- **`attributes(x)` / `attr(x, name)`**：檢視與設定 `names`、`dim`、`row.names`、`levels`、`class`。
- **測試與轉換**：`is.*()`（如 `is.numeric`、`is.data.frame`）與 `as.*()`（如 `as.matrix`、`as.data.frame`、`as.character`）。

## 來源與延伸
- 來源：[A02 R 程式語言的基礎：物件](../sources/a02-hmwu-r-object.md)
- 延伸：[R 索引語法與 Apply 家族對照](../comparisons/r-subsetting-and-apply-family.md)｜[R 資料讀寫與中文編碼食譜](../recipes/r-data-io-and-encoding.md)
