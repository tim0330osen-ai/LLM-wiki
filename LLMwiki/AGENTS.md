# R 語言 LLM Wiki 維護規範（AGENTS.md）

本專案是一個採用 **Karpathy LLM Wiki** 模式建立的 **R 語言個人知識庫**，結合「課程／統計軟體學習筆記」與「R 語言工具書與語法百科」雙重目標，並以 **RStudio** 作為主要閱讀與瀏覽介面。

---

## 1. 核心定位與語言風格

- **知識庫定位**：
  1. **課程與統計學習筆記**：統計理論、假設檢定、迴歸分析、模型診斷、課堂講義重點與解題實作。
  2. **R 語言工具書與百科**：核心資料結構、常用套件（如 `tidyverse`、`data.table`、`ggplot2`）、任務型食譜（Recipes）、寫法比較與除錯指南。
- **語言規範**：
  - 內文以**繁體中文**撰寫。
  - R 函式名稱、套件名稱、程式碼識別字與核心英文專有名詞（如 `data.frame`、`tibble`、`factor`、Formula、NSE、ANOVA、p-value）**保留英文**。
- **R 方言原則**：不限單一方言，依情境對照 `base R`、`tidyverse` 與 `data.table`，明確說明各自適用場景與差異。

---

## 2. 三層目錄架構（絕對邊界）

專案根目錄為 `LLMwiki/`，分為三層：

### 第一層：Raw Sources（不可變原始區）
- `raw/`：存放文字與程式碼類原始素材（講義 `.md`、網頁剪藏、`.R`、`.Rmd`、`.qmd`）。
- `asset/`：存放原始素材附帶的圖片、PDF 講義／書籍、以及資料檔（`.csv`、`.rds`、`.xlsx` 等）。
- **鐵律**：`raw/` 與 `asset/` 為單一事實來源（Source of Truth），**LLM 僅可讀取，絕對禁止修改、重新命名、移動或刪除裡面的任何檔案。**

### 第二層：The Wiki（LLM 維護的知識層：`wiki/`）
所有整理、摘要、交叉連結與實測結果皆存放在 `wiki/` 下，由 LLM 負責建立與持續維護：
- `wiki/index.md`：全站內容目錄（按分類條列頁面連結、一行摘要、來源數與更新日期）。
- `wiki/log.md`：只增不減（append-only）的時間軸紀錄，記錄每次 `ingest`、`query`、`lint` 等操作。
- `wiki/sources/`：每份 `raw/` 或 `asset/` 原始資料對應的來源摘要頁。
- `wiki/concepts/`：統計與程式概念頁（例如 Tidy Data、Formula 語法、Factor、迴歸假設與診斷）。
- `wiki/packages/`：套件與核心物件／函式頁（例如 `dplyr`、`ggplot2`、`data.frame`）。
- `wiki/recipes/`：任務導向的可執行程式碼食譜（例如「分組摘要」、「寬長表轉換」、「遺漏值處理」）。
- `wiki/comparisons/`：寫法與方法比較頁（例如 `base R` vs `tidyverse` vs `data.table`、`apply` vs `purrr`）。
- `wiki/syntheses/`：由日常 **Query** 問答沉澱而成的深度整合分析、踩雷紀錄與專題總結。
- `wiki/figures/`：由 LLM 透過 `Rscript` 驗證繪圖程式後輸出的圖表（供 Wiki 頁面嵌入），**不寫入根目錄的 `asset/`**。

### 第三層：The Schema（規範層：`AGENTS.md`）
- 本檔案定義所有結構與工作流；當累積更多 R 素材或發現更好分類方式時，由使用者與 LLM 共同修訂。
- 本專案**不使用 Git**，請直接維護檔案與 `wiki/log.md` 的變更紀錄。

---

## 3. RStudio 友善格式與撰寫規範

### 3.1 連結與 Frontmatter（配合 RStudio 直接閱讀）
- **禁止使用 `[[Wikilink]]`**：因為主要在 RStudio 中直接閱讀 Markdown，**一律使用標準 Markdown 相對路徑連結**（例如 `[dplyr 套件](../packages/dplyr.md)` 或 `[Tidy Data](../concepts/tidy-data.md)`），確保在 RStudio、編輯器與其他 Markdown 檢視器都能直接點擊跳轉。
- **檔名規範**：Wiki 頁面檔名統一使用小寫英文、數字與連字號（kebab-case，例如 `linear-regression-diagnostics.md`、`pivot-longer-wider.md`），避免空白與特殊符號造成路徑問題。
- **標準 YAML Frontmatter**：每篇內容頁（`index.md` 與 `log.md` 除外）頂部附上精簡 YAML：
  ```yaml
  ---
  title: "頁面標題"
  category: concept # source | concept | package | recipe | comparison | synthesis
  packages: [dplyr, tidyr]
  tags: [data-wrangling, tidyverse]
  sources: ["raw/example.md"]
  updated: 2026-11-29
  ---
  ```

