---
title: "R 機率分佈與模擬實戰食譜"
category: recipe
packages: [base, stats, graphics]
tags: [probability, dnorm, pnorm, qnorm, rnorm, qqplot, clt, simulation]
sources: ["raw/B02-hmwu_R-ProbDistribution.pdf"]
updated: 2026-11-30
---

# R 機率分佈與模擬實戰食譜

所有範例皆僅使用內建 `base` / `stats` / `graphics`，並已於本機 R 4.5.1 實測通過。

---

## 1. 常態與二項分配 `d / p / q / r` 實測

```r
# 標準常態 N(0, 1)
dnorm(0)          # 0.3989423（x = 0 的機率密度）
pnorm(-1)         # 0.1586553（P(Z <= -1)）
qnorm(0.975)      # 1.959964 （97.5% 分位數）

# 一般常態 X ~ N(mean = 10, sd = 2)：計算 P(8 <= X <= 15)
pnorm(15, mean = 10, sd = 2) - pnorm(8, mean = 10, sd = 2)  # 0.8351351

# 二項分配 X ~ B(10, 0.8)
dbinom(3, size = 10, prob = 0.8)                           # P(X = 3) = 0.000786432
pbinom(3, 10, 0.8) - pbinom(2, 10, 0.8)                    # 同上
```

![常態分佈 dnorm/pnorm/qnorm/rnorm 四合一圖](../figures/normal-distributions-demo.png)

### QQ-plot 四種形狀判讀實測圖（B02 p.34）

```r
set.seed(2026)
par(mfrow = c(1, 4), mar = c(4, 4, 3, 1))
qqnorm(rnorm(120), main = "Normal"); qqline(rnorm(120), col = "red")
qqnorm(rcauchy(120, 0, 0.1), main = "Long-Tail", ylim = c(-2, 2)); qqline(rcauchy(120, 0, 0.1), col = "red")
qqnorm(rbeta(120, 2, 20), main = "Right-Skewed"); qqline(rbeta(120, 2, 20), col = "red")
qqnorm(rbeta(120, 20, 2), main = "Left-Skewed"); qqline(rbeta(120, 20, 2), col = "red")
```

![QQ-plot 常態與偏態長尾四合一圖](../figures/qqplot-shapes-demo.png)

---

## 2. 中央極限定理（CLT）與 QQ-plot 驗證

以均勻分配 $U(5, 80)$ 為母體，重複抽樣 500 次並比較不同樣本數 $n \in \{1, 5, 10, 30\}$ 下樣本平均的直方圖與常態 QQ-plot：

```r
set.seed(12345)
par(mfrow = c(2, 4), mar = c(4, 4, 3, 1))

for (n_s in c(1, 5, 10, 30)) {
  samp_mean <- replicate(500, mean(runif(n_s, 5, 80)))
  hist(samp_mean, breaks = 22, freq = FALSE, col = "#bfdbfe", border = "white",
       main = paste0("U(5,80), n = ", n_s), xlab = "Sample Mean", ylab = "Density")
  curve(dnorm(x, mean = 42.5, sd = sqrt((80 - 5)^2 / (12 * n_s))),
        add = TRUE, col = "#dc2626", lwd = 2)
}

for (n_s in c(1, 5, 10, 30)) {
  samp_mean <- replicate(500, mean(runif(n_s, 5, 80)))
  qqnorm(samp_mean, main = paste0("Normal Q-Q (n = ", n_s, ")"),
         pch = 16, cex = 0.6, col = "#1e40af")
  qqline(samp_mean, col = "#dc2626", lwd = 2)
}
```

![中央極限定理模擬驗證與 QQ-plot](../figures/clt-unif-demo.png)

可明顯觀察到：當 $n = 1$ 時抽樣分佈為平坦的均勻分配（QQ-plot 兩端明顯彎曲）；隨著 $n$ 增至 $30$，直方圖緊密貼合紅色理論常態曲線，QQ-plot 也幾乎落於直線之上。

---

## 3. 蒙地卡羅機率模擬：「我們要生女兒」

情境：一對夫婦生小孩直到有女兒（機率 $0.49$）才停，或最多生三個即停止，求最終擁有女兒的機率。
- 理論值：$0.49 + 0.51 \times 0.49 + 0.51^2 \times 0.49 = 0.867349$。

```r
girl_born <- function(n) {
  girl_count <- 0
  for (i in seq_len(n)) {
    child_count <- 0
    repeat {
      rn <- sample(0:99, 1, replace = TRUE)
      is_girl <- (rn <= 48)
      child_count <- child_count + 1
      if (is_girl) {
        girl_count <- girl_count + 1
        break
      } else if (child_count == 3) {
        break
      }
    }
  }
  girl_count / n
}

set.seed(2026)
girl_born(10000)  # R 4.5.1 實測輸出：0.87（極接近理論值 0.867349）
```

## 來源與延伸
- 來源：[B02 敘述統計、機率分佈與模擬](../sources/b02-hmwu-r-prob-distribution.md)
- 概念：[機率分佈、QQ-plot 與中央極限定理](../concepts/probability-distributions-and-clt.md)
