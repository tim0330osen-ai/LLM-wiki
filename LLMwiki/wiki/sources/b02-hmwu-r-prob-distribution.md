---
title: "B02 來源摘要：敘述統計、機率分佈與模擬"
category: source
packages: [base, stats, graphics]
tags: [statistics, probability, distributions, qqplot, clt, simulation]
sources: ["raw/B02-hmwu_R-ProbDistribution.pdf"]
updated: 2026-11-30
---

# B02 來源摘要：敘述統計、機率分佈與模擬

- **原始檔案**：`raw/B02-hmwu_R-ProbDistribution.pdf`（共 48 頁）
- **作者**：吳漢銘（國立政治大學 統計學系）
- **核心主題**：敘述統計量、排列組合、機率分佈與 R 的 `d/p/q/r` 命名體系、QQ-plot 常態性檢定、中央極限定理（CLT）與蒙地卡羅機率模擬。

## 章節脈絡
1. **統計與資料分析流程（p.3–10）**：資料蒐集→預處理→建模→解釋，敘述統計 vs 推論統計、統計模型 vs 機器學習、資料尺度（Nominal / Ordinal / Interval / Ratio）、中心趨勢（平均數/中位數/眾數）與分散程度（四分位距 IQR、變異數/標準差、MAD）。
2. **排列組合與機率基礎（p.11–14, 17–19）**：`combn(x, m)`、`choose(n, k)`、`combinat::permn()`；隨機實驗、樣本空間、事件、隨機變數、PMF（離散）與 PDF（連續）、CDF `F(x) = P(X <= x)`。
3. **R 的統計分配四大家族（p.15–16, 20–31）**：
   - 統一前綴：`d`（密度/質量函數值）、`p`（累積機率 `P(X <= q)`）、`q`（分位數 `F^{-1}(p)`）、`r`（隨機抽樣）。
   - 常見分佈應用場景與實戰：`binom`（二項）、`norm`（常態與六標準差）、`unif`、`gamma`、`beta`、`chisq`、`t`、`f`、`pois`、`cauchy`。
   - 隨機抽樣 `sample(x, size, replace, prob)`。
4. **QQ-plot 常態性視覺診斷（p.32–36）**：`qqnorm()`、`qqline()`（通過第 1 與第 3 四分位數的穩健直線）、`qqplot()` 比較兩組樣本，以及長尾（Cauchy）、短尾（Beta(2,2)）、右偏（Beta(2,20)）、左偏（Beta(20,2)）的形狀判讀與手刻 `my.qqplot()`。
5. **中央極限定理與模擬算機率（p.37–48）**：
   - CLT 概念與二項逼近常態例題（$n=210, p=0.7$）。
   - 均勻分配 $U(5, 80)$ 不同樣本數 $n = 1, 5, 10, 30, 50$ 的抽樣平均直方圖與 QQ-plot 驗證。
   - 「我們要生女兒」蒙地卡羅模擬：`girl.born(n = 10000)` 逼近理論機率 `0.867349`。

## 延伸閱讀
- [機率分佈、QQ-plot 與中央極限定理](../concepts/probability-distributions-and-clt.md)
- [R 機率分佈與模擬實戰食譜](../recipes/r-probability-simulation-and-qq.md)
