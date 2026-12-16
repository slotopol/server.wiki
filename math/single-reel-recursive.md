# Mathematical Model: Single-Reel Set with Recursive Free Spins and Exact Trigger Covariance

This document defines the exact closed-form equations for calculating the Expected Value ($EV$ / $RTP$) and Total Variance ($DX$) of a slot machine utilizing a **single reel set** and **recursive free spins** with a bonus multiplier $m$.

The model explicitly accounts for the covariance between the payout of a triggering spin (such as high scatter payouts on 4- or 5-scatter triggers) and the resulting free spin series via the normalized single-spin trigger payout counter $S_{\text{tf}}$.

---

## 1. Combinatorial Scope, Bet-Cost Normalization & Accumulated Counters

### Full Search Space & Spin Cost

For a 5-reel slot with reel strip lengths $\{r_1, r_2, r_3, r_4, r_5\}$, the total number of reel combinations is:

$$N = r_1 \cdot r_2 \cdot r_3 \cdot r_4 \cdot r_5$$

Let $C_{\text{spin}}$ (`cost`, where $C_{\text{spin}} > 0$) denote the base spin cost in credit units. Dividing raw payout counters by powers of $C_{\text{spin}}$ expresses all moments and covariances in **base bet multiples** ($\times\text{BaseBet}$).

### Accumulated Counters from Full Combinatorial Search

Let $x_n$ denote the raw total line and scatter payout on combination $n \in \{1 \dots N\}$, and $k_n \in \{0, L_3, L_4, L_5\}$ denote the initial free spins awarded on combination $n$ (with trigger indicator $I_n = \mathbf{1}_{k_n > 0} \in \{0, 1\}$):

* **$S$**: Total raw sum of payouts across all $N$ combinations:

$$S = \sum_{n=1}^{N} x_n$$

* **$Q$**: Raw sum of squared payouts across all $N$ combinations:

$$Q = \sum_{n=1}^{N} x_n^2$$

* **$C_{\text{fg}}$**: Total count of combinations triggering a free spin series ($C_{\text{fg}} = \sum_{n=1}^{N} I_n$).
* **$C_{\text{fs}}$**: Total count of initial free spins awarded across all trigger events:

$$C_{\text{fs}} = \sum_{n=1}^{N} k_n$$

* **$Q_{\text{fs}}$**: Sum of squared initial free spin series lengths across all trigger events:

$$Q_{\text{fs}} = \sum_{n=1}^{N} k_n^2$$

* **$S_{\text{tf}}$** *(Sum of Trigger Freespin-Initiating Payouts)*: Raw sum of single-spin payouts on combinations that trigger free spins (without multiplying by $k_n$):

$$S_{\text{tf}} = \sum_{n=1}^{N} x_n \cdot I_n = \sum_{k_n > 0} x_n$$

---

## 2. Base Spin Statistics (Single Spin, Normalized)

* **Base Spin Expected Value ($\mu$):**

$$\mu = \frac{S}{N \cdot C_{\text{spin}}}$$

* **Base Spin Variance ($D$):**

$$D = \frac{Q}{N \cdot C_{\text{spin}}^2} - \mu^2$$

---

## 3. Recursive Free Spins Parameters

Let $K$ be the discrete random variable representing the initial number of free spins awarded on a single spin, and let $I = \mathbf{1}_{K > 0} \in \{0, 1\}$ be the trigger indicator:

* **Bonus Hit Rate ($HR_{\text{fg}}$):**

$$HR_{\text{fg}} = p = \frac{C_{\text{fg}}}{N}$$

* **Mean Initial Free Spins per Trigger ($L_{\text{eff}}$):**

$$L_{\text{eff}} = E[K \mid K > 0] = \begin{cases} \dfrac{C_{\text{fs}}}{C_{\text{fg}}}, & C_{\text{fg}} > 0 \\ 0, & C_{\text{fg}} = 0 \end{cases}$$

* **Expected Initial Free Spins per Spin ($E[K]$):**

$$E[K] = \frac{C_{\text{fs}}}{N} = p \cdot L_{\text{eff}}$$

* **Second Moment of Initial Free Spins ($E[K^2]$):**

$$E[K^2] = \frac{Q_{\text{fs}}}{N}$$

* **Variance of Initial Free Spins ($\text{Var}(K)$):**

$$\text{Var}(K) = E[K^2] - (E[K])^2 = \frac{Q_{\text{fs}}}{N} - \left(\frac{C_{\text{fs}}}{N}\right)^2$$

* **Recursive Free Spin Ratio ($q$):** Total expected free spins generated per paid spin (converging under $E[K] < 1$):

$$q = \frac{E[K]}{1 - E[K]} = \frac{C_{\text{fs}}}{N - C_{\text{fs}}}$$

* **Variance of Total Free Spins Series Length ($`\text{Var}(N_{\text{fg}})`$):**

$$\text{Var}(N_{\text{fg}}) = \frac{\text{Var}(K)}{(1 - E[K])^3}$$

---

## 4. Trigger Spin Mean ($\mu_{\text{tf}}$) & Trigger-to-Payout Covariance ($C_{XK}$)

Because $S_{\text{tf}}$ accumulates single-spin payouts on trigger events ($I = 1$), the normalized mean payout of a triggering spin is:

