# R 語言 LLM Wiki 目錄（Index）

> 本檔案由 LLM 於每次 `ingest`、`query` 回寫或 `lint` 後自動維護，作為查詢知識庫的第一入口。

## Sources（原始素材摘要）
- [A02 來源摘要：R 程式語言的基礎——物件](sources/a02-hmwu-r-object.md) — 變數命名、向量／因子／矩陣／表列／資料框、日期時間與型別轉換（來源數：1｜更新：2026-11-30）
- [A03 來源摘要：資料的輸入與輸出](sources/a03-hmwu-r-data-io.md) — 工作目錄、文字／二進位／Excel／JSON／資料庫 I/O、記憶體與中文編碼（來源數：1｜更新：2026-11-30）
- [A04 來源摘要：R 程式設計（含 R 程式碼風格指引）](sources/a04-hmwu-r-programming.md) — 流程控制、自訂函式、Apply 家族、正規表達式、排序與 Tidyverse Style Guide（來源數：1｜更新：2026-11-30）
- [B02 來源摘要：敘述統計、機率分佈與模擬](sources/b02-hmwu-r-prob-distribution.md) — 敘述統計、排列組合、`d/p/q/r` 統計分佈、QQ-plot、CLT 與蒙地卡羅模擬（來源數：1｜更新：2026-11-30）
- [E03 來源摘要：R 資料視覺化——ggplot2 統計繪圖套件](sources/e03-hmwu-r-ggplot2.md) — Grammar of Graphics、各類統計圖形、配色主題、分面排版與新舊語法提醒（來源數：1｜更新：2026-11-30）

## Concepts（統計與程式概念）
- [R 物件、資料結構與型別系統](concepts/r-objects-and-types.md) — 六大核心物件結構、自動轉型、NA/NaN/Inf/NULL、Factor 陷阱與日期時間物件（來源數：2｜更新：2026-11-30）
- [R 流程控制、函式設計與程式碼風格](concepts/r-control-flow-and-functions.md) — `if/else` vs `ifelse()`、`switch()`、迴圈與向量化、`function()` 作用域與 Tidyverse 規範（來源數：1｜更新：2026-11-30）
- [機率分佈、QQ-plot 與中央極限定理](concepts/probability-distributions-and-clt.md) — `d/p/q/r` 四大家族、QQ-plot 形狀判讀指南與 CLT 數學／抽樣概念（來源數：1｜更新：2026-11-30）
- [圖形文法（Grammar of Graphics）](concepts/grammar-of-graphics.md) — `Plot = data + aes + geom` 七大元件分工、`aes()` 內外差異與不裁切縮放（來源數：1｜更新：2026-11-30）

## Packages（套件與核心物件）
- [Base R 資料讀寫、Apply 家族與文字處理](packages/base-r-io-and-apply.md) — `cat/print/scan/read.table`、`apply` 家族、`grep/sub/which`、`sort/rank/order` 與集合運算（來源數：2｜更新：2026-11-30）
- [ggplot2 套件總覽與生態系](packages/ggplot2.md) — 依變量數量選 Geom、配色 Scale、主題與 `ggrepel`/`gridExtra`/`scales` 等延伸套件（來源數：1｜更新：2026-11-30）

## Recipes（任務型程式碼食譜）
- [R 資料讀寫與中文編碼食譜](recipes/r-data-io-and-encoding.md) — 相對路徑專案、高速讀寫與 `.Rdata`、Excel/JSON/SPSS 讀取與 Big5/UTF-8 亂碼排除（來源數：1｜更新：2026-11-30）
- [R 機率分佈與模擬實戰食譜](recipes/r-probability-simulation-and-qq.md) — 經 R 4.5.1 實測之 `d/p/q/r`、CLT/QQ-plot 驗證圖與 `girl_born` 模擬（來源數：1｜更新：2026-11-30）
- [ggplot2 常用統計圖表食譜](recipes/ggplot2-visualization-recipes.md) — 盒型/小提琴/直方密度/長條/散佈/QQ/ECDF/多線圖之現代 `ggplot2` 範例集（來源數：1｜更新：2026-11-30）

## Comparisons（寫法與方法比較）
- [R 索引語法與 Apply 家族對照](comparisons/r-subsetting-and-apply-family.md) — `[` vs `[[` vs `$` 跨物件對照，以及向量化、`rowSums` 與各 `apply` 函式選用指南（來源數：2｜更新：2026-11-30）
- [舊版與現代 R 寫法對照（Legacy vs Modern R）](comparisons/r-legacy-vs-modern.md) — 彙整 R 4.x、`readxl`/`haven`、`dplyr`/`tidyr` 與 `ggplot2 3.4+` 的現代替代寫法（來源數：4｜更新：2026-11-30）

## Syntheses（提問沉澱與專題總結）
- [學習 R 語言完整學習路徑（Synthesis）](syntheses/learning-r-roadmap.md) — 整合 A02–E03 五大模組的「學習 R 語言」五階段知識地圖與簡報內容骨架（來源數：5｜更新：2026-11-30）
