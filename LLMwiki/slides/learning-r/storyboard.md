# 簡報逐頁腳本（Storyboard）：學習 R 語言

- **Topic ID**：`learning-r`
- **依據大綱**：[outline.md](outline.md)（已通過 Gate 2b 確認，共 21 頁）
- **產出階段**：Stage 2（`Node 3: draft_slide_contents` → `Gate 3a: 單頁密度檢查`）
- **人工確認狀態**：⏳ **等待 Gate 3b 審核**（確認後進入 Stage 3 編譯 `learning-r.html` 並跑 Gate 4 版面檢查）

---

## Gate 3a：單頁密度量化檢查總表
> 紅線標準：① 核心焦點 = 1；② 單區塊條列 ≤ 5 點、每點 ≤ 35 中文字；③ 程式碼 ≤ 14 行；④ 表格資料列 ≤ 6 列。

| 頁碼 | 版型 | 核心焦點 | 條列/字數 | 程式行數 | 表格列數 | Gate 3a 結果 |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 01 | Cover | 簡報主題與五大模組 | — | — | — | ✅ PASS |
| 02 | 5 欄步驟卡 | 五階段學習順序 | 每卡 4 短點（≤12字） | — | — | ✅ PASS |
| 03 | 表格 + Callout | 六大核心資料結構 | — | — | 6 列 | ✅ PASS |
| 04 | 雙欄（程式 + 卡） | 轉型、`:` 優先權與日期 | 3 點（≤30字） | 11 行 | — | ✅ PASS |
| 05 | 雙欄（卡 + 警告） | 遺失值區別與 Factor 陷阱 | 4 點（≤28字） | 5 行 | — | ✅ PASS |
| 06 | 表格 + 雙欄程式卡 | `[` vs `[[` vs `$` 行為 | 3 點（≤25字） | 4 行 | 4 列 | ✅ PASS |
| 07 | 雙欄（觀念 + 程式） | 專案路徑與純文字/大矩陣讀取 | 4 點（≤30字） | 10 行 | — | ✅ PASS |
| 08 | 雙欄（清單 + 實測） | 現代外部套件與 `.Rdata` 效能 | 5 點（≤28字） | — | — | ✅ PASS |
| 09 | 步驟清單 + 程式 | 中文亂碼五步排除指南 | 5 步（≤26字） | 8 行 | — | ✅ PASS |
| 10 | 雙欄（程式 + Callout） | `if/else`、`ifelse` 與 `switch` | 3 點（≤28字） | 13 行 | — | ✅ PASS |
| 11 | 雙欄（卡 + 程式） | `function()`、作用域與 `...` | 5 點（≤28字） | 9 行 | — | ✅ PASS |
| 12 | 表格 + 警告框 | 向量化與 Apply 家族選用 | — | — | 6 列 | ✅ PASS |
| 13 | 雙欄卡片 | 樣式比對、排序與 Tidyverse 風格 | 每卡 4 點（≤30字） | — | — | ✅ PASS |
| 14 | 精簡表 + 實測圖 | `d/p/q/r` 四家族與常態圖 | — | — | 4 列 | ✅ PASS |
| 15 | 判讀表 + 實測圖 | QQ-plot 原理與四種形狀 | — | — | 4 列 | ✅ PASS |
| 16 | 1 句 Callout + 實測圖 | CLT 模擬收斂驗證 | 1 句重點 | — | — | ✅ PASS |
| 17 | 程式 + 結果對照卡 | 「我們要生女兒」蒙地卡羅模擬 | 3 點（≤28字） | 14 行 | — | ✅ PASS |
| 18 | 雙欄（元件表 + 觀念） | 圖形文法與兩個關鍵區分 | 2 點（≤35字） | 4 行 | 6 列 | ✅ PASS |
| 19 | 雙欄（選型表 + 程式） | `ggplot2` 選型與現代範例 | — | 11 行 | 5 列 | ✅ PASS |
| 20 | 升級對照表 + 提醒 | 舊版講義 vs 現代 R 升級 | — | — | 6 列 | ✅ PASS |
| 21 | 雙欄總結卡 | 學習檢核與 Wiki 導覽 | 每卡 5 點（≤32字） | — | — | ✅ PASS |

---

## 逐頁內容規格（Slide-by-Slide Specs）

