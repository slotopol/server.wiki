
# Mathematical Model: Dual-Reel Set (Recursive Re-Triggers)

This document outlines the closed-form formulas for calculating the Expected Value ($EV$ / $RTP$), Variance ($D$), and Overall Bonus Hit Rate ($HR_{fg}$) of a slot game utilizing **two independent reel sets**:

1. **Regular (Base) Reel Set** — used during paid spins.
2. **Bonus Reel Set** — used during free spins.

In this model, $EV_b$ and $D_b$ represent the unscaled statistics of the bonus reels. The multiplier $m$ is applied explicitly in the overall formulas.

---

## 1. Combinatorial Scope & Counters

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
* **$C_{fg,b}$**: Total count of bonus combinations triggering a re-trigger.
* **$C_{fs,b}$**: Total count of free spins awarded during re-triggers ($\sum L_{k,b}$).
* **$Q_{fs,b}$**: Sum of squared free spin series lengths from re-triggers ($\sum L_{k,b}^2$).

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

## 3. Initial & Re-trigger Statistics

### A. Base Game Parameters ($K_r$)

* **Base Hit Rate ($HR_{fg,r}$):** Probability of triggering a bonus session from a base spin:

$$HR_{fg,r} = \frac{C_{fg,r}}{N_r}$$

* **Expected Initial Free Spins ($E[K_r]$):**

$$E[K_r] = \frac{C_{fs,r}}{N_r}$$

* **Second Moment ($E[K_r^2]$):**

$$E[K_r^2] = \frac{Q_{fs,r}}{N_r}$$

* **Variance ( $Var(K_r)$ ):**

$$Var(K_r) = E[K_r^2] - E[K_r]^2 = \frac{Q_{fs,r}}{N_r} - \left(\frac{C_{fs,r}}{N_r}\right)^2$$

### B. Bonus Game Parameters ($K_b$)

* **Re-trigger Hit Rate ($HR_{fg,b}$):** Probability of a re-trigger during 1 bonus spin:

$$HR_{fg,b} = \frac{C_{fg,b}}{N_b}$$

* **Expected Re-triggered Free Spins ($E[K_b]$):**

$$E[K_b] = \frac{C_{fs,b}}{N_b}$$

* **Second Moment ($E[K_b^2]$):**

$$E[K_b^2] = \frac{Q_{fs,b}}{N_b}$$

* **Variance ( $Var(K_b)$ ):**

$$Var(K_b) = E[K_b^2] - E[K_b]^2 = \frac{Q_{fs,b}}{N_b} - \left(\frac{C_{fs,b}}{N_b}\right)^2$$

---

## 4. Overall Bonus Hit Rate & Free Spin Totals

### A. Primary Trigger Hit Rate ($HR_{fg}$)

The probability of entering a Free Games feature from a single paid base spin is:

$$HR_{fg} = HR_{fg,r} = \frac{C_{fg,r}}{N_r}$$

### B. Average Total Re-triggers per Feature Entry ($E[T_{re}]$)

When a bonus session is entered, the average number of additional re-trigger events occurring across the full recursive series is:

$$E[T_{re}] = \frac{E[K_r] \cdot HR_{fg,b}}{1 - E[K_b]}$$

### C. Total Expected Free Spins Ratio ($q$)

The overall expected number of free spins generated per paid spin ($q = E[N_{fg}]$) is:

$$q = \frac{E[K_r]}{1 - E[K_b]} = \frac{C_{fs,r} \cdot N_b}{N_r \cdot (N_b - C_{fs,b})}$$

### D. Variance of Total Free Spins ( $Var(N_{fg})$ )

$$Var(N_{fg}) = \frac{Var(K_r)}{(1 - E[K_b])^2} + \frac{E[K_r] \cdot Var(K_b)}{(1 - E[K_b])^3}$$

---

## 5. Total Expected Value (RTP)

Explicitly applying the multiplier $m$ to the raw bonus expected value $EV_b$:

$$EV = EV_r + q \cdot m \cdot EV_b = EV_r + \frac{E[K_r]}{1 - E[K_b]} \cdot m \cdot EV_b$$

---

## 6. Total Game Variance ($D$)

Applying the Law of Total Variance (Eve's Law) for the full cycle (1 paid spin + its resulting random series of $N_{fg}$ bonus spins), with $m$ factored explicitly into payout volatility and expectations:

$$D = D_r + q \cdot m^2 \cdot D_b + (m \cdot EV_b)^2 \cdot Var(N_{fg})$$

Substituting the expression for $Var(N_{fg})$ yields the expanded closed form:

$$D = D_r + q \cdot m^2 \cdot D_b + (m \cdot EV_b)^2 \left( \frac{Var(K_r)}{(1 - E[K_b])^2} + \frac{E[K_r] \cdot Var(K_b)}{(1 - E[K_b])^3} \right)$$

---

## Summary Table of Variables

| Variable | Formula / Source | Description |
| --- | --- | --- |
| **$N_r, N_b$** | $\prod r_{i,r}, \prod r_{i,b}$ | Search space size for regular and bonus reels |
| **$EV_r$** | $S_{tot,r} / N_r$ | Unscaled EV of 1 base spin |
| **$D_r$** | $(Q_r / N_r) - EV_r^2$ | Unscaled Variance of 1 base spin |
| **$EV_b$** | $S_{tot,b} / N_b$ | Unscaled EV of 1 bonus spin |
| **$D_b$** | $(Q_b / N_b) - EV_b^2$ | Unscaled Variance of 1 bonus spin |
| **$HR_{fg}$** | $C_{fg,r} / N_r$ | **Overall Bonus Hit Rate (per paid spin)** |
| **$HR_{fg,b}$** | $C_{fg,b} / N_b$ | Re-trigger probability per single bonus spin |
| **$E[K_r], E[K_b]$** | $C_{fs,r} / N_r, \quad C_{fs,b} / N_b$ | Primary and re-triggered free spins expected per spin |
| **$Var(K_r), Var(K_b)$** | $(Q_{fs} / N) - E[K]^2$ | Variances of primary and re-triggered free spin awards |
| **$q$** | $E[K_r] / (1 - E[K_b])$ | Expected total free spins per paid spin |
| **$Var(N_{fg})$** | $\frac{Var(K_r)}{(1 - E[K_b])^2} + \frac{E[K_r] Var(K_b)}{(1 - E[K_b])^3}$ | Variance of total free spin series length |
| **$EV$** | $EV_r + q \cdot m \cdot EV_b$ | **Total Game Expected Value (RTP)** |
| **$D$** | $D_r + q \cdot m^2 \cdot D_b + (m \cdot EV_b)^2 \cdot Var(N_{fg})$ | **Total Game Variance ($D$)** |
| **$\sigma$** | $\sqrt{D}$ | Standard Deviation ($\sigma$) |
