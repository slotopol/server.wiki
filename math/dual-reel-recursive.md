# Mathematical Model: Dual-Reel Set with Recursive Free Spins and Exact Trigger Covariance

This document defines the closed-form equations for calculating the Expected Value ($EV$ / $RTP$), Total Variance ($DX$), and Free Spins Hit Rate ($HR_{\text{fg}}$) of a slot machine utilizing **two independent reel sets**:

1. **Regular Reel Set ($r$)** — evaluated during paid base spins.
2. **Free Spin Reel Set ($f$)** — evaluated during free spins.

In this model, $\mu_f$ and $D_f$ represent the **unscaled** expected value and variance of the free spin reels (without multiplier $m$), normalized to base bet units. The model explicitly accounts for recursive re-triggers on the free spin reels and the exact covariance between a triggering spin's payout and the awarded free spin series via single-spin trigger payout counters $S_{\text{tf},r}$ and $S_{\text{tf},f}$.

---

## 1. Combinatorial Scope, Bet-Cost Normalization & Accumulated Counters

Let $C_{\text{spin},r}$ (`cost_r`) and $C_{\text{spin},f}$ (`cost_f`) denote the spin cost in credit units on the regular and free spin reel sets, respectively ($C_{\text{spin},r} > 0, \; C_{\text{spin},f} > 0$; typically $C_{\text{spin},r} = C_{\text{spin},f} = C_{\text{spin}}$). Dividing raw payout counters by powers of spin cost expresses all moments and covariances in **base bet multiples** ($\times\text{BaseBet}$).

### A. Regular Game Reel Set ($r$)

Let $x_{n,r}$ denote the raw line and scatter payout on regular combination $n \in \{1 \dots N_r\}$, and let $k_{n,r} \in \{0, L_{3,r}, L_{4,r}, L_{5,r}\}$ denote the initial free spins awarded on combination $n$ with trigger indicator $I_{n,r} = \mathbf{1}_{k_{n,r} > 0} \in \{0, 1\}$:

* **Total Combinations ($N_r$):** $N_r = r_{1,r} \cdot r_{2,r} \cdot r_{3,r} \cdot r_{4,r} \cdot r_{5,r}$
* **$S_r$**: Total raw sum of payouts across all $N_r$ regular combinations ($\sum_{n=1}^{N_r} x_{n,r}$).
* **$Q_r$**: Raw sum of squared payouts across all $N_r$ regular combinations ($\sum_{n=1}^{N_r} x_{n,r}^2$).
* **$C_{\text{fg},r}$**: Total count of regular combinations triggering a free spin series ($C_{\text{fg},r} = \sum_{n=1}^{N_r} I_{n,r}$).
* **$C_{\text{fs},r}$**: Total count of initial free spins awarded across all regular triggers ($\sum_{n=1}^{N_r} k_{n,r}$).
* **$Q_{\text{fs},r}$**: Sum of squared initial free spin series lengths across all regular triggers ($\sum_{n=1}^{N_r} k_{n,r}^2$).
* **$S_{\text{tf},r}$** *(Sum of Trigger Freespin-Initiating Payouts — Regular)*: Raw sum of single-spin payouts on regular combinations that trigger free spins (without multiplying by $k_{n,r}$):

$$S_{\text{tf},r} = \sum_{n=1}^{N_r} x_{n,r} \cdot I_{n,r} = \sum_{k_{n,r} > 0} x_{n,r}$$

### B. Free Spin Reel Set ($f$)

Let $x_{n,f}$ denote the raw unscaled line and scatter payout on free spin combination $n \in \{1 \dots N_f\}$, and let $k_{n,f} \in \{0, L_{3,f}, L_{4,f}, L_{5,f}\}$ denote the re-triggered free spins awarded on combination $n$ with re-trigger indicator $I_{n,f} = \mathbf{1}_{k_{n,f} > 0} \in \{0, 1\}$:

