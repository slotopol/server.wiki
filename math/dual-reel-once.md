
# Mathematical Model: Dual-Reel Set (Single Re-Trigger Limit)

This document outlines the closed-form formulas for calculating the Expected Value ($EV$ / $RTP$), Variance ($D$), and Bonus Hit Rate ($HR_{fg}$) for a slot game utilizing **two independent reel sets** under the constraint that **Free Spins can re-trigger at most once** during a bonus feature.

Parameters $EV_b$ and $D_b$ represent the **unscaled** expected value and variance of the bonus reels (without multiplier $m$).

---

## 1. Combinatorial Scope & Accumulated Counters

### A. Regular Game Reel Set ($r$)

* **Total Combinations:** $N_r = r_{1,r} \cdot r_{2,r} \cdot r_{3,r} \cdot r_{4,r} \cdot r_{5,r}$
* **$S_{tot,r}$**: Sum of payouts across all evaluated lines for all $N_r$ base combinations.
* **$Q_r$**: Sum of squared payouts per spin across all $N_r$ base combinations.
* **$C_{fg,r}$**: Total count of base combinations triggering a free game series.
* **$C_{fs,r}$**: Total count of free spins awarded directly from base game triggers ($\sum L_{k,r}$).
* **$Q_{fs,r}$**: Sum of squared free spin series lengths from base game triggers ($\sum L_{k,r}^2$).

### B. Bonus Game Reel Set ($b$)

* **Total Combinations:** $N_b = r_{1,b} \cdot r_{2,b} \cdot r_{3,b} \cdot r_{4,b} \cdot r_{5,b}$
* **$S_{tot,b}$**: Sum of payouts across all evaluated lines for all $N_b$ bonus combinations.
* **$Q_b$**: Sum of squared payouts per spin across all $N_b$ bonus combinations.
* **$C_{fg,b}$**: Total count of bonus combinations that yield a re-trigger condition.

---

## 2. Unscaled Single-Spin Statistics per Reel Set

### Regular Spins (Paid Spin)

* **Base Expected Value ($EV_r$):**

$$EV_r = \frac{S_{tot,r}}{N_r}$$

* **Base Variance ($D_r$):**

$$D_r = \frac{Q_r}{N_r} - EV_r^2$$

### Bonus Spins (Free Spin — Raw / Unscaled)

* **Bonus Expected Value ($EV_b$):**

$$EV_b = \frac{S_{tot,b}}{N_b}$$

* **Bonus Variance ($D_b$):**

$$D_b = \frac{Q_b}{N_b} - EV_b^2$$

---

## 3. Hit Rates & Re-Trigger Probabilities

### A. Base Game Triggers ($K_r$)

* **Base Bonus Hit Rate ($HR_{fg}$):** Probability of triggering a bonus session from 1 base paid spin:

$$HR_{fg} = \frac{C_{fg,r}}{N_r}$$

* **Expected Initial Free Spins ($E[K_r]$):**

$$E[K_r] = \frac{C_{fs,r}}{N_r}$$

* **Second Moment ($E[K_r^2]$):**

$$E[K_r^2] = \frac{Q_{fs,r}}{N_r}$$

* **Variance of Initial Free Spins ( $Var(K_r)$ ):**

$$Var(K_r) = E[K_r^2] - E[K_r]^2 = \frac{Q_{fs,r}}{N_r} - \left(\frac{C_{fs,r}}{N_r}\right)^2$$

### B. Single Re-Trigger Probability per Bonus Spin ($p_b$)

The probability of hitting a re-trigger condition on a single bonus spin is:

$$p_b = \frac{C_{fg,b}}{N_b}$$

---

## 4. Derivation of Total Free Spin Variance ( $Var(N_{fg})$ )

Let $N_{fg}$ be the total random number of free spins awarded from a single paid spin. It can be decomposed as:

$$N_{fg} = K_r + L_{\text{extra}}$$

where $K_r$ is the initial free spin award, and $L_{\text{extra}}$ is the additional free spins awarded by a re-trigger ($0$ or $L_b$).

