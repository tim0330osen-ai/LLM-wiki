# 簡報大綱（Outline）：學習 R 語言

- **Topic ID**：`learning-r`
- **目標受眾**：R 語言與統計軟體學習者（兼顧入門建立觀念與實作速查）
- **預計頁數**：21 頁（16:9 簡報室規格）
- **產出階段**：Stage 1（`Node 1: retrieve_wiki` → `Gate 1` → `Node 2: generate_outline` → `Gate 2a`）
- **人工確認狀態**：⏳ **等待 Gate 2b 審核**（確認後才會進入 Stage 2 產出 `storyboard.md`）

---

## Gate 1：Wiki 覆蓋度檢查結果
- **已檢索來源目錄**：`wiki/index.md`（共 17 篇 Wiki 頁面，完整涵蓋 A02、A03、A04、B02、E03）
- **既有實測圖表**：
  - `wiki/figures/normal-distributions-demo.png`
  - `wiki/figures/clt-unif-demo.png`
- **建議補充圖表（可於 Stage 2 用 Rscript 產出）**：
  - `wiki/figures/qqplot-shapes-demo.png`（展示常態、長尾、右偏、左偏四種 QQ-plot 形狀對照，對應 B02 p.34）

---

## 逐頁大綱規劃（共 21 頁）

### 導論（Slides 1–2）
| 頁碼 | 標題 | 單頁核心訊息（1 Focus） | 預計版型 | Wiki 出處 |
| :---: | :--- | :--- | :--- | :--- |
| 01 | 學習 R 語言：從物件基礎到統計視覺化 | 簡報定位與五大模組總覽 | Cover 封面 | [learning-r-roadmap.md](../../wiki/syntheses/learning-r-roadmap.md) |
| 02 | 五階段學習路線圖 | 建立從物件、I/O、程式、機率到視覺化的學習順序 | 5 欄步驟卡 | [learning-r-roadmap.md](../../wiki/syntheses/learning-r-roadmap.md) |

### Part 1：R 的物件世界（Slides 3–6｜A02）
| 頁碼 | 標題 | 單頁核心訊息（1 Focus） | 預計版型 | Wiki 出處 |
| :---: | :--- | :--- | :--- | :--- |
| 03 | R 六大核心資料結構總覽 | 掌握 Vector / Factor / Matrix / Array / List / Data Frame 差異與內省指令 | 表格 + Callout | [r-objects-and-types.md](../../wiki/concepts/r-objects-and-types.md) |
| 04 | 向量轉型、序列優先權與日期物件 | 理解自動向上轉型、`:` 運算優先權與 `Date` / `POSIXct` / `ts` | 雙欄（程式 + 重點） | [r-objects-and-types.md](../../wiki/concepts/r-objects-and-types.md) |
| 05 | 初學最常踩雷：遺失值與 Factor 陷阱 | 分清 `NA`/`NaN`/`Inf`/`NULL` 並避開 Factor 直接轉數值的錯誤 | 雙欄卡片 + 警告框 | [r-objects-and-types.md](../../wiki/concepts/r-objects-and-types.md) |
| 06 | 索引語法大解密：`[` vs `[[` vs `$` | 用「貨櫃 vs 貨物」對照不同物件的索引回傳型別 | 表格 + `iris` 實測 | [r-subsetting-and-apply-family.md](../../wiki/comparisons/r-subsetting-and-apply-family.md) |

### Part 2：資料進出與中文編碼排錯（Slides 7–9｜A03）
| 頁碼 | 標題 | 單頁核心訊息（1 Focus） | 預計版型 | Wiki 出處 |
| :---: | :--- | :--- | :--- | :--- |
| 07 | 專案工作流與純文字／大矩陣高速讀取 | 以 RStudio Project 管理相對路徑，並依資料量選用 `read.table` 與 `scan` | 雙欄（觀念 + 程式） | [base-r-io-and-apply.md](../../wiki/packages/base-r-io-and-apply.md)、[r-data-io-and-encoding.md](../../wiki/recipes/r-data-io-and-encoding.md) |
| 08 | 外部格式現代套件與二進位 `.Rdata` 效能 | 選對 `readr`/`readxl`/`haven`/`DBI`，了解無壓縮 `.Rdata` 的速度優勢 | 雙欄（清單 + 實測對比） | [r-data-io-and-encoding.md](../../wiki/recipes/r-data-io-and-encoding.md) |
| 09 | Windows 中文編碼亂碼五步排除指南 | 從英文路徑、`iconv`/`enc2utf8`、`readr` 到 `Sys.setlocale` 的標準排錯順序 | 步驟卡 + 指令對照 | [r-data-io-and-encoding.md](../../wiki/recipes/r-data-io-and-encoding.md) |

