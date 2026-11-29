
# Mathematical Model: Dual-Reel Set (Single Re-Trigger Limit with Exact Covariance)

This document defines the closed-form equations for calculating the Expected Value ($EV$ / $RTP$), Total Variance ($DX$), and Free Spins Hit Rate ($HR_{fg}$) of a slot machine utilizing **two independent reel sets** under the following mechanics:

1. Base paid spins evaluate on the **Regular Reel Set ($r$)**.
2. A base trigger awards an initial free spin series of length $L_{k,r}$ (or fixed $L_r$).
3. Free spins evaluate on the **Free Spin Reel Set ($f$)**.
4. A re-trigger can occur **at most once** during the free spin feature, awarding an additional series of free spins of length $L_f$. Subsequent re-trigger combinations on the free spin reels are ignored.

In this model, $\mu_f$ and $D_f$ represent the **unscaled** expected value and variance of the free spin reels (without multiplier $m$). The model explicitly accounts for trigger-to-payout covariances on both reel sets via $S_{tf,r}$ and $S_{tf,f}$.

---

## 1. Combinatorial Scope & Accumulated Counters

### A. Regular Game Reel Set ($r$)

Let $x_{n,r}$ denote the line and scatter payout on regular combination $n \in \{1 \dots N_r\}$, and $k_{n,r} \in \{0, L_{3,r}, L_{4,r}, L_{5,r}\}$ denote the initial free spins awarded:

* **Total Combinations ($N_r$):** $N_r = r_{1,r} \cdot r_{2,r} \cdot r_{3,r} \cdot r_{4,r} \cdot r_{5,r}$
* **$S_r$**: Sum of payouts across all $N_r$ regular combinations ($\sum_{n=1}^{N_r} x_{n,r}$).
* **$Q_r$**: Sum of squared payouts across all $N_r$ regular combinations ($\sum_{n=1}^{N_r} x_{n,r}^2$).
* **$C_{fg,r}$**: Count of regular combinations triggering a free spin series.
* **$C_{fs,r}$**: Total initial free spins awarded across all regular triggers ($\sum_{n=1}^{N_r} k_{n,r}$).
* **$Q_{fs,r}$**: Sum of squared initial free spin series lengths across all regular triggers ($\sum_{n=1}^{N_r} k_{n,r}^2$).
* **$S_{tf,r}$** *(Sum of Trigger Freespins — Regular)*: Sum of products of regular spin payout and awarded free spin length:

$$S_{tf,r} = \sum_{n=1}^{N_r} x_{n,r} \cdot k_{n,r}$$

### B. Free Spin Reel Set ($f$)

Let $x_{n,f}$ denote the unscaled line and scatter payout on free spin combination $n \in \{1 \dots N_f\}$, and $I_{n,f} \in \{0, 1\}$ be the indicator of whether combination $n$ satisfies the re-trigger condition:

* **Total Combinations ($N_f$):** $N_f = r_{1,f} \cdot r_{2,f} \cdot r_{3,f} \cdot r_{4,f} \cdot r_{5,f}$
* **$S_f$**: Sum of unscaled payouts across all $N_f$ free spin combinations ($\sum_{n=1}^{N_f} x_{n,f}$).
* **$Q_f$**: Sum of squared unscaled payouts across all $N_f$ free spin combinations ($\sum_{n=1}^{N_f} x_{n,f}^2$).
* **$C_{fg,f}$**: Count of free spin combinations satisfying the re-trigger condition ($\sum_{n=1}^{N_f} I_{n,f}$).
* **$S_{tf,f}$** *(Sum of Trigger Freespins — Free Spins)*: Sum of products of unscaled free spin payout and the awarded re-trigger length $L_f$ on re-triggering combinations:

$$S_{tf,f} = \sum_{n=1}^{N_f} x_{n,f} \cdot (I_{n,f} \cdot L_f)$$

---

## 2. Unscaled Single-Spin Statistics per Reel Set

### Regular Spins (Paid Spin)

* **Regular Expected Value ($\mu_r$):**

$$\mu_r = \frac{S_r}{N_r}$$

* **Regular Variance ($D_r$):**

$$D_r = \frac{Q_r}{N_r} - \mu_r^2$$

### Free Spins (Unscaled / Raw)

* **Free Spin Expected Value ($\mu_f$):**

$$\mu_f = \frac{S_f}{N_f}$$

* **Free Spin Variance ($D_f$):**

$$D_f = \frac{Q_f}{N_f} - \mu_f^2$$

---

## 3. Hit Rates & Single Re-Trigger Series Parameters ($N_{fg}$)