$$\mu_{\text{tf}} = E[X \mid K > 0] = \begin{cases} \dfrac{S_{\text{tf}}}{C_{\text{fg}} \cdot C_{\text{spin}}}, & C_{\text{fg}} > 0 \\ 0, & C_{\text{fg}} = 0 \end{cases}$$

### A. Trigger-Indicator Covariance ($C_{\text{tr}}$)

The covariance between the normalized single-spin payout $X$ and the binary trigger indicator $I \in \{0, 1\}$ is:

$$C_{\text{tr}} = \text{Cov}(X, I) = p \cdot (\mu_{\text{tf}} - \mu)$$

### B. Trigger-Length Covariance ($C_{XK}$)

Because each trigger event awards an average of $L_{\text{eff}} = \frac{C_{\text{fs}}}{C_{\text{fg}}}$ initial free spins (exact when all trigger tiers award the same spin count $L_{\text{eff}} = L$, and a first-order approximation when $L_3, L_4, L_5$ vary):

$$E[X \cdot K] \approx \frac{S_{\text{tf}}}{N \cdot C_{\text{spin}}} \cdot L_{\text{eff}} = p \cdot \mu_{\text{tf}} \cdot L_{\text{eff}}$$

Subtracting $\mu \cdot E[K] = \mu \cdot p \cdot L_{\text{eff}}$ yields the trigger-to-payout covariance:

$$C_{XK} = \text{Cov}(X, K) = L_{\text{eff}} \cdot p \cdot (\mu_{\text{tf}} - \mu) = L_{\text{eff}} \cdot C_{\text{tr}}$$

> Note: When all trigger tiers award an identical initial length $L_3 = L_4 = L_5 = L$, $K = L \cdot I$ holds identically, so $C_{XK} = L \cdot C_{\text{tr}}$ is exact.

---

## 5. Total Expected Value ($EV$) and Total Variance ($DX$)

During free spins, all payouts are multiplied by $m$.

### Total Expected Value ($EV$ / $RTP$)

$$EV = \mu \cdot (1 + m \cdot q)$$

### Total Variance ($DX$)

Applying the Law of Total Variance for recursive branching processes, accounting for both the base-spin trigger covariance ($C_{XK}$) and re-trigger covariances within the bonus round ($m \cdot C_{XK}$):

$$DX = D \left(1 + q \cdot m^2\right) + (m \cdot \mu)^2 \cdot \frac{\text{Var}(K)}{(1 - E[K])^3} + 2 \cdot \frac{m \cdot \mu}{1 - E[K]} \cdot C_{XK} \cdot (1 + q \cdot m)$$

Equivalently, substituting $C_{XK} = L_{\text{eff}} \cdot C_{\text{tr}}$:

$$DX = D \left(1 + q \cdot m^2\right) + (m \cdot \mu)^2 \cdot \frac{\text{Var}(K)}{(1 - E[K])^3} + 2 \cdot \frac{m \cdot \mu \cdot L_{\text{eff}}}{1 - E[K]} \cdot C_{\text{tr}} \cdot (1 + q \cdot m)$$

---

## Summary Table of Variables

| Variable | Formula / Source | Description |
| --- | --- | --- |
| **$N$** | $r_1 \cdot r_2 \cdot r_3 \cdot r_4 \cdot r_5$ | Total combinatorial search space |
| **$\mu$** | $S / (N \cdot C_{\text{spin}})$ | Normalized Expected Value of 1 base spin |
| **$D$** | $\frac{Q}{N \cdot C_{\text{spin}}^2} - \mu^2$ | Normalized Variance of 1 base spin |
| **$HR_{\text{fg}}$ ($p$)** | $C_{\text{fg}} / N$ | Probability of triggering free spins |
| **$L_{\text{eff}}$** | $C_{\text{fs}} / C_{\text{fg}}$ | Mean initial free spins awarded per trigger |
| **$E[K]$** | $C_{\text{fs}} / N$ | Expected initial free spins per spin |
| **$\text{Var}(K)$** | $(Q_{\text{fs}} / N) - (C_{\text{fs}} / N)^2$ | Variance of initial free spin length |
| **$q$** | $C_{\text{fs}} / (N - C_{\text{fs}})$ | Expected total free spins per paid spin |
| **$\text{Var}(N_{\text{fg}})$** | $\frac{\text{Var}(K)}{(1 - E[K])^3}$ | Variance of total free spin series length |
| **$\mu_{\text{tf}}$** | $S_{\text{tf}} / (C_{\text{fg}} \cdot C_{\text{spin}})$ | Normalized mean payout of a triggering spin |
| **$C_{\text{tr}}$** | $p \cdot (\mu_{\text{tf}} - \mu)$ | Covariance between spin payout and trigger indicator |
| **$C_{XK}$** | $L_{\text{eff}} \cdot C_{\text{tr}}$ | Covariance between spin payout and initial free spin length |
| **$EV$** | $\mu \cdot (1 + m \cdot q)$ | **Total Game Expected Value (RTP)** |
| **$DX$** | $D(1 + q m^2) + (m \mu)^2 \text{Var}(N_{\text{fg}}) + 2 \frac{m \mu}{1 - E[K]} C_{XK} (1 + q m)$ | **Total Game Variance** |
| **$\sigma$** | $\sqrt{DX}$ | Standard Deviation ($\sigma$) |
