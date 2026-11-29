---
title: "R 流程控制、函式設計與程式碼風格"
category: concept
packages: [base, utils]
tags: [control-flow, if-else, loops, functions, scoping, style-guide]
sources: ["raw/A04-hmwu_R-Programming.pdf"]
updated: 2026-11-30
---

# R 流程控制、函式設計與程式碼風格

本頁彙整 R 的條件分支、迴圈控制、自訂函式設計原則、作用域機制，以及 Tidyverse Style Guide 核心慣例。

## 1. 條件判別：`if / else` vs `ifelse()`

### 純量分支 `if / else`
- `if (cond)` 只吃長度為 1 的邏輯值（或非 0/0 數值，但建議明確寫成邏輯判斷，如 `length(x) > 0`）。
- 若條件為向量，應搭配 `any()`、`all()` 彙總，或使用 `&&`、`||`（短路邏輯，只看第一個元素）與 `&`、`｜`（逐元素向量運算）區分清楚。
- **語法陷阱**：`else` 必須跟在前一個 `}` 同一行，否則 R 在互動或逐行執行時會把 `if` 視為已結束而報錯：

```r
if (any(x <= 0)) {
  y <- log(1 + x)
} else {
  y <- log(x)
}
```

### 向量化條件 `ifelse()`
對整個向量逐元素判斷並回傳等長向量，可巢狀使用，但多層時建議改用 `cut()` 或 `dplyr::case_when()` 提升可讀性：

```r
x <- c(2, 1, 0, -1)
sqrt(ifelse(x >= 0, x, NA))
```

### 多重分支 `switch()`
依整數位置或字串名稱分派運算，比長串 `else if` 更簡潔：

```r
x_center <- function(x, type) {
  switch(type,
    mean = mean(x),
    median = median(x),
    trimmed = mean(x, trim = 0.1),
    stop("Measure is not included!")
  )
}
```

---

## 2. 迴圈與替代思維

- **外顯迴圈**：`for (i in seq_along(x))`、`while (cond)`、`repeat { ... if (cond) break }`。
  - `next` 跳至下一輪；`break` 跳出**最內層**迴圈。
  - 注意 `for` 迴圈的索引變數在結束後仍會留在環境中並保有最後一輪的值。
- **效能原則**：盡量避免巢狀雙層 `for` 迴圈，優先使用**向量化運算**（如 `z[z < 0] <- 0`、`rowSums()`）或 **Apply 家族**（見 [R 索引語法與 Apply 家族對照](../comparisons/r-subsetting-and-apply-family.md)）。

---

## 3. 自訂函式 `function()` 設計要點

1. **引數與預設值**：呼叫時資料引數可省略名稱，控制參數建議具名（如 `mean(x, na.rm = TRUE)`）。
2. **回傳值**：R 會自動回傳函式最後一個求值結果；`return()` 只用於提早離開（early return）。若需回傳多個結果，包裝成具名 `list()`。
3. **區域變數與作用域（Scoping）**：函式內部 `<-` 產生的變數皆為區域變數，不影響外部環境；若要修改外層環境變數才會用 `<<-`（實務上應謹慎避免副作用）。
4. **不定長引數 `...`**：可把未具名的額外引數轉傳給內部函式，或以 `data <- list(...)` 收集多個向量。
5. **高階函式與動態呼叫**：
   - 函式本身就是物件，可作為引數傳入（例如傳入不同的 Kernel 函式）。
   - `deparse(substitute(arg))` 可取得傳入物件的原始名稱。
   - `do.call(what, args_list)` 可把 `list` 拆解為引數呼叫函式。
   - `eval(parse(text = str))` 可執行字串表達式（僅於必要時使用）。

---

## 4. Tidyverse Style Guide 核心規範

搭配 RStudio 的 `Reformat Code`（`Ctrl+Shift+A`）以及 `styler`、`lintr` 套件維持一致風格：

- **命名**：檔案與物件用小寫 `snake_case`（如 `fit_models.R`、`day_one`）；變數用名詞、函式用動詞；避免覆寫內建名稱（`T`、`c`、`mean`）。保留 `.` 給 S3 類別方法使用。
- **排版**：最大行寬 80 字元、縮排 2 空格；二元運算子（`<-`、`+`、`==`）兩側留白，高優先運算子（`::`、`$`、`[`、`^`、`:`）不留白；逗號後留一空格。
- **語法潔癖**：指派一律用 `<-`（不用 `=`）、邏輯值寫全稱 `TRUE`/`FALSE`（不用 `T`/`F`）、不使用分號 `;` 串接多行、字串優先用雙引號 `"`。
- **Pipe 與 ggplot2**：`%>%`（或原生 `|>`）與 `+` 前方留一空格並換行，後續各行縮排 2 空格；先做完資料整理管線再接 `ggplot()`。
- **註解**：註解說明 **Why** 而非重複 **What**，並以 `# ` 開頭。

## 來源與延伸
- 來源：[A04 R 程式設計（含 R 程式碼風格指引）](../sources/a04-hmwu-r-programming.md)
- 延伸：[Base R 資料讀寫、Apply 家族與文字處理](../packages/base-r-io-and-apply.md)｜[舊版與現代 R 寫法對照](../comparisons/r-legacy-vs-modern.md)