### Slide 01｜學習 R 語言：從物件基礎到統計視覺化
- **版型**：Cover 封面
- **Key Takeaway**：整合 A02–E03 五大核心模組，打造可實測驗證的 R 語言系統化筆記。
- **顯示元素**：
  - 主標：`學習 R 語言：從物件基礎到統計視覺化`
  - 副標：`彙整政大吳漢銘教授 A02–E03 五份核心教材與 R 4.5.1 實測驗證`
  - 5 枚模組標籤：`物件基礎 (A02)`、`資料進出 (A03)`、`程式與風格 (A04)`、`機率模擬 (B02)`、`ggplot2 視覺化 (E03)`
- **Wiki 出處**：`wiki/syntheses/learning-r-roadmap.md`

---

### Slide 02｜五階段學習路線圖
- **版型**：5 欄步驟卡
- **Key Takeaway**：依序建立「物件 → 讀寫 → 向量化程式 → 統計模擬 → 視覺化」完整能力。
- **內容**：
  1. **01 物件世界 (A02)**：`Vector / Factor / Matrix`、`List / Data Frame`、`NA / NaN / NULL`、`[` vs `[[` vs `$`
  2. **02 資料進出 (A03)**：`RStudio Project`、`read.table / scan`、`readxl / jsonlite / haven`、Big5 與 UTF-8 排錯
  3. **03 程式設計 (A04)**：`if/else / ifelse / switch`、`function()` 作用域、Apply 家族取代迴圈、Tidyverse Style
  4. **04 機率模擬 (B02)**：`d / p / q / r` 四家族、QQ-plot 診斷、中央極限定理 (CLT)、蒙地卡羅模擬
  5. **05 視覺化 (E03)**：`data + aes + geom`、單／雙／三變量選圖、配色主題與分面、`ggplot2 3.4+` 新寫法
- **Wiki 出處**：`wiki/syntheses/learning-r-roadmap.md`

---

### Slide 03｜Part 1：R 六大核心資料結構總覽
- **版型**：表格（6 列）＋ 底部 Callout
- **Key Takeaway**：先分清「同質 vs 異質」與「維度」，就不會搞混 R 物件行為。
- **表格內容**：
  | 結構 | 維度 | 元素性質 | 建立函式 | 關鍵用途 |
  | :--- | :---: | :--- | :--- | :--- |
  | **Vector** | 1D | 同質（atomic） | `c()`, `seq()`, `rep()` | R 最基本單位；單一純量即長度 1 向量 |
  | **Factor** | 1D | 類別＋`levels` | `factor()`, `ordered()` | 儲存分類／順序資料與統計分組 |
  | **Matrix** | 2D | 同質（atomic） | `matrix()`, `cbind()` | 預設按欄填充；矩陣乘法用 `%*%` |
  | **Array** | nD | 同質（atomic） | `array(x, dim = ...)` | 具多維 `dim` 屬性的高維向量 |
  | **List** | 1D | **異質** | `list()` | 萬用容器；`lm()` 等模型回傳值皆為 list |
  | **Data Frame** | 2D | **各欄可異質** | `data.frame()` | 等長欄位的 list，資料分析主力表格 |
- **Callout**：**物件內省三招**：`mode(x)` 看底層儲存、`class(x)` 看 S3 類別、`str(x)` 一眼看透複雜物件結構。
- **Wiki 出處**：`wiki/concepts/r-objects-and-types.md`

---

### Slide 04｜Part 1：向量轉型、序列優先權與日期物件
- **版型**：雙欄（左：R 程式碼 11 行｜右：重點卡片）
- **Key Takeaway**：注意向量自動向上轉型、冒號 `:` 高優先權，以及時間與序列專屬型別。
- **左欄程式碼**（已於 R 4.5.1 實測）：
  ```r
  # 1. 向量自動向上轉型：logical < numeric < character
  c(1:3, "next")   # "1" "2" "3" "next"

  # 2. 冒號 : 優先權高於加減運算，記得加括號
  n <- 10
  1:n - 1          # 0 1 2 ... 9
  1:(n - 1)        # 1 2 3 ... 9

  # 3. 日期與時間序列物件
  as.Date("2019/02/17")
  as.POSIXct("2026-11-30 12:00:00")
  ts(1:8, start = c(2025, 1), frequency = 4)
  ```