* **Total Combinations ($N_f$):** $N_f = r_{1,f} \cdot r_{2,f} \cdot r_{3,f} \cdot r_{4,f} \cdot r_{5,f}$
* **$S_f$**: Total raw sum of unscaled payouts across all $N_f$ free spin combinations ($\sum_{n=1}^{N_f} x_{n,f}$).
* **$Q_f$**: Raw sum of squared unscaled payouts across all $N_f$ free spin combinations ($\sum_{n=1}^{N_f} x_{n,f}^2$).
* **$C_{\text{fg},f}$**: Total count of free spin combinations triggering a re-trigger ($C_{\text{fg},f} = \sum_{n=1}^{N_f} I_{n,f}$).
* **$C_{\text{fs},f}$**: Total count of re-triggered free spins awarded across all free spin triggers ($\sum_{n=1}^{N_f} k_{n,f}$).
* **$Q_{\text{fs},f}$**: Sum of squared re-triggered free spin series lengths across all free spin triggers ($\sum_{n=1}^{N_f} k_{n,f}^2$).
* **$S_{\text{tf},f}$** *(Sum of Trigger Freespin-Initiating Payouts — Free Spins)*: Raw sum of unscaled single-spin payouts on free spin combinations that trigger a re-trigger (without multiplying by $k_{n,f}$):

$$S_{\text{tf},f} = \sum_{n=1}^{N_f} x_{n,f} \cdot I_{n,f} = \sum_{k_{n,f} > 0} x_{n,f}$$

---

## 2. Unscaled Single-Spin Statistics per Reel Set (Normalized)

### Regular Spins (Paid Spin)

* **Regular Expected Value ($\mu_r$):**

$$\mu_r = \frac{S_r}{N_r \cdot C_{\text{spin},r}}$$

* **Regular Variance ($D_r$):**

$$D_r = \frac{Q_r}{N_r \cdot C_{\text{spin},r}^2} - \mu_r^2$$

### Free Spins (Unscaled / Raw, Normalized)

* **Free Spin Expected Value ($\mu_f$):**

$$\mu_f = \frac{S_f}{N_f \cdot C_{\text{spin},f}}$$

* **Free Spin Variance ($D_f$):**

$$D_f = \frac{Q_f}{N_f \cdot C_{\text{spin},f}^2} - \mu_f^2$$

---

## 3. Hit Rates & Free Spin Series Parameters

### A. Primary Triggers from Regular Reels ($K_r$)

* **Overall Free Spins Hit Rate ($HR_{\text{fg}}$):** Probability of triggering a free spin session from 1 paid regular spin:

$$HR_{\text{fg}} = p_r = \frac{C_{\text{fg},r}}{N_r}$$

* **Mean Initial Free Spins per Regular Trigger ($L_{\text{eff},r}$):**

$$L_{\text{eff},r} = E[K_r \mid K_r > 0] = \begin{cases} \dfrac{C_{\text{fs},r}}{C_{\text{fg},r}}, & C_{\text{fg},r} > 0 \\ 0, & C_{\text{fg},r} = 0 \end{cases}$$

* **Expected Initial Free Spins ($E[K_r]$):**

$$E[K_r] = \frac{C_{\text{fs},r}}{N_r} = p_r \cdot L_{\text{eff},r}$$

* **Second Moment ($E[K_r^2]$):**

$$E[K_r^2] = \frac{Q_{\text{fs},r}}{N_r}$$

* **Variance of Initial Free Spins ($`\text{Var}(K_r)`$):**

$$\text{Var}(K_r) = E[K_r^2] - (E[K_r])^2 = \frac{Q_{\text{fs},r}}{N_r} - \left(\frac{C_{\text{fs},r}}{N_r}\right)^2$$

### B. Re-Triggers from Free Spin Reels ($K_f$)

* **Re-Trigger Hit Rate ($HR_{\text{fg},f}$):** Probability of hitting a re-trigger during 1 free spin:

$$HR_{\text{fg},f} = p_f = \frac{C_{\text{fg},f}}{N_f}$$

* **Mean Re-Triggered Free Spins per Re-Trigger ($L_{\text{eff},f}$):**

$$L_{\text{eff},f} = E[K_f \mid K_f > 0] = \begin{cases} \dfrac{C_{\text{fs},f}}{C_{\text{fg},f}}, & C_{\text{fg},f} > 0 \\ 0, & C_{\text{fg},f} = 0 \end{cases}$$

* **Expected Re-Triggered Free Spins ($E[K_f]$):**

$$E[K_f] = \frac{C_{\text{fs},f}}{N_f} = p_f \cdot L_{\text{eff},f}$$

* **Second Moment ($E[K_f^2]$):**

