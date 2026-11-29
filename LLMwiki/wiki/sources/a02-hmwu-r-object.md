---
title: "A02 來源摘要：R 程式語言的基礎——物件"
category: source
packages: [base, stats]
tags: [objects, vectors, factors, matrix, list, data.frame, dates, coercion]
sources: ["raw/A02-hmwu_R-Object.pdf"]
updated: 2026-11-30
---

# A02 來源摘要：R 程式語言的基礎——物件

- **原始檔案**：`raw/A02-hmwu_R-Object.pdf`（共 60 頁）
- **作者**：吳漢銘（國立政治大學 統計學系）
- **核心主題**：R 物件導向的資料結構基礎、基本運算、遺失值、屬性與型別轉換。

## 章節脈絡
1. **變數命名與基礎語法（p.3–6）**：區分大小寫、命名規則（字母或 `.` 開頭）、指派建議使用 `<-`、工作空間管理 `ls()`/`rm()`、`object.size()`。
2. **數值修整與顯示（p.7–9）**：`ceiling()`、`floor()`、`trunc()`、`round()`、`options(digits = ..., scipen = ...)`。
3. **向量與運算（p.10–25）**：`c()`、向量回收（recycling）警告、數學與統計運算、`sort()`/`rank()`/`order()`、規律序列（`:`、`seq()`、`rep()`）、邏輯向量、`NA`/`NaN`/`Inf`（`is.na()` vs `is.nan()`）、字元與跳脫字元、`[]` 索引（正整數、負整數、邏輯、名稱）。
4. **因子 Factors（p.26–27）**：`factor()`、`ordered()`、`levels()`、`relevel()`、`reorder()`、`droplevels()`、`tapply()` 分組計算。
5. **高維與複合結構（p.28–44）**：
   - `array()` 與 `dim()` 多維索引、`aperm()`、`t()`。
   - `matrix()`（預設 `byrow = FALSE`）、`cbind()`/`rbind()`、元素乘 `*` vs 矩陣乘 `%*%`、線性代數函式（`solve()`、`eigen()`、`svd()`、`qr()`、`chol()`）。
   - `list()` 異質容器、`[1]`（回傳 sublist）vs `[[1]]`（取出元素本身）vs `$name`。
   - `data.frame()` 欄位與列選取、`aggregate()` 回傳矩陣欄位案例。
6. **日期、時間與時間序列（p.45–50）**：`Date`（`as.Date()`）、`POSIXct` vs `POSIXlt`、`strptime()`、`Sys.setlocale("LC_TIME", "C")`、`ts()` / `mts`。
7. **物件內省與強制轉換（p.51–60）**：`mode()`（記憶體儲存模式）vs `class()`（抽象類別）vs `typeof()`、`attributes()`/`attr()`、`length()`、`str()`、`NULL`、`is.*()` 與 `as.*()`、`data.frame(Titanic)` 轉換。

## 延伸閱讀
- [R 物件、資料結構與型別系統](../concepts/r-objects-and-types.md)
- [R 索引語法與 Apply 家族對照](../comparisons/r-subsetting-and-apply-family.md)