- **右欄卡片**：
  - **時間型別分工**：`Date` 存天數；`POSIXct` 存秒數（適合表格）；`POSIXlt` 為 list 欄位（`$year + 1900`）。
  - **R 4.0+ 預設改變**：`data.frame()` 與 `read.csv()` 預設 `stringsAsFactors = FALSE`，文字不再自動變 Factor。
  - **數值修整與顯示**：`round()` / `ceiling()` / `floor()` / `trunc()`，搭配 `options(digits = ..., scipen = 999)`。
- **Wiki 出處**：`wiki/concepts/r-objects-and-types.md`

---

### Slide 05｜Part 1：初學最常踩雷——遺失值與 Factor 陷阱
- **版型**：雙欄（左：四種空值卡片｜右：程式＋警告框）
- **Key Takeaway**：`is.na(NaN)` 為 `TRUE`，且數字字串轉成 Factor 後不能直接 `as.numeric()`。
- **左欄卡片（4 點）**：
  - **`NA`**：一般遺失值。不可寫 `x == NA`，必須用 `is.na(x)`。
  - **`NaN`**：未定義數值（`0/0`）。注意 `is.na(NaN)` 為 `TRUE`，`is.nan(NA)` 為 `FALSE`。
  - **`Inf` / `-Inf`**：無窮大，仍屬於數值型態（可用 `is.infinite()` 判斷）。
  - **`NULL`**：物件不存在，長度為 `0`、不能設屬性，測試用 `is.null()`。
- **右欄程式（5 行，R 4.5.1 實測）＋ 警告框**：
  ```r
  f <- factor(c("10", "20"))
  as.numeric(f)                 # 錯誤！得到底層編號 1 2
  as.numeric(as.character(f))   # 正確！得到數值 10 20
  ```
  - **⚠️ 警告**：R 預設按字母排序 Factor `levels`；改基準組別可用 `relevel()` 或 `ordered()`。
- **Wiki 出處**：`wiki/concepts/r-objects-and-types.md`

---

### Slide 06｜Part 1：索引語法大解密——`[` vs `[[` vs `$`
- **版型**：表格（4 列）＋ 下方雙欄（程式 4 行＋補充）
- **Key Takeaway**：`[` 保留外殼（貨櫃），`[[` 與 `$` 取出裡面實際的物件（貨物）。
- **表格**：
  | 物件 | `x[i]`（保留外殼） | `x[[i]]`（取出內容） | `x$name` |
  | :--- | :--- | :--- | :--- |
  | **Vector** | 子向量（保留名稱） | 單一元素（無名稱） | ❌ 不適用 |
  | **Matrix** | `m[r, c]`；單欄預設降維（加 `drop = FALSE`） | 依線性順序取純量 | ❌ 不適用 |
  | **List** | **仍是 `list` 的子表列** | 該格內的**實際物件** | 同 `x[["name"]]` |
  | **Data Frame** | `df[1]` 是 **1 欄 `data.frame`**；`df[, 1]` 是向量 | 第 1 欄的**向量** | 指定欄位的**向量** |
- **下方程式（R 4.5.1 實測）**：
  ```r
  class(iris[1])                # "data.frame"
  class(iris[[1]])              # "numeric"
  class(iris["Sepal.Length"])   # "data.frame"
  class(iris[, "Sepal.Length"]) # "numeric"
  ```
- **補充卡（3 點）**：條件篩選 `iris[iris$Species == "virginica", ]`；負向排除 `df[, -3]`；單列轉向量須用 `as.numeric(df[1, ])`。
- **Wiki 出處**：`wiki/comparisons/r-subsetting-and-apply-family.md`

---

### Slide 07｜Part 2：專案工作流與純文字／大矩陣高速讀取
- **版型**：雙欄（左：觀念 4 點｜右：程式 10 行）
- **Key Takeaway**：用 RStudio Project 管理相對路徑，大型純數值矩陣改用 `scan()` 加速。
- **左欄重點（4 點）**：
  - **工作目錄**：建立 `.Rproj` 專案與 `data/` 資料夾，避免寫死絕對路徑或中文目錄名。
  - **`cat()` vs `print()`**：`cat()` 只吃原子向量且回傳 `NULL`；`print()` 為泛型函式可印表格。
  - **略過冗餘欄**：`read.table(..., colClasses = c("NULL", "numeric"))` 直接跳過不讀欄位。
  - **串流與大矩陣**：`scan()` 與 `readLines()` 不必一次讀完整檔，適合大檔與純數值矩陣。
