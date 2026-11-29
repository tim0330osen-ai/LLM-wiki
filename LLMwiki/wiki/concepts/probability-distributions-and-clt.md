---
title: "機率分佈、QQ-plot 與中央極限定理"
category: concept
packages: [base, stats, graphics]
tags: [probability, distributions, qqplot, clt, normal, binomial, simulation]
sources: ["raw/B02-hmwu_R-ProbDistribution.pdf"]
updated: 2026-11-30
---

# 機率分佈、QQ-plot 與中央極限定理

本頁整理統計分析中機率分佈在 R 的統一介面、透過 QQ-plot 診斷常態性的方法，以及中央極限定理（CLT）的模擬驗證原理。

## 1. R 統計分佈的 `d / p / q / r` 四大家族

在 R 的 `stats` 套件中，所有內建機率分佈都有一致的命名規則 `<prefix><dist>()`：

| 前綴 | 意義 | 數學定義 | 常用範例（以常態 `norm` / 二項 `binom` 為例） |
| :--- | :--- | :--- | :--- |
| **`d`** | 機率密度 / 質量函數（PDF / PMF） | $f(x)$ 或 $P(X = x)$ | `dnorm(0)`, `dbinom(3, size = 10, prob = 0.8)` |
| **`p`** | 累積機率分佈函數（CDF） | $F(q) = P(X \le q)$ | `pnorm(-1)`, `pbinom(3, 10, 0.8)` |
| **`q`** | 分位數函數（Inverse CDF） | $F^{-1}(p) = x$ | `qnorm(0.975)`（$\approx 1.96$）, `qbinom(0.1208, 10, 0.8)` |
| **`r`** | 隨機亂數生成 | 抽取 $n$ 筆獨立樣本 | `rnorm(100, mean = 10, sd = 2)`, `rbinom(10, 10, 0.5)` |

### 常見分佈與典型應用
- **Normal (`norm`)**：線性疊加誤差、抽樣平均漸近分佈（參數 `mean`, `sd`，注意是標準差而非變異數）。
- **Binomial (`binom`)**：固定試驗次數 `size` 中成功次數（參數 `size`, `prob`）。
- **Uniform (`unif`)**、**Poisson (`pois`)**、**Exponential (`exp`)**、**Gamma (`gamma`)**、**Beta (`beta`)**、**Chi-squared (`chisq`)**、**Student's t (`t`)**、**F (`f`)**。

---

## 2. QQ-plot（分位數－分位數圖）診斷常態性

### 為什麼不用 45 度對角線？
`qqnorm(x)` 將樣本分位數（縱軸）對上標準常態 $N(0, 1)$ 的理論分位數（橫軸）。由於樣本本身可能有任意平均數 $\mu$ 與標準差 $\sigma$，應搭配 **`qqline(x)`** 繪製通過第 1 四分位數（Q1）與第 3 四分位數（Q3）的直線（相較於使用樣本平均與標準差更不受極端值影響，具穩健性）。

### 形狀判讀指南
- **貼近直線**：樣本近似常態分佈。
- **S 型彎曲（兩端偏離方向相反）**：對稱但尾巴厚度不同——兩端呈陡峭拉開代表**重尾／長尾**（如 Cauchy），兩端平緩貼邊代表**輕尾／短尾**（如 `Beta(2, 2)`）。
- **U 型或倒 U 型彎曲**：分佈**偏態（Skewed）**——向上彎代表右偏（如 `Beta(2, 20)`），向下彎代表左偏（如 `Beta(20, 2)`）。

---

## 3. 中央極限定理（Central Limit Theorem, CLT）

從平均數為 $\mu$、變異數為 $\sigma^2 > 0$ 的**任意母體**抽出樣本數為 $n$ 的簡單隨機樣本，當 $n$ 夠大時（實務常以 $n \ge 30$ 為經驗門檻），樣本平均數 $\bar{X}_n$ 的抽樣分佈會近似常態分佈：

$$\bar{X}_n \;\dot{\sim}\; N\!\left(\mu,\; \frac{\sigma^2}{n}\right), \qquad Z_n = \frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} \xrightarrow{d} N(0, 1)$$

- 若母體本身即為常態分佈，不論 $n$ 大小，$\bar{X}_n$ 皆精確服從常態分佈。
- 透過 R 模擬（例如從均勻分配 $U(5, 80)$ 重複抽樣 500 次，比較 $n = 1, 5, 10, 30$）可直觀看到直方圖從平坦逐漸收斂為鐘形，QQ-plot 從彎曲收斂至貼合直線。

## 來源與實作
- 來源：[B02 敘述統計、機率分佈與模擬](../sources/b02-hmwu-r-prob-distribution.md)
- 實戰：[R 機率分佈與模擬實戰食譜](../recipes/r-probability-simulation-and-qq.md)