### Part 3：程式設計、向量化與風格指引（Slides 10–13｜A04）
| 頁碼 | 標題 | 單頁核心訊息（1 Focus） | 預計版型 | Wiki 出處 |
| :---: | :--- | :--- | :--- | :--- |
| 10 | 條件與流程控制：`if/else`、`ifelse()` 與 `switch()` | 掌握 `else` 換行位置陷阱、`&` vs `&&` 與向量化條件 | 雙欄（程式 + 重點） | [r-control-flow-and-functions.md](../../wiki/concepts/r-control-flow-and-functions.md) |
| 11 | 自訂函式 `function()`、作用域與 `...` | 理解區域變數 vs `<<-`、預設／多值回傳與 `do.call()` | 雙欄卡片 + 範例 | [r-control-flow-and-functions.md](../../wiki/concepts/r-control-flow-and-functions.md) |
| 12 | 別再寫雙層 `for`：向量化與 Apply 家族選用 | 依輸入與輸出型別挑選 `apply`/`lapply`/`sapply`/`tapply`/`replicate` 及避開 `apply(iris)` 地雷 | 表格 + 警告框 | [r-subsetting-and-apply-family.md](../../wiki/comparisons/r-subsetting-and-apply-family.md) |
| 13 | 文字比對、排序三兄弟與 Tidyverse 風格 | 區分 `sort`/`order`/`rank`，並建立可讀性高的 R 程式碼風格 | 雙欄卡片 | [base-r-io-and-apply.md](../../wiki/packages/base-r-io-and-apply.md)、[r-control-flow-and-functions.md](../../wiki/concepts/r-control-flow-and-functions.md) |

### Part 4：統計分佈、QQ-plot 與模擬（Slides 14–17｜B02）
| 頁碼 | 標題 | 單頁核心訊息（1 Focus） | 預計版型 | Wiki 出處 |
| :---: | :--- | :--- | :--- | :--- |
| 14 | 統計分配統一介面：`d / p / q / r` 四大家族 | 用一致前綴操作密度、CDF、分位數與隨機抽樣（附常態四合一實測圖） | 精簡表 + 實測大圖 | [probability-distributions-and-clt.md](../../wiki/concepts/probability-distributions-and-clt.md)、`wiki/figures/normal-distributions-demo.png` |
| 15 | QQ-plot 常態性診斷指南 | 理解 Q1–Q3 `qqline()` 與四種常態／偏態／長短尾曲線判讀 | 判讀表 + 實測圖（可補製 `qqplot-shapes-demo.png`） | [probability-distributions-and-clt.md](../../wiki/concepts/probability-distributions-and-clt.md) |
| 16 | 中央極限定理（CLT）模擬驗證 | 從 $U(5, 80)$ 親眼看見 $n = 1 \to 30$ 如何收斂至鐘形常態 | 1 句重點 + 實測大圖 | [r-probability-simulation-and-qq.md](../../wiki/recipes/r-probability-simulation-and-qq.md)、`wiki/figures/clt-unif-demo.png` |
| 17 | 蒙地卡羅機率模擬：「我們要生女兒」 | 用 `repeat` ＋ `sample()` 模擬條件機率並對照理論解 `0.8673` | 程式 + 結果對照卡 | [r-probability-simulation-and-qq.md](../../wiki/recipes/r-probability-simulation-and-qq.md) |

### Part 5：圖形文法、現代 R 升級與總結（Slides 18–21｜E03 & 跨單元）
| 頁碼 | 標題 | 單頁核心訊息（1 Focus） | 預計版型 | Wiki 出處 |
| :---: | :--- | :--- | :--- | :--- |
| 18 | `ggplot2` 圖形文法與兩個關鍵觀念 | 掌握 `data + aes + geom` 與 `aes()` 內外差異、`coord_cartesian()` 不裁切縮放 | 元件表 + 觀念卡 | [grammar-of-graphics.md](../../wiki/concepts/grammar-of-graphics.md) |
| 19 | `ggplot2` 常用圖表選型與實戰寫法 | 依變量數量挑 Geom 並掌握現代 `after_stat()` / `linewidth` / `ggrepel` 範例 | 選型表 + 程式 | [ggplot2.md](../../wiki/packages/ggplot2.md)、[ggplot2-visualization-recipes.md](../../wiki/recipes/ggplot2-visualization-recipes.md) |
| 20 | 舊版講義 vs 現代 R 寫法升級對照 | 避開已棄用寫法，對照 R 4.x、`readxl`/`haven`、`pivot_longer`、`ggplot2 3.4+` | 升級對照表 | [r-legacy-vs-modern.md](../../wiki/comparisons/r-legacy-vs-modern.md) |
| 21 | 學習檢核清單與 Wiki 知識庫導覽 | 自我檢核五階段核心能力並快速定位所有 Wiki 頁面 | 雙欄總結卡 | [learning-r-roadmap.md](../../wiki/syntheses/learning-r-roadmap.md)、[index.md](../../wiki/index.md) |

---

## Gate 2a：大綱自動檢查紀錄
- [x] **邏輯連貫性**：依「物件 → I/O → 程式與向量化 → 機率模擬 → 視覺化 → 現代寫法與總結」遞進，無跳躍。
- [x] **單頁單一焦點**：將原本較擠的「舊版升級＋總結」拆分為 Slide 20 與 Slide 21，且物件基礎拆為「結構、轉型/日期、遺失值/Factor 陷阱、索引」4 頁，避免超過密度紅線。
- [x] **Wiki 依據完整**：全部 21 頁皆明確對應至 `wiki/` 既有頁面與圖表。