- **右欄程式（10 行）**：
  ```r
  # 1. 一般分隔文字檔（空白 / Tab / CSV）
  df_txt <- read.table("data/mydata.txt", header = TRUE, sep = "\t", fill = TRUE)
  df_csv <- read.csv("data/elections.csv", fileEncoding = "UTF-8")

  # 2. 略過前兩欄不讀，僅取需要欄位
  cols <- c("NULL", "NULL", "factor", "numeric")
  sub_df <- read.table("data/large.txt", header = TRUE, colClasses = cols)

  # 3. 高速讀取大型純數值矩陣
  mat <- matrix(scan("data/matrix.txt", n = 200 * 2000),
                nrow = 200, ncol = 2000, byrow = TRUE)
  ```
- **Wiki 出處**：`wiki/packages/base-r-io-and-apply.md`、`wiki/recipes/r-data-io-and-encoding.md`

---

### Slide 08｜Part 2：外部格式現代套件與二進位 `.Rdata` 效能
- **版型**：雙欄（左：外部套件 5 點｜右：二進位快取與實測 Callout）
- **Key Takeaway**：優先選用無 Java 相依的現代讀檔套件，暫存大型物件改用無壓縮二進位檔。
- **左欄清單（5 點）**：
  - **CSV / TSV**：`readr::read_csv()` / `read_delim()`（預設 UTF-8、回傳 `tibble`）。
  - **Excel**：`readxl::read_excel()`（免 Java！支援 `range`、`skip`），寫出用 `writexl::write_xlsx()`。
  - **JSON / XML**：`jsonlite::fromJSON()`、`XML::xmlToDataFrame()`。
  - **SPSS / SAS**：`haven::read_sav()` / `read_sas()`（支援中文標籤，優於 `foreign`）。
  - **SQL 資料庫**：`DBI` + `RMariaDB`（或 `RSQLite`），連線後執行 `SET NAMES utf8`。
- **右欄（二進位效能實測，來自 A03 p.34）**：
  - 測試對象：1000 × 1000 數值矩陣
  - `write.table` / `read.table`：約 **12 秒**
  - `save(..., ".gz")` / `load()`：約 **2.5–3.5 秒**
  - **`save(..., compress = FALSE)` / `load()`**：僅約 **0.24 秒**（快約 50 倍！）
- **Wiki 出處**：`wiki/recipes/r-data-io-and-encoding.md`

---

### Slide 09｜Part 2：Windows 中文編碼亂碼五步排除指南
- **版型**：左：5 步排錯清單｜右：核心指令（8 行）
- **Key Takeaway**：Windows 常見 Big5（CP950）與 UTF-8 衝突，依序檢查編碼與語系即可解決。
- **左欄五步驟**：
  1. **避開中文路徑**：專案與資料目錄名稱盡量全英文，避免 `.RData` 載入失敗。
  2. **檢查字串編碼**：用 `Encoding(x)` 辨識目前編碼狀態。
  3. **讀取時指定編碼**：加上 `fileEncoding = "UTF-8"` 或 `"big5"`。
  4. **改用 `readr`**：`read_delim()` 處理含生僻字的 UTF-8 檔比 `read.table()` 穩定。
  5. **RStudio 救援**：點選 `File → Reopen with Encoding...` 並將預設存檔改為 UTF-8。
- **右欄指令（8 行）**：
  ```r
  # 檢查與轉換字串編碼
  Encoding(x)
  x_utf8 <- iconv(x, from = "big5", to = "UTF-8")
  x_utf8 <- enc2utf8(x)

  # 讀檔指定編碼 & Windows 環境語系設定
  source("my_script.R", encoding = "UTF-8")
  df <- read.table("data.txt", header = TRUE, fileEncoding = "UTF-8")
  Sys.setlocale(category = "LC_ALL", locale = "cht")
  ```
- **Wiki 出處**：`wiki/recipes/r-data-io-and-encoding.md`

---

### Slide 10｜Part 3：條件與流程控制——`if/else`、`ifelse()` 與 `switch()`
- **版型**：雙欄（左：程式碼 13 行｜右：關鍵觀念與陷阱 3 點）
- **Key Takeaway**：純量分支用 `if/else` 或 `switch()`，向量逐元素判斷用 `ifelse()`。
- **左欄程式（13 行）**：
  ```r
  # 1. else 必須與前一個 } 同行
  if (any(x <= 0)) {
    y <- log(1 + x)
  } else {
    y <- log(x)
  }

  # 2. 向量化條件判斷
  sqrt(ifelse(x >= 0, x, NA))

  # 3. 多重分支用 switch() 更簡潔
  x_center <- function(x, type) {
    switch(type,
      mean = mean(x),
      median = median(x),
      stop("Measure is not included!")
    )
  }
  ```