The total variance of the sum is:

$$Var(N_{fg}) = Var(K_r) + Var(L_{\text{extra}}) + 2 \cdot Cov(K_r, L_{\text{extra}})$$

---

### Step 4.1: Derivation of $Var(L_{\text{extra}})$

The random variable $L_{\text{extra}}$ takes values:

* $L_b$ if a feature is triggered and at least one re-trigger occurs during the initial $K_r$ spins.
* $0$ otherwise.

For a specific initial length $K_r = L_r$, the conditional probability of getting the single allowed re-trigger is:

$$P_{\text{retrigger}}(L_r) = 1 - (1 - p_b)^{L_r}$$

Using the Law of Total Variance conditioned on the feature entry event $B$ (where $P(B) = HR_{fg}$):

#### 1. Expected Conditional Variance

Within a feature session of mean length $\bar{L}_r$:

$$Var(L_{\text{extra}} \mid \text{feature}) = L_b^2 \cdot P_{\text{retrigger}}(\bar{L}_r) \cdot \left(1 - P_{\text{retrigger}}(\bar{L}_r)\right)$$

$$E[Var(L_{\text{extra}} \mid B)] = HR_{fg} \cdot L_b^2 \cdot P_{\text{retrigger}} \cdot (1 - P_{\text{retrigger}})$$

#### 2. Variance of Conditional Expectation

$$E[L_{\text{extra}} \mid \text{feature}] = L_b \cdot P_{\text{retrigger}}$$

$$E[L_{\text{extra}} \mid \text{no feature}] = 0$$

$$Var(E[L_{\text{extra}} \mid B]) = (L_b \cdot P_{\text{retrigger}})^2 \cdot HR_{fg} \cdot (1 - HR_{fg})$$

#### Combining Both Terms

$$Var(L_{\text{extra}}) = HR_{fg} \cdot L_b^2 \cdot P_{\text{retrigger}} (1 - P_{\text{retrigger}}) + P_{\text{retrigger}}^2 \cdot L_b^2 \cdot HR_{fg} (1 - HR_{fg})$$

---

### Step 4.2: Derivation of $Cov(K_r, L_{\text{extra}})$

By definition, covariance is:

$$Cov(K_r, L_{\text{extra}}) = E[K_r \cdot L_{\text{extra}}] - E[K_r] \cdot E[L_{\text{extra}}]$$

#### Case 1: Fixed Initial Award ($L_r = \text{const}$)

If every trigger awards the exact same number of spins $L_r$ (i.e., $L_3 = L_4 = L_5 = L_r$):

1. $E[K_r] = HR_{fg} \cdot L_r$
2. $E[L_{\text{extra}}] = HR_{fg} \cdot L_b \cdot P_{\text{retrigger}}$
3. $E[K_r \cdot L_{\text{extra}}] = HR_{fg} \cdot L_r \cdot \left( L_b \cdot P_{\text{retrigger}} \right)$

Substituting into covariance:

$$Cov(K_r, L_{\text{extra}}) = HR_{fg} \cdot L_r \cdot L_b \cdot P_{\text{retrigger}} - (HR_{fg} \cdot L_r) \cdot (HR_{fg} \cdot L_b \cdot P_{\text{retrigger}})$$

$$Cov(K_r, L_{\text{extra}}) = L_r \cdot L_b \cdot P_{\text{retrigger}} \cdot HR_{fg} \cdot (1 - HR_{fg})$$

#### Case 2: Variable Initial Award ($L_3 \neq L_4 \neq L_5$)

When scatter counts yield different initial spin awards $L_k \in \{L_3, L_4, L_5\}$ with combination counts $C[k]$:

$$E[K_r \cdot L_{\text{extra}}] = \frac{1}{N_r} \sum_{k=3}^{5} C[k] \cdot L_k \cdot \left[ L_b \left(1 - (1 - p_b)^{L_k}\right) \right]$$

