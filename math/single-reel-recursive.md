
# Mathematical Model: Single-Reel Set with Recursive Free Spins and Exact Trigger Covariance

This document defines the exact closed-form equations for calculating the Expected Value ($EV$ / $RTP$) and Total Variance ($DX$) of a slot machine utilizing a **single reel set** and **recursive free spins** with a bonus multiplier $m$.

The model explicitly accounts for the covariance between the payout of a triggering spin (such as high scatter payouts on 4- or 5-scatter triggers) and the resulting free spin series via the counter $S_{tf}$.

---

## 1. Combinatorial Scope & Accumulated Counters

### Full Search Space

For a 5-reel slot with reel strip lengths $\{r_1, r_2, r_3, r_4, r_5\}$, the total number of reel combinations is:

$$N = r_1 \cdot r_2 \cdot r_3 \cdot r_4 \cdot r_5$$

### Accumulated Counters from Full Combinatorial Search

Let $x_n$ denote the total line and scatter payout on combination $n \in \{1 \dots N\}$, and $k_n \in \{0, L_3, L_4, L_5\}$ denote the initial free spins awarded on combination $n$:

* **$S$**: Total sum of payouts across all $N$ combinations:

$$S = \sum_{n=1}^{N} x_n$$

* **$Q$**: Sum of squared payouts across all $N$ combinations:

$$Q = \sum_{n=1}^{N} x_n^2$$

* **$C_{fg}$**: Total count of combinations triggering a free spin series.
* **$C_{fs}$**: Total count of initial free spins awarded across all trigger events:

$$C_{fs} = \sum_{n=1}^{N} k_n$$

* **$Q_{fs}$**: Sum of squared initial free spin series lengths across all trigger events:

$$Q_{fs} = \sum_{n=1}^{N} k_n^2$$

* **$S_{tf}$** *(Sum of Trigger Freespins)*: Sum of products of the triggering spin payout and the awarded free spin length across all combinations:

$$S_{tf} = \sum_{n=1}^{N} x_n \cdot k_n$$

---

## 2. Base Spin Statistics (Single Spin)

* **Base Spin Expected Value ($\mu$):**

$$\mu = \frac{S}{N}$$

* **Base Spin Variance ($D$):**

$$D = \frac{Q}{N} - \mu^2$$

---

## 3. Recursive Free Spins Parameters

Let $K$ be the discrete random variable representing the initial number of free spins awarded on a single spin:

* **Bonus Hit Rate ($HR_{fg}$):**

$$HR_{fg} = \frac{C_{fg}}{N}$$

* **Expected Initial Free Spins ($E[K]$):**

$$E[K] = \frac{C_{fs}}{N}$$

* **Second Moment of Initial Free Spins ($E[K^2]$):**

$$E[K^2] = \frac{Q_{fs}}{N}$$

* **Variance of Initial Free Spins ( $\text{Var}(K)$ ):**

$$\text{Var}(K) = E[K^2] - (E[K])^2 = \frac{Q_{fs}}{N} - \left(\frac{C_{fs}}{N}\right)^2$$

* **Recursive Free Spin Ratio ($q$):** Total expected free spins generated per paid spin (converging under $E[K] < 1$):

$$q = \frac{E[K]}{1 - E[K]} = \frac{C_{fs}}{N - C_{fs}}$$

* **Variance of Total Free Spins Series Length ( $\text{Var}(N_{fg})$ ):**

$$\text{Var}(N_{fg}) = \frac{\text{Var}(K)}{(1 - E[K])^3}$$

---

## 4. Exact Trigger-to-Payout Covariance ($C_{XK}$)

Because triggering combinations (e.g., 4 or 5 scatters) frequently award substantial direct payouts alongside free spins, the spin payout $X$ and the awarded free spin length $K$ are correlated.

Using $S_{tf}$, the exact covariance between a single spin's payout $X$ and its awarded free spin length $K$ is:

$$C_{XK} = \text{Cov}(X, K) = E[X \cdot K] - E[X] \cdot E[K] = \frac{S_{tf}}{N} - \mu \cdot E[K]$$

---

## 5. Total Expected Value ($EV$) and Total Variance ($DX$)

During free spins, all payouts are multiplied by $m$.

### Total Expected Value ($EV$ / $RTP$)

$$EV = \mu \cdot (1 + m \cdot q)$$

### Total Variance ($DX$)

Applying the Law of Total Variance for recursive branching processes, accounting for both the base-spin trigger covariance ($C_{XK}$) and re-trigger covariances within the bonus round ($m \cdot C_{XK}$):

$$DX = D \left(1 + q \cdot m^2\right) + (m \cdot \mu)^2 \cdot \frac{\text{Var}(K)}{(1 - E[K])^3} + 2 \cdot \frac{m \cdot \mu}{1 - E[K]} \cdot C_{XK} \cdot (1 + q \cdot m)$$

---

## Summary Table of Variables

| Variable | Formula / Source | Description |
| --- | --- | --- |
| **$N$** | $r_1 \cdot r_2 \cdot r_3 \cdot r_4 \cdot r_5$ | Total combinatorial search space |
| **$\mu$** | $S / N$ | Expected Value of 1 base spin |
| **$D$** | $(Q / N) - \mu^2$ | Variance of 1 base spin |
| **$HR_{fg}$** | $C_{fg} / N$ | Probability of triggering free spins |
| **$E[K]$** | $C_{fs} / N$ | Expected initial free spins per spin |
| **$\text{Var}(K)$** | $(Q_{fs} / N) - (C_{fs} / N)^2$ | Variance of initial free spin length |
| **$q$** | $C_{fs} / (N - C_{fs})$ | Expected total free spins per paid spin |
| **$\text{Var}(N_{fg})$** | $\frac{\text{Var}(K)}{(1 - E[K])^3}$ | Variance of total free spin series length |
| **$C_{XK}$** | $\frac{S_{tf}}{N} - \mu \cdot E[K]$ | Exact covariance between spin payout and free spin length |
| **$EV$** | $\mu \cdot (1 + m \cdot q)$ | **Total Game Expected Value (RTP)** |
| **$DX$** | $D(1 + q m^2) + (m \mu)^2 \text{Var}(N_{fg}) + 2 \frac{m \mu}{1 - E[K]} C_{XK} (1 + q m)$ | **Total Game Variance** |
| **$\sigma$** | $\sqrt{DX}$ | Standard Deviation ($\sigma$) |