### A. Initial Free Spins from Regular Reels ($K_r$)

* **Overall Free Spins Hit Rate ($HR_{fg}$):** Probability of triggering a free spin session from 1 paid regular spin:

$$HR_{fg} = \frac{C_{fg,r}}{N_r}$$

* **Expected Initial Free Spins ($E[K_r]$):**

$$E[K_r] = \frac{C_{fs,r}}{N_r}$$

* **Variance of Initial Free Spins ( $\text{Var}(K_r)$ ):**

$$\text{Var}(K_r) = \frac{Q_{fs,r}}{N_r} - \left(\frac{C_{fs,r}}{N_r}\right)^2$$

* **Mean Initial Series Length ($\bar{L}_r$, conditional on trigger):**

$$\bar{L}_r = \frac{E[K_r]}{HR_{fg}} = \frac{C_{fs,r}}{C_{fg,r}}$$

### B. Single Re-Trigger Probability ($p_f$ and $P_{\text{retrigger}}$)

* **Single-Spin Re-Trigger Probability ($p_f$):**

$$p_f = \frac{C_{fg,f}}{N_f}$$

* **Session Re-Trigger Probability ($P_{\text{retrigger}}$):** Probability of hitting the single allowed re-trigger (awarding $L_f$ spins) during an initial series of length $L_r$:

$$P_{\text{retrigger}}(L_r) = 1 - (1 - p_f)^{L_r}$$

*(Using the mean initial length $\bar{L}_r$: $P_{\text{retrigger}} = 1 - (1 - p_f)^{\bar{L}_r}$.)*

### C. Total Free Spins Series Length ($N_{fg} = K_r + L_{\text{extra}}$)

* **Expected Total Free Spins Ratio ($q$):** Total expected free spins generated per paid regular spin:

$$q = E[N_{fg}] = E[K_r] + HR_{fg} \cdot L_f \cdot P_{\text{retrigger}}$$

* **Variance of Additional Re-Triggered Spins ( $\text{Var}(L_{\text{extra}})$ ):**

$$\text{Var}(L_{\text{extra}}) = HR_{fg} \cdot L_f^2 \cdot P_{\text{retrigger}}(1 - P_{\text{retrigger}}) + P_{\text{retrigger}}^2 \cdot L_f^2 \cdot HR_{fg}(1 - HR_{fg})$$

* **Covariance Between Initial Award and Re-Trigger ( $\text{Cov}(K_r, L_{\text{extra}})$ ):**
* *For fixed initial award $L_r$:*

$$\text{Cov}(K_r, L_{\text{extra}}) = L_r \cdot L_f \cdot P_{\text{retrigger}} \cdot HR_{fg} \cdot (1 - HR_{fg})$$

* *For variable initial awards $L_k \in \{L_{3,r}, L_{4,r}, L_{5,r}\}$ with counts $C_r[k]$:*

$$\text{Cov}(K_r, L_{\text{extra}}) = \left( \frac{L_f}{N_r} \sum_{k=3}^{5} C_r[k] \cdot L_k \left(1 - (1 - p_f)^{L_k}\right) \right) - E[K_r] \cdot \left(HR_{fg} \cdot L_f \cdot P_{\text{retrigger}}\right)$$

* **Variance of Total Free Spins Series Length ( $\text{Var}(N_{fg})$ ):**

$$\text{Var}(N_{fg}) = \text{Var}(K_r) + \text{Var}(L_{\text{extra}}) + 2 \cdot \text{Cov}(K_r, L_{\text{extra}})$$

---

## 4. Exact Trigger-to-Payout Covariances

### A. Regular Spin Trigger Covariance ($C_{XK,r}$)

Using $S_{tf,r}$, the exact covariance between a regular spin's payout $X_r$ and its awarded initial free spin count $K_r$ is:

$$C_{XK,r} = \text{Cov}(X_r, K_r) = \frac{S_{tf,r}}{N_r} - \mu_r \cdot E[K_r]$$

Because each initial free spin generates an expected $1 + \Delta_f$ total free spins in the session (where $\Delta_f = \frac{\partial E[L_{\text{extra}}]}{\partial K_r} \approx L_f \cdot p_f (1 - p_f)^{\bar{L}_r - 1}$, or for fixed $L_r$, $\frac{E[N_{fg}]}{E[K_r]} = 1 + \frac{L_f P_{\text{retrigger}}}{L_r}$), the resulting covariance between the regular triggering spin payout $X_r$ and total free spin series payout $Y$ is:

$$\text{Cov}(X_r, Y) = m \cdot \mu_f \cdot \left(1 + \frac{L_f \cdot P_{\text{retrigger}}}{\bar{L}_r}\right) \cdot C_{XK,r}$$