$$E[K_f^2] = \frac{Q_{\text{fs},f}}{N_f}$$

* **Variance of Re-Triggered Free Spins ($`\text{Var}(K_f)`$):**

$$\text{Var}(K_f) = E[K_f^2] - (E[K_f])^2 = \frac{Q_{\text{fs},f}}{N_f} - \left(\frac{C_{\text{fs},f}}{N_f}\right)^2$$

### C. Recursive Series Totals ($N_{\text{fg}}$)

* **Recursive Free Spin Ratio ($q$):** Total expected free spins generated per paid regular spin (converging under $E[K_f] < 1$):

$$q = E[N_{\text{fg}}] = \frac{E[K_r]}{1 - E[K_f]} = \frac{C_{\text{fs},r} \cdot N_f}{N_r \cdot (N_f - C_{\text{fs},f})}$$

* **Variance of Total Free Spins Series Length ($`\text{Var}(N_{\text{fg}})`$):**

$$\text{Var}(N_{\text{fg}}) = \frac{\text{Var}(K_r)}{(1 - E[K_f])^2} + \frac{E[K_r] \cdot \text{Var}(K_f)}{(1 - E[K_f])^3}$$

---

## 4. Trigger Spin Means ($\mu_{\text{tf},r}, \mu_{\text{tf},f}$) & Trigger-to-Payout Covariances

Because $S_{\text{tf},r}$ and $S_{\text{tf},f}$ accumulate single-spin payouts on trigger events ($I = 1$), the normalized mean payouts of triggering spins on the regular and free spin reel sets are:

$$\mu_{\text{tf},r} = E[X_r \mid K_r > 0] = \begin{cases} \dfrac{S_{\text{tf},r}}{C_{\text{fg},r} \cdot C_{\text{spin},r}}, & C_{\text{fg},r} > 0 \\ 0, & C_{\text{fg},r} = 0 \end{cases}$$

$$\mu_{\text{tf},f} = E[X_f \mid K_f > 0] = \begin{cases} \dfrac{S_{\text{tf},f}}{C_{\text{fg},f} \cdot C_{\text{spin},f}}, & C_{\text{fg},f} > 0 \\ 0, & C_{\text{fg},f} = 0 \end{cases}$$

The covariances between the normalized single-spin payout $X$ and the binary trigger indicator $`I = \mathbf{1}_{K > 0}`$ are $`C_{\text{tr},r} = p_r \cdot (\mu_{\text{tf},r} - \mu_r)`$ and $`C_{\text{tr},f} = p_f \cdot (\mu_{\text{tf},f} - \mu_f)`$. Scaling by the mean awarded free spins per trigger ($L_{\text{eff},r}$ and $L_{\text{eff},f}$) gives the trigger-to-payout covariances on both reel sets:

* **Regular Spin Trigger Covariance ($C_{XK,r}$):**

$$C_{XK,r} = \text{Cov}(X_r, K_r) = L_{\text{eff},r} \cdot p_r \cdot (\mu_{\text{tf},r} - \mu_r) = \frac{S_{\text{tf},r} \cdot L_{\text{eff},r}}{N_r \cdot C_{\text{spin},r}} - \mu_r \cdot E[K_r]$$

* **Free Spin Re-Trigger Covariance ($C_{XK,f}$, unscaled):**

$$C_{XK,f} = \text{Cov}(X_f, K_f) = L_{\text{eff},f} \cdot p_f \cdot (\mu_{\text{tf},f} - \mu_f) = \frac{S_{\text{tf},f} \cdot L_{\text{eff},f}}{N_f \cdot C_{\text{spin},f}} - \mu_f \cdot E[K_f]$$

> **Note:** When all trigger tiers award an identical initial spin count ($L_{3,r} = L_{4,r} = L_{5,r} = L_r$ and $L_{3,f} = L_{4,f} = L_{5,f} = L_f$), $K_r = L_r \cdot I_r$ and $K_f = L_f \cdot I_f$ hold identically, making $C_{XK,r} = L_r \cdot C_{\text{tr},r}$ and $C_{XK,f} = L_f \cdot C_{\text{tr},f}$ exact.

---

## 5. Total Expected Value ($EV$) and Total Variance ($DX$)

During free spins, all payouts from the free spin reel set are multiplied by $m$.