$$Cov(K_r, L_{\text{extra}}) = \left( \frac{L_b}{N_r} \sum_{k=3}^{5} C[k] \cdot L_k \left(1 - (1 - p_b)^{L_k}\right) \right) - E[K_r] \cdot E[L_{\text{extra}}]$$

---

### Step 4.3: Final Expression for $Var(N_{fg})$

Combining all derived components:

$$Var(N_{fg}) = Var(K_r) + Var(L_{\text{extra}}) + 2 \cdot Cov(K_r, L_{\text{extra}})$$

For a fixed initial spin award $L_r$:

$$Var(N_{fg}) = Var(K_r) + L_b^2 P_{\text{retrigger}} HR_{fg} \left( 1 - HR_{fg} P_{\text{retrigger}} \right) + 2 L_r L_b P_{\text{retrigger}} HR_{fg} (1 - HR_{fg})$$

---

## 5. Total Expected Value (RTP)

$$EV = EV_r + q \cdot m \cdot EV_b$$

where the total expected free spins ratio per paid spin $q = E[N_{fg}]$ is:

$$q = E[K_r] + E[L_{\text{extra}}] = E[K_r] + HR_{fg} \cdot L_b \cdot P_{\text{retrigger}}$$

$$EV = EV_r + \left( E[K_r] + HR_{fg} \cdot L_b \cdot P_{\text{retrigger}} \right) \cdot m \cdot EV_b$$

---

## 6. Total Game Variance ($D$)

Applying the Law of Total Variance (Eve's Law) for the full cycle (1 paid spin + its single-retrigger constrained bonus series of $N_{fg}$ spins):

$$D = D_r + q \cdot m^2 \cdot D_b + (m \cdot EV_b)^2 \cdot Var(N_{fg})$$

Substituting the explicit components:

$$D = D_r + \left( E[K_r] + HR_{fg} L_b P_{\text{retrigger}} \right) m^2 D_b + (m EV_b)^2 \left[ Var(K_r) + Var(L_{\text{extra}}) + 2 Cov(K_r, L_{\text{extra}}) \right]$$

---

## Summary Table of Variables

| Variable | Formula / Source | Description |
| --- | --- | --- |
| **$N_r, N_b$** | $\prod r_{i,r}, \prod r_{i,b}$ | Combinatorial space sizes for regular and bonus reels |
| **$EV_r, D_r$** | $S_{tot,r}/N_r, \quad Q_r/N_r - EV_r^2$ | Unscaled EV and Variance of 1 base spin |
| **$EV_b, D_b$** | $S_{tot,b}/N_b, \quad Q_b/N_b - EV_b^2$ | Unscaled EV and Variance of 1 bonus spin |
| **$HR_{fg}$** | $C_{fg,r} / N_r$ | Overall Bonus Hit Rate (per paid spin) |
| **$p_b$** | $C_{fg,b} / N_b$ | Single-spin re-trigger probability on bonus reels |
| **$P_{\text{retrigger}}$** | $1 - (1 - p_b)^{\bar{L}_r}$ | Probability of hitting the single allowed re-trigger |
| **$Var(L_{\text{extra}})$** | *See Step 4.1* | Variance of re-triggered free spin count |
| **$Cov(K_r, L_{\text{extra}})$** | *See Step 4.2* | **Covariance between primary award and re-trigger** |
| **$q$** | $E[K_r] + HR_{fg} \cdot L_b \cdot P_{\text{retrigger}}$ | Total expected free spins per paid spin |
| **$Var(N_{fg})$** | $Var(K_r) + Var(L_{\text{extra}}) + 2 Cov(K_r, L_{\text{extra}})$ | **Total variance of free spin series length** |
| **$EV$** | $EV_r + q \cdot m \cdot EV_b$ | **Total Game Expected Value (RTP)** |
| **$D$** | $D_r + q \cdot m^2 \cdot D_b + (m \cdot EV_b)^2 \cdot Var(N_{fg})$ | **Total Game Variance ($D$)** |
| **$\sigma$** | $\sqrt{D}$ | Standard Deviation ($\sigma$) |