### B. Internal Free Spin Re-Trigger Covariance ($C_{XK,f}$)

During the initial $\bar{L}_r$ free spins, at most one re-trigger can occur. Using $S_{tf,f}$, the single-spin unscaled covariance between a free spin payout $X_f$ and the re-trigger award $I_f \cdot L_f$ is:

$$C_{XK,f} = \text{Cov}(X_f, I_f \cdot L_f) = \frac{S_{tf,f}}{N_f} - \mu_f \cdot (p_f \cdot L_f)$$

Accounting for the single-retrigger cap over an active session (where a re-trigger can only be realized if no earlier spin in the session has already claimed it), the effective session-level internal covariance factor per paid spin is:

$$\text{Cov}_{\text{internal}} = HR_{fg} \cdot \left( \frac{P_{\text{retrigger}}}{p_f} \right) \cdot (m \cdot C_{XK,f}) \cdot (m \cdot \mu_f)$$

*(Note: When $p_f \to 0$, $\frac{P_{\text{retrigger}}}{p_f} \to \bar{L}_r$, recovering the standard linear scaling $HR_{fg} \cdot \bar{L}_r = E[K_r]$.)*

---

## 5. Total Expected Value ($EV$) and Total Variance ($DX$)

During free spins, all payouts from the free spin reel set are multiplied by $m$.

### Total Expected Value ($EV$ / $RTP$)

$$EV = \mu_r + q \cdot m \cdot \mu_f = \mu_r + \left( E[K_r] + HR_{fg} \cdot L_f \cdot P_{\text{retrigger}} \right) \cdot m \cdot \mu_f$$

### Total Variance ($DX$)

Applying the Law of Total Variance with exact trigger covariances on both reel sets:

$$DX = D_r + q \cdot m^2 \cdot D_f + (m \cdot \mu_f)^2 \cdot \text{Var}(N_{fg}) + 2 \cdot \text{Cov}(X_r, Y) + 2 \cdot \text{Cov}_{\text{internal}}$$

Expanding the covariance terms gives the explicit closed-form equation:

$$DX = D_r + q m^2 D_f + (m \mu_f)^2 \text{Var}(N_{fg}) + 2 m \mu_f \left[ \left(1 + \frac{L_f P_{\text{retrigger}}}{\bar{L}_r}\right) C_{XK,r} + HR_{fg} \frac{P_{\text{retrigger}}}{p_f} m C_{XK,f} \right]$$

---

## Summary Table of Variables

| Variable | Formula / Source | Description |
| --- | --- | --- |
| **$N_r, N_f$** | $\prod r_{i,r}, \quad \prod r_{i,f}$ | Combinatorial search space sizes for regular ($r$) and free spin ($f$) reels |
| **$\mu_r, D_r$** | $S_r / N_r, \quad (Q_r / N_r) - \mu_r^2$ | Expected Value and Variance of 1 regular spin |
| **$\mu_f, D_f$** | $S_f / N_f, \quad (Q_f / N_f) - \mu_f^2$ | **Unscaled** Expected Value and Variance of 1 free spin |
| **$HR_{fg}$** | $C_{fg,r} / N_r$ | **Overall Free Spins Hit Rate (per paid spin)** |
| **$p_f$** | $C_{fg,f} / N_f$ | Single-spin re-trigger probability on free spin reels |
| **$P_{\text{retrigger}}$** | $1 - (1 - p_f)^{\bar{L}_r}$ | Probability of hitting the single allowed re-trigger in a session |
| **$q$** | $E[K_r] + HR_{fg} \cdot L_f \cdot P_{\text{retrigger}}$ | Expected total free spins per paid spin |
| **$\text{Var}(N_{fg})$** | $\text{Var}(K_r) + \text{Var}(L_{\text{extra}}) + 2 \text{Cov}(K_r, L_{\text{extra}})$ | Variance of total free spin series length |
| **$C_{XK,r}$** | $\frac{S_{tf,r}}{N_r} - \mu_r \cdot E[K_r]$ | Exact trigger covariance on regular reels |
| **$C_{XK,f}$** | $\frac{S_{tf,f}}{N_f} - \mu_f \cdot (p_f \cdot L_f)$ | Exact single-spin re-trigger covariance on free spin reels (unscaled) |
| **$EV$** | $\mu_r + q \cdot m \cdot \mu_f$ | **Total Game Expected Value (RTP)** |
| **$DX$** | *See Section 5* | **Total Game Variance** |
| **$\sigma$** | $\sqrt{DX}$ | Standard Deviation ($\sigma$) |
