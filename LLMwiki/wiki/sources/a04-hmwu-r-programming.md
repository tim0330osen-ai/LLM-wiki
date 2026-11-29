---
title: "A04 來源摘要：R 程式設計（含 R 程式碼風格指引）"
category: source
packages: [base, utils]
tags: [control-flow, functions, scoping, apply, regex, sorting, style-guide]
sources: ["raw/A04-hmwu_R-Programming.pdf"]
updated: 2026-11-30
---

# A04 來源摘要：R 程式設計（含 R 程式碼風格指引）

- **原始檔案**：`raw/A04-hmwu_R-Programming.pdf`（共 110 頁）
- **作者**：吳漢銘（國立政治大學 統計學系）
- **核心主題**：流程控制、自訂函式、隱含迴圈、正規表達式、排序集合運算、效能分析與 Tidyverse Style Guide。

## 章節脈絡
1. **程式區塊與條件判斷（p.3–14）**：`{}` 區塊、`if (...) ... else ...`（注意 `else` 需與 `}` 同行）、`any()`/`all()`、`identical()` vs `all.equal()`、純量邏輯 `&`/`|` vs 短路邏輯 `&&`/`||`、向量化條件 `ifelse()`。
2. **演算法與流程圖（p.15–19）**：問題分析、演算法五大準則（輸入、輸出、明確性、有限性、有效性）、系統與程式流程圖。
3. **自訂函式與作用域（p.20–31）**：`function()` 預設參數、具名參數、回傳最後運算值或 `list()` 多回傳值、區域變數 vs `<<-` 跨層賦值、`...` 不定參數（`list(...)`）。
4. **外顯迴圈與流程控制（p.32–44）**：`for`（含迴圈變數殘留副作用、盡量避免雙重 `for` 迴圈）、`next`、`break`、`repeat`、`while`、`switch()`。
5. **隱含迴圈（p.45–52）**：`apply()`、`tapply()`、`by()`、`lapply()`、`sapply()`、`mapply()`、`rapply()`、`eapply()`、`replicate()`、`aggregate()`。
6. **樣式比對與索引（p.53–60）**：`grep()`、`sub()`、`gsub()`、`replace()`、`regexpr()`、`gregexpr()`、`charmatch()`、`which()`、`which.min()`/`which.max()`、`match()`、`%in%`。
7. **集合、計時與排序（p.61–65）**：`union()`/`intersect()`/`setdiff()`/`setequal()`、`system.time()`/`proc.time()`/`Sys.time()`/`profvis`、`rank()` vs `sort()` vs `order()`。
8. **進階函式技巧與內省（p.66–74）**：將函式當作參數傳遞（Kernel 估計範例）、`deparse(substitute())`、`do.call()`、`eval(parse(text = ...))`、`get()`/`assign()`、`methods()` 與 `pkg::name` / `pkg:::name` 查看原始碼。
9. **R 程式碼風格指引與實戰演練（p.75–110）**：Tidyverse Style Guide（檔案命名、snake_case、縮排 2 空格、80 字元、避免 `T`/`F` 與 `;`、早退 `return()`、註解寫 Why、Pipe `%>%` 與 `ggplot2` `+` 排版）、`styler`/`lintr`、括號配對／找零／最小周長三角形／Pascal 三角形與套件文件 `roxygen2`。

## 延伸閱讀
- [R 流程控制、函式設計與程式碼風格](../concepts/r-control-flow-and-functions.md)
- [Base R 資料讀寫、Apply 家族與文字處理](../packages/base-r-io-and-apply.md)
- [R 索引語法與 Apply 家族對照](../comparisons/r-subsetting-and-apply-family.md)