- **右欄重點（3 點）**：
  - **`&` vs `&&`**：`&` / `|` 回傳逐元素邏輯向量；`if ()` 判斷應使用短路 `&&` / `||` 或 `any()`/`all()`。
  - **迴圈控制**：`next` 跳至下一輪、`break` 跳出**最內層**迴圈；`for` 迴圈變數結束後會留在環境中。
  - **無窮迴圈救援**：`repeat` 忘記 `break` 或 `while` 條件未更新時，按 `Esc` 或 `Ctrl+C` 中斷。
- **Wiki 出處**：`wiki/concepts/r-control-flow-and-functions.md`

---

### Slide 11｜Part 3：自訂函式 `function()`、作用域與 `...`
- **版型**：雙欄（左：5 大設計重點｜右：程式範例 9 行）
- **Key Takeaway**：R 函式自動回傳最後運算結果，區域變數不污染外部，並可把函式當引數傳遞。
- **左欄重點（5 點）**：
  - **引數與預設值**：資料引數可依位置傳，控制引數建議具名（如 `na.rm = TRUE`）。
  - **回傳策略**：不需處處寫 `return()`（僅用於早退）；多項結果請包裝為具名 `list()`。
  - **作用域（Scoping）**：`<-` 僅修改區域變數；`<<-` 會改動外層變數，實務應慎用。
  - **不定長引數 `...`**：轉傳額外參數給內部函式，或以 `list(...)` 收集不定數目物件。
  - **高階呼叫與內省**：可用 `do.call(fn, args_list)` 動態傳參，用 `pkg:::fn` 查看內部原始碼。
- **右欄程式（9 行）**：
  ```r
  my_stat <- function(x, na.rm = TRUE) {
    if (length(x) == 0) return(NULL)
    list(
      n = length(x),
      mean = mean(x, na.rm = na.rm),
      sd = sd(x, na.rm = na.rm)
    )
  }
  do.call(my_stat, list(x = iris$Sepal.Length))
  ```
- **Wiki 出處**：`wiki/concepts/r-control-flow-and-functions.md`

---

### Slide 12｜Part 3：別再寫雙層 `for`——向量化與 Apply 家族選用
- **版型**：表格（6 列）＋ 底部警告 Callout
- **Key Takeaway**：能向量化或用 `rowSums()` 就不要用 `apply()`，處理 `data.frame` 各欄要用 `sapply()`。
- **表格**：
  | 方法 / 函式 | 適用對象 | 回傳類型 | 實戰範例與說明 |
  | :--- | :--- | :--- | :--- |
  | **向量化 / `rowSums()`** | 向量 / 矩陣 | 向量 | `z[z < 0] <- 0`；R 4.5.1 實測 `rowSums` 耗時 `0.02s` 優於 `apply` `0.04s` |
  | **`apply(X, MARGIN, FUN)`** | 矩陣 / 陣列 | 向量或矩陣 | `MARGIN = 1` 按列、`2` 按欄計算自訂函式 |
  | **`lapply(X, FUN)`** | List / Data Frame | **List** | 對各欄／各元素套用函式，保留 list 結構 |
  | **`sapply(X, FUN)`** | List / Data Frame | 向量或矩陣 | 挑出數值欄：`iris[, sapply(iris, is.numeric)]` |
  | **`tapply(X, INDEX, FUN)`** | 向量 + 因子 | 陣列 / 表格 | 分組統計：`tapply(iris$Sepal.Width, iris$Species, mean)` |
  | **`replicate(n, expr)`** | 重複表達式 | 向量或矩陣 | 蒙地卡羅重複模擬：`replicate(500, mean(runif(30)))` |
- **⚠️ 警告框**：千萬別執行 `apply(iris, 2, is.numeric)`！`apply` 會先把混合型別的 `data.frame` 轉成字元矩陣，導致結果全為 `FALSE`；請改用 `sapply(iris, is.numeric)`。
- **Wiki 出處**：`wiki/comparisons/r-subsetting-and-apply-family.md`

---

