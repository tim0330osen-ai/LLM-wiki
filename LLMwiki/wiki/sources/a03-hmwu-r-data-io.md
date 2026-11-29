---
title: "A03 來源摘要：資料的輸入與輸出"
category: source
packages: [base, utils, readr, readxl, jsonlite, haven, DBI]
tags: [io, csv, excel, json, encoding, utf8, big5, memory]
sources: ["raw/A03-hmwu_R-DataIn&Out.pdf"]
updated: 2026-11-30
---

# A03 來源摘要：資料的輸入與輸出

- **原始檔案**：`raw/A03-hmwu_R-DataIn&Out.pdf`（共 67 頁）
- **作者**：吳漢銘（國立政治大學 統計學系）
- **核心主題**：R 的工作目錄、標準輸入輸出、文字／二進位／試算表／資料庫讀寫、物件記憶體與中文編碼排錯。

## 章節脈絡
1. **工作目錄與 RStudio 專案（p.3, 11–12）**：`getwd()`、`setwd()`、`dir()`，建議使用 RStudio Project 管理相對路徑。
2. **標準輸出與輸入（p.4–10）**：`cat()`（無回傳值 `NULL`，只吃原子向量）vs `print()`（泛型函式，可印 `data.frame`/`table`）、`sprintf()` C 風格格式化、`scan()`、`readline()`。
3. **純文字表格讀寫（p.13–25, 29–33）**：
   - `read.table()`、`read.csv()`、`read.delim()`（`header`、`sep`、`row.names`、`fill`、`na.strings`、`colClasses`）。
   - 大矩陣快速讀取：`matrix(scan(...), ..., byrow = TRUE)`、`readLines()`、`colClasses = "NULL"` 略過不需要的欄位。
   - 匯出 `write.table()` / `write.csv()`、`sink()` / `textConnection()`。
4. **內建資料與二進位儲存（p.26–28, 34）**：`data()`、`load()`、`save(..., compress = FALSE)`（實測無壓縮二進位 `.Rdata` 讀寫顯著快於 `.txt` 與 `.gz`）。
5. **結構化與他軟體格式（p.35–54, 66）**：
   - XML（`XML::xmlToDataFrame()`）、JSON（`jsonlite::fromJSON()`）。
   - SPSS / SAS / Stata：`foreign::read.spss()`（不支援中文檔頭）→ `memisc` 或現代推薦 `haven::read_sav()` / `read_sas()`。
   - Excel：不建議依賴 Java 的 `xlsx`，改用無外部相依的 `readxl::read_excel()`（支援 `range`、`skip`、`n_max`、`col_types`）與 `openxlsx::write.xlsx()` / `writexl::write_xlsx()`。
   - 資料庫連線：ODBC（`RODBC`）與 MySQL（`DBI` + `RMySQL`：`dbConnect`、`dbGetQuery`、`SET NAMES utf8`、`dbDisconnect`）。
6. **記憶體與檔案管理（p.55–58）**：`object.size()`、Windows 記憶體限制概念、`Hmisc::label()`/`units()`、`list.files()`、`file.info()`。
7. **中文編碼疑難排解（p.59–65）**：Big5 vs UTF-8、`Encoding()`、`enc2utf8()`、`iconv()`、`readr::read_delim()`、`Sys.setlocale(category = "LC_ALL", locale = "cht")`，以及避免中文資料夾路徑。

## 延伸閱讀
- [R 資料讀寫與中文編碼食譜](../recipes/r-data-io-and-encoding.md)
- [Base R 資料讀寫、Apply 家族與文字處理](../packages/base-r-io-and-apply.md)
- [舊版與現代 R 寫法對照](../comparisons/r-legacy-vs-modern.md)