### Total Expected Value ($EV$ / $RTP$)

$$EV = \mu_r + q \cdot m \cdot \mu_f = \mu_r + \frac{E[K_r]}{1 - E[K_f]} \cdot m \cdot \mu_f$$

### Total Variance ($DX$)

Applying the Law of Total Variance for dual-reel recursive branching processes, accounting for regular-to-free-spin trigger covariance ($C_{XK,r}$) and internal free-spin re-trigger covariance ($m \cdot C_{XK,f}$):

$$DX = D_r + q \cdot m^2 \cdot D_f + (m \cdot \mu_f)^2 \cdot \text{Var}(N_{\text{fg}}) + 2 \cdot \frac{m \cdot \mu_f}{1 - E[K_f]} \left( C_{XK,r} + q \cdot m \cdot C_{XK,f} \right)$$

---

## Summary Table of Variables

| Variable | Formula / Source | Description |
| --- | --- | --- |
| **$N_r, N_f$** | $\prod r_{i,r}, \quad \prod r_{i,f}$ | Combinatorial search space sizes for regular and free spin reels |
| **$\mu_r, D_r$** | $\frac{S_r}{N_r \cdot C_{\text{spin},r}}, \quad \frac{Q_r}{N_r \cdot C_{\text{spin},r}^2} - \mu_r^2$ | Normalized Expected Value and Variance of 1 regular spin |
| **$\mu_f, D_f$** | $\frac{S_f}{N_f \cdot C_{\text{spin},f}}, \quad \frac{Q_f}{N_f \cdot C_{\text{spin},f}^2} - \mu_f^2$ | **Unscaled**, normalized Expected Value and Variance of 1 free spin |
| **$HR_{\text{fg}}$ ($p_r$)** | $C_{\text{fg},r} / N_r$ | **Overall Free Spins Hit Rate (per paid spin)** |
| **$HR_{\text{fg},f}$ ($p_f$)** | $C_{\text{fg},f} / N_f$ | Re-trigger hit rate per single free spin |
| **$L_{\text{eff},r}, L_{\text{eff},f}$** | $C_{\text{fs},r} / C_{\text{fg},r}, \quad C_{\text{fs},f} / C_{\text{fg},f}$ | Mean free spins awarded per trigger / re-trigger |
| **$E[K_r], E[K_f]$** | $C_{\text{fs},r} / N_r, \quad C_{\text{fs},f} / N_f$ | Expected initial and re-triggered free spins per spin |
| **$\text{Var}(K_r), \text{Var}(K_f)$** | $(Q_{\text{fs}} / N) - E[K]^2$ | Variances of initial and re-triggered free spin awards |
| **$q$** | $E[K_r] / (1 - E[K_f])$ | Expected total free spins per paid spin |
| **$\text{Var}(N_{\text{fg}})$** | $\frac{\text{Var}(K_r)}{(1 - E[K_f])^2} + \frac{E[K_r] \text{Var}(K_f)}{(1 - E[K_f])^3}$ | Variance of total free spin series length |
| **$\mu_{\text{tf},r}, \mu_{\text{tf},f}$** | $\frac{S_{\text{tf},r}}{C_{\text{fg},r} C_{\text{spin},r}}, \quad \frac{S_{\text{tf},f}}{C_{\text{fg},f} C_{\text{spin},f}}$ | Normalized mean single-spin payouts on trigger / re-trigger spins |
| **$C_{XK,r}$** | $L_{\text{eff},r} \cdot p_r \cdot (\mu_{\text{tf},r} - \mu_r)$ | Exact trigger covariance on regular reels |
| **$C_{XK,f}$** | $L_{\text{eff},f} \cdot p_f \cdot (\mu_{\text{tf},f} - \mu_f)$ | Exact re-trigger covariance on free spin reels (unscaled) |
| **$EV$** | $\mu_r + q \cdot m \cdot \mu_f$ | **Total Game Expected Value (RTP)** |
| **$DX$** | $D_r + q m^2 D_f + (m \mu_f)^2 \text{Var}(N_{\text{fg}}) + 2 \frac{m \mu_f}{1 - E[K_f]} (C_{XK,r} + q m C_{XK,f})$ | **Total Game Variance** |
| **$\sigma$** | $\sqrt{DX}$ | Standard Deviation ($\sigma$) |