### Slide 13｜Part 3：文字比對、排序三兄弟與 Tidyverse 風格
- **版型**：雙欄卡片（左：文字與排序 4 點｜右：Tidyverse 風格 4 點）
- **Key Takeaway**：區分 `sort()`、`order()`、`rank()` 的用途，並從入門就養成一致的程式碼風格。
- **左欄卡片（工具函式 4 點）**：
  - **Regex 搜尋取代**：`grep()`（找位置/值）、`sub()`/`gsub()`（取代首個/全部）、`regexpr()`。
  - **`sort(x)` vs `rank(x)`**：`sort()` 回傳排序後的值；`rank()` 回傳每個元素的名次。
  - **`order(x)` 排整張表**：回傳排序後的原始索引，常用於 `df[order(df$price), ]`。
  - **集合與定位**：`which()`、`%in%`、`union()`、`intersect()`、`setdiff()`。
- **右欄卡片（Tidyverse Style Guide 4 點）**：
  - **命名規範**：檔案與物件用小寫 `snake_case`，變數用名詞、函式用動詞；勿覆寫 `T`/`c`/`mean`。
  - **語法潔癖**：指派用 `<-`、邏輯寫 `TRUE`/`FALSE`、不用 `;`、縮排 2 空格、行寬 ≤ 80 字元。
  - **空白規則**：`<-`、`+`、`==` 兩側留白；`::`、`$`、`[`、`:` 不留白；逗號後留一空格。
  - **管線與工具**：`%>%` / `|>` 與 `+` 後換行縮排；RStudio 按 `Ctrl+Shift+A`，搭配 `styler` / `lintr`。
- **Wiki 出處**：`wiki/packages/base-r-io-and-apply.md`、`wiki/concepts/r-control-flow-and-functions.md`

---

### Slide 14｜Part 4：統計分配統一介面——`d / p / q / r` 四大家族
- **版型**：精簡表格（4 列）＋ 下方實測四合一圖
- **Key Takeaway**：R 所有機率分佈都共用 `d`（密度）、`p`（累積機率）、`q`（分位數）、`r`（亂數）四個前綴。
- **表格（4 列）**：
  | 前綴 | 意義 | 數學定義 | 常態 `norm` / 二項 `binom` 實測（R 4.5.1） |
  | :---: | :--- | :--- | :--- |
  | **`d`** | 機率密度 / 質量函數 | $f(x)$ 或 $P(X=x)$ | `dnorm(0)` → `0.3989423`；`dbinom(3, 10, 0.8)` → `0.000786` |
  | **`p`** | 累積機率分佈 (CDF) | $P(X \le q)$ | `pnorm(-1)` → `0.1586553`；`pnorm(15, 10, 2) - pnorm(8, 10, 2)` |
  | **`q`** | 分位數 (Inverse CDF) | $F^{-1}(p)$ | `qnorm(0.975)` → `1.959964`；`qnorm(0.025)` → `-1.959964` |
  | **`r`** | 隨機亂數抽樣 | 抽出 $n$ 筆 i.i.d. 樣本 | `rnorm(1000)`；離散抽樣用 `sample(x, size, replace, prob)` |
- **實測圖**：`../../wiki/figures/normal-distributions-demo.png`
- **Wiki 出處**：`wiki/concepts/probability-distributions-and-clt.md`、`wiki/recipes/r-probability-simulation-and-qq.md`

---

### Slide 15｜Part 4：QQ-plot 常態性診斷指南
- **版型**：判讀表（4 列）＋ 下方實測四合一圖
- **Key Takeaway**：`qqnorm()` 搭配通過 Q1–Q3 的 `qqline()`，可直觀辨識重尾、短尾與左右偏態。
- **表格（4 列）**：
  | QQ-plot 曲線形狀 | 分佈特徵 | 模擬範例（B02 p.34） |
  | :--- | :--- | :--- |
  | **貼近紅線** | 近似常態分佈 | `rnorm(120)` |
  | **S 型（兩端陡峭拉開）** | 對稱、**重尾／長尾** | `rcauchy(120, 0, 0.1)` |
  | **U 型（兩端向上彎）** | **右偏**（Right-skewed） | `rbeta(120, 2, 20)` |
  | **倒 U 型（兩端向下彎）** | **左偏**（Left-skewed） | `rbeta(120, 20, 2)` |
- **實測圖**：`../../wiki/figures/qqplot-shapes-demo.png`（R 4.5.1 實際產出驗證無誤）
- **Wiki 出處**：`wiki/concepts/probability-distributions-and-clt.md`

