---
title: "R 資料讀寫與中文編碼食譜"
category: recipe
packages: [base, utils, readr, readxl, writexl, jsonlite, haven, DBI]
tags: [io, csv, excel, json, encoding, utf8, big5]
sources: ["raw/A03-hmwu_R-DataIn&Out.pdf"]
updated: 2026-11-30
---

# R 資料讀寫與中文編碼食譜

常見外部資料讀取、高效二進位快取與 Windows 中文亂碼排除的實戰寫法。

## 1. 工作目錄與專案管理
- 建議直接在 RStudio 建立 `.Rproj` 專案並將資料置於 `data/` 子目錄，盡量使用相對路徑（避免硬編碼絕對路徑，且**避免中文資料夾名稱**）。
- 檢查路徑與檔案：
  ```r
  getwd()
  list.files("./data", pattern = "\\.csv$")
  file.exists("./data/iris.csv")
  ```

---

## 2. 純文字、CSV 與大型矩陣讀取

### 一般表格（Base R vs `readr`）
```r
# Base R（R 4.0+ 預設 stringsAsFactors = FALSE）
df1 <- read.table("data/mydata.txt", header = TRUE, sep = "\t", fill = TRUE)
df2 <- read.csv("data/elections.csv", fileEncoding = "UTF-8")

# readr（自動處理 UTF-8、回傳 tibble、不主動改欄名）
library(readr)
df3 <- read_delim("data/NameAge.txt", delim = "\t")
```

### 效能技巧：只讀需要的欄位 & 高速讀大矩陣
```r
# 用 "NULL" 略過不讀的欄位
cols <- c("NULL", "NULL", "factor", "numeric")
sub_df <- read.table("data/large.txt", header = TRUE, colClasses = cols)

# 大型純數值矩陣：scan() 遠快於 read.table()
mat <- matrix(scan("data/matrix.txt", n = 200 * 2000), nrow = 200, ncol = 2000, byrow = TRUE)
```

### 二進位儲存（高速快取）
```r
# 無壓縮 .Rdata 讀寫最快（亦可用 saveRDS/readRDS 單一物件）
save(mat, file = "data/cache.Rdata", compress = FALSE)
load("data/cache.Rdata")
```

---

## 3. Excel、JSON 與統計軟體檔案

```r
# Excel（推薦 readxl，無須 Java）
library(readxl)
excel_sheets("data/mydata.xlsx")
df_xls <- read_excel("data/mydata.xlsx", sheet = 1, range = "C1:E4", na = "NA")

# 寫出 Excel
library(writexl)
write_xlsx(list(iris = iris, airquality = airquality), "data/outdata.xlsx")

# JSON
library(jsonlite)
df_json <- fromJSON("data/sample.json")

# SPSS / SAS / Stata（推薦 haven，正確處理中文標籤）
library(haven)
df_sav <- read_sav("data/survey.sav")
```

---

## 4. 中文編碼亂碼排錯清單

Windows 常見 Big5（CP950）與 UTF-8 混用造成亂碼或 `read.table()` 中斷：

1. **檢查字串編碼與強制轉 UTF-8**：
   ```r
   Encoding(x)
   x_utf8 <- iconv(x, from = "big5", to = "UTF-8")
   # 或使用 enc2utf8(x)
   ```
2. **讀取時指定正確編碼**：
   ```r
   source("my_script.R", encoding = "UTF-8")
   read.table("data.txt", header = TRUE, sep = "\t", fileEncoding = "UTF-8")
   ```
3. **改用 `readr::read_delim()` / `read_csv()`**：面對含生僻字或 UTF-8 中文表格時，容錯與穩定度明顯優於 `read.table()`。
4. **Windows 環境語系救援**：若路徑或系統輸出出現編碼警告，可在 session 中設定：
   ```r
   Sys.setlocale(category = "LC_ALL", locale = "cht")
   ```
5. **RStudio 編輯器設定**：檔案顯示亂碼時用 `File -> Reopen with Encoding...` 選 `UTF-8` 或 `BIG5`；並在 `Global Options -> Code -> Saving` 將預設編碼設為 `UTF-8`。

## 來源與延伸
- 來源：[A03 資料的輸入與輸出](../sources/a03-hmwu-r-data-io.md)
- 對照：[舊版與現代 R 寫法對照](../comparisons/r-legacy-vs-modern.md)