### 3.2 R 程式碼與版本規範
- **明確宣告套件**：所有可執行範例區塊使用 ```` ```r ````，並在需要非 `base` 套件時於開頭明確列出 `library(...)`。
- **區分過時與現代寫法**：提及已棄用或被取代的函式（如 `gather()`/`spread()`、`aes_string()`、`plyr::ddply()`）時，必須明確標註「已過時（superseded / deprecated）」並提供現代替代寫法（如 `pivot_longer()`/`pivot_wider()`）。
- **實測驗證（Verification with Rscript）**：
  - 寫入包含關鍵統計計算、資料轉換或繪圖的 R 範例前，**優先於本機實際執行驗證**，確認無語法或執行錯誤。
  - 優先呼叫 `Rscript`；若未加入環境變數 `PATH`，使用安裝路徑 `"C:\Program Files\R\R-4.5.1\bin\Rscript.exe"`。
  - 驗證時優先使用內建資料集（`mtcars`、`iris`、`airquality`）或最小自建資料框（`reprex`）。若需將產出圖表嵌入筆記，存至 `wiki/figures/<figure-name>.png` 並以相對路徑引用（如 `![圖表說明](../figures/example.png)`）。

### 3.3 多格式原始素材讀取原則
- **`.md` / `.R` / `.Rmd` / `.qmd`**：直接讀取文本與程式碼區塊，保留程式執行順序與教學脈絡。
- **`.pdf` 與圖片（`asset/` 中）**：讀取文字內容並於需要時檢視關鍵圖表；引用時標明原始檔名與頁數／章節。
- **`.csv` / `.rds` / `.xlsx` 等資料檔**：只能以唯讀方式透過 `Rscript` 檢視結構（如 `str()`、`names()`、`head()`、`summary()`），嚴禁修改原檔。

---

## 4. 核心工作流（Operations）

### 4.1 Query（提問、合成與知識沉澱 — 核心日常流程）
使用者提問時，依序執行以下步驟：
1. **先讀目錄再鑽取**：必先讀取 `wiki/index.md` 找出相關頁面，再讀取對應的 `wiki/` 檔案；僅在需要核對原文數據或程式碼細節時，才回頭查閱 `raw/` 或 `asset/`。
2. **附引用作答**：給出結構化回答，並附上參考到的 Wiki 頁面相對路徑連結；若回答包含新的 R 程式碼解法，先以 `Rscript` 實測無誤後再提供。
3. **主動評估沉澱回寫**：回答完成後，判斷該次問答是否產生了可累積的知識（例如：跨套件寫法對照、容易混淆的統計假設釐清、實用的除錯食譜、分析模板）。
   - 若具長期價值，主動向使用者建議（或依指示直接執行）將結論整理成新頁面存入 `wiki/syntheses/`（或歸類至 `comparisons/`、`recipes/`），同時補齊相關頁面的交叉連結，並更新 `wiki/index.md` 與 `wiki/log.md`。

### 4.2 Ingest（匯入新原始資料）
當使用者新增素材到 `raw/` 或 `asset/` 並要求整理時：
1. 完整讀取目標原始資料（不可改動原檔）。
2. 若為單份重要來源且使用者未要求全自動，先簡述核心重點與預計更新的頁面清單以確認方向；若使用者要求直接整理或批次匯入，則直接執行並於結束時彙整所有變更檔案。
3. 在 `wiki/sources/` 建立該來源的摘要頁。
4. 跨頁整合：建立或更新相關的 `concepts/`、`packages/`、`recipes/`、`comparisons/` 頁面，並加上雙向相對連結。若新資料與舊筆記有衝突或補充，明確標註差異與更新依據。
5. 更新 `wiki/index.md`，並在 `wiki/log.md` 尾端追加一筆紀錄。

### 4.3 Lint（知識庫健康檢查）
當使用者要求對 Wiki 做健康檢查（Lint）時，檢查以下項目並提出修補建議（或直接修復）：
1. **結構與連結**：找出沒有任何連入連結的孤兒頁（orphan pages）、失效的相對路徑連結，以及 `wiki/index.md` 與實際檔案不一致之處。
2. **內容一致性**：檢查頁面間是否存在矛盾的統計解釋或衝突建議，以及僅被多次提及卻尚未獨立成頁的重要概念。
3. **R 語言專屬檢查**：
   - 是否存在未標註現代替代方案的過時寫法（deprecated / superseded functions）。
   - `recipes/` 或關鍵 `packages/` 頁面是否缺少 `library(...)` 宣告或可獨立執行的最小範例。
   - 重要概念之間是否缺少對照頁（例如 `base R` vs `tidyverse`）。
4. 將 Lint 檢查摘要記錄至 `wiki/log.md`。

---

## 5. `index.md` 與 `log.md` 格式規範

### `wiki/index.md`
- 依分類分節（Sources / Concepts / Packages / Recipes / Comparisons / Syntheses）。
- 每條目格式：`- [頁面標題](分類資料夾/檔名.md) — 一行核心摘要（來源數：N｜更新：YYYY-MM-DD）`。

### `wiki/log.md`
- 採 append-only 格式，每筆紀錄必須以固定前綴開頭，方便日後用 `grep` / `rg` 檢索：
  ```markdown
  ## [YYYY-MM-DD] <ingest|query|lint|init> | <簡短標題>
  - **操作說明**：...
  - **新增頁面**：...
  - **更新頁面**：...
  ```