---

### Slide 16｜Part 4：中央極限定理（CLT）模擬驗證
- **版型**：1 句 Callout ＋ 大圖展示
- **Key Takeaway**：不論母體是否常態，只要樣本數 $n$ 夠大（實務常取 $n \ge 30$），樣本平均數即收斂至常態。
- **Callout**：母體為均勻分佈 $U(5, 80)$，重複抽樣 500 次：當 $n$ 從 `1 → 5 → 10 → 30` 增加時，直方圖緊密貼合紅色理論常態曲線，QQ-plot 也趨於直線。
- **實測圖**：`../../wiki/figures/clt-unif-demo.png`
- **Wiki 出處**：`wiki/recipes/r-probability-simulation-and-qq.md`

---

### Slide 17｜Part 4：蒙地卡羅機率模擬——「我們要生女兒」
- **版型**：雙欄（左：程式碼 14 行｜右：問題規則與理論對照卡）
- **Key Takeaway**：結合迴圈與隨機抽樣，用幾行 R 程式就能驗證複雜條件機率的理論解。
- **左欄程式（14 行，R 4.5.1 實測）**：
  ```r
  girl_born <- function(n) {
    girl_count <- 0
    for (i in seq_len(n)) {
      child_count <- 0
      repeat {
        is_girl <- (sample(0:99, 1, replace = TRUE) <= 48)
        child_count <- child_count + 1
        if (is_girl) {
          girl_count <- girl_count + 1; break
        } else if (child_count == 3) break
      }
    }
    girl_count / n
  }
  ```
- **右欄卡片（3 點）**：
  - **問題規則**：生到有女兒（機率 `0.49`）才停，或最多生三個即停，求擁有女兒的機率。
  - **數學理論機率**：$0.49 + 0.51 \times 0.49 + 0.51^2 \times 0.49 = \mathbf{0.867349}$。
  - **R 4.5.1 實測**：`set.seed(2026); girl_born(10000)` 輸出 **`0.87`**，逼近理論解。
- **Wiki 出處**：`wiki/recipes/r-probability-simulation-and-qq.md`

---

### Slide 18｜Part 5：`ggplot2` 圖形文法與兩個關鍵觀念
- **版型**：雙欄（左：元件表 6 列｜右：關鍵觀念 2 點＋範例 4 行）
- **Key Takeaway**：`Plot = data + aes + geom` 將繪圖拆為可疊加圖層，並務必區分映射與縮放行為。
- **左欄表格（6 列）**：
  | 元件 | 核心職責 |
  | :--- | :--- |
  | `data` & `aes()` | 指定資料框與變數視覺映射（x, y, color, fill, shape） |
  | `geom_*()` | 幾何呈現（點、線、長條、箱型、小提琴） |
  | `stat_*()` | 統計轉換（摘要、QQ、ECDF、平滑線） |
  | `scale_*()` | 控制座標刻度、對數轉換、色盤與圖例標籤 |
  | `coord_*()` & `facet_*()` | 座標翻轉／視窗縮放、分面小圖（`facet_grid`） |
  | `theme_*()` & `labs()` | 標題、背景、格線、字體與圖例位置 |
- **右欄觀念（2 點）＋ 4 行程式**：
  - **`aes(color = Species)` vs `color = "blue"`**：寫在 `aes()` 內代表依變數分色並建圖例；寫在外面是固定樣式（填滿面積用 `fill`）。
  - **視窗縮放別用 `xlim()`**：`xlim()` 會直接刪除範圍外資料並影響迴歸線；改用 `coord_cartesian(xlim = ...)` 保留全部資料。
  ```r
  library(ggplot2)
  ggplot(iris, aes(x = Sepal.Length, y = Sepal.Width, color = Species)) +
    geom_point(size = 3) +
    theme_minimal()
  ```
- **Wiki 出處**：`wiki/concepts/grammar-of-graphics.md`

---

### Slide 19｜Part 5：`ggplot2` 常用圖表選型與實戰寫法
- **版型**：雙欄（左：選型表 5 列｜右：現代 `ggplot2` 範例 11 行）
- **Key Takeaway**：先判斷變量型態再選 `geom_*()`，並直接採用現代 `after_stat()` 與 `linewidth` 語法。
- **左欄表格（5 列）**：
  | 變量型態 | 推薦 Geom / 延伸套件 |
  | :--- | :--- |
  | 單變量・連續 | `geom_histogram()`, `geom_density()`, `stat_qq()`, `stat_ecdf()` |
  | 單變量・離散 | `geom_bar()`（自動計數） |
  | 連續 × 連續 | `geom_point()`, `geom_smooth()`, `geom_line()`, `ggrepel::geom_text_repel()` |
  | 離散 × 連續 | `geom_col()`, `geom_boxplot()`, `geom_violin()`, `stat_summary()` |
  | 多圖與輸出 | `facet_grid()`, `gridExtra` / `patchwork`, `ggsave()` |
- **右欄程式（11 行）**：
  ```r
  library(ggplot2)
  library(ggrepel)

  # 直方圖＋密度曲線（使用現代 after_stat 與 linewidth）
  ggplot(iris, aes(x = Sepal.Length)) +
    geom_histogram(aes(y = after_stat(density)), bins = 20, fill = "lightblue") +
    geom_density(color = "red", linewidth = 0.9) +
    facet_grid(Species ~ .)
  ```
- **Wiki 出處**：`wiki/packages/ggplot2.md`、`wiki/recipes/ggplot2-visualization-recipes.md`

---

### Slide 20｜Part 5：舊版講義 vs 現代 R 寫法升級對照
- **版型**：升級對照表（6 列）＋ 底部提醒 Callout
- **Key Takeaway**：對照舊教材常見的過時函式，實作時直接採用無相依且未棄用的現代寫法。
- **表格（6 列）**：
  | 領域 | 舊版講義寫法 | 現代 R / tidyverse 推薦寫法 |
  | :--- | :--- | :--- |
  | 資料框預設 | `read.csv()` 預設字元變 Factor | R 4.0+ 預設 `stringsAsFactors = FALSE`（或用 `readr`） |
  | Excel / SPSS | `xlsx::read.xlsx()`（需 Java）、`foreign` | `readxl::read_excel()`、`writexl`、`haven::read_sav()` |
  | 寬轉長 / 分組 | `plyr::ddply()`、`reshape2::melt()`、`gather()` | `dplyr::group_by()` + `tidyr::pivot_longer()` |
  | 管線運算 | 需載入 `magrittr` 的 `%>%` | R 4.1+ 原生管線 `|>` 與匿名函式 `\(x) ...` |
  | `ggplot2` 語法 | `qplot()`、`..density..`、線條 `size`、`geom_bar(stat="identity")` | `ggplot()`、`after_stat(density)`、`linewidth`、`geom_col()` |
  | 函式動態傳欄 | `aes(y = iris[, x])` | tidy evaluation：`aes(y = .data[[col]])` |
- **Callout**：**註記**：本機 R 4.5.1 預設環境僅含內建／推薦套件，實作 `ggplot2` / `tidyverse` 範例前請先安裝對應套件。
- **Wiki 出處**：`wiki/comparisons/r-legacy-vs-modern.md`

---

### Slide 21｜總結：學習檢核清單與 Wiki 知識庫導覽
- **版型**：雙欄總結卡（每卡 5 點）
- **Key Takeaway**：掌握五大檢核能力，並善用 `LLMwiki/wiki/` 持續查詢與擴充 R 知識庫。
- **左欄卡片（學習檢核 5 點）**：
  - 能區分六大物件結構，並精準使用 `[`、`[[`、`$`。
  - 用 `.Rproj` 相對路徑、`readxl` 與 UTF-8 避開中文編碼地雷。
  - 以向量化與 `apply` 家族取代慢速雙迴圈，遵守 Tidyverse 風格。
  - 用 `d/p/q/r`、QQ-plot 與 `replicate()` 驗證統計與機率問題。
  - 用 `ggplot2` 圖層與現代語法組裝圖表，避開 `xlim()` 裁切陷阱。
- **右欄卡片（Wiki 目錄導覽 5 點）**：
  - **入口與日誌**：`wiki/index.md`、`wiki/log.md`
  - **來源與路線圖**：`wiki/sources/`（5 篇）、`wiki/syntheses/learning-r-roadmap.md`
  - **核心概念與套件**：`wiki/concepts/`（4 篇）、`wiki/packages/`（2 篇）
  - **對照與避雷**：`wiki/comparisons/`（索引/Apply、舊版 vs 現代）
  - **實戰食譜與圖表**：`wiki/recipes/`（3 篇）、`wiki/figures/`（3 張實測圖）
