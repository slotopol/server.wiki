# Mathematical Model for AGT / Egypt (Mini-Slot Multiplier)

This specification defines the closed-form equations for calculating Expected Value ($EV$), Variance ($DX$), **Skewness ($\gamma_1$)**, and **Excess Kurtosis ($\gamma_2$)** for **AGT / Egypt**. Each spin spins an independent $3\times 3$ mini-slot that determines a payout multiplier $M$ applied to the main reel spin result.

---

## 1. Mini-Slot Multiplier Distribution & Moments ($M$)

On every spin, an independent 3-reel mini-slot with equiprobable symbols `[1, 2, 3]` ($3^3 = 27$ total outcomes) awards a multiplier $m_k$ when three matching symbols land:

| Mini-Slot Outcome | Combinations | Probability ($p_k$) | Multiplier ($m_k$) |
| --- | --- | --- | --- |
| Triple ones `(1, 1, 1)` | $1$ | $1/27$ | $3$ |
| Triple twos `(2, 2, 2)` | $1$ | $1/27$ | $6$ |
| Triple threes `(3, 3, 3)` | $1$ | $1/27$ | $9$ |
| All other combinations | $24$ | $24/27$ | $1$ |

Raw moments of $M$ from order 1 through 4 ($E[M^k] = \sum p_k m_k^k$) and its variance $D_M$:

* **First Raw Moment (Mean Multiplier):**

$$\mu_M = E[M] = \frac{24 \cdot 1 + 3 + 6 + 9}{27} = \frac{42}{27} = \frac{14}{9} \approx 1.55556$$

* **Second Raw Moment & Variance:**

$$E[M^2] = \frac{24 \cdot 1 + 9 + 36 + 81}{27} = \frac{150}{27} = \frac{50}{9} \approx 5.55556$$

$$D_M = E[M^2] - \mu_M^2 = \frac{50}{9} - \left(\frac{14}{9}\right)^2 = \frac{254}{81} \approx 3.13580$$

* **Third & Fourth Raw Moments:**

$$E[M^3] = \frac{24 \cdot 1 + 27 + 216 + 729}{27} = \frac{996}{27} = \frac{332}{9} \approx 36.88889$$

$$E[M^4] = \frac{24 \cdot 1 + 81 + 1296 + 6561}{27} = \frac{7962}{27} = \frac{2654}{9} \approx 294.88889$$

---

## 2. Main Reel Brute-Force Counters & Base Moments ($X$)

Across a full combinatorial scan of $N$ main-reel outcomes, accumulate power sums of normalized spin payouts $x_n$ (strictly in **base bet multiples**, excluding the mini-slot multiplier $M$):

$$S_X = \sum_{n=1}^{N} x_n, \qquad Q_X = \sum_{n=1}^{N} x_n^2, \qquad S_{3,X} = \sum_{n=1}^{N} x_n^3, \qquad S_{4,X} = \sum_{n=1}^{N} x_n^4$$

Base raw moments and variance of $X$:

$$\mu_X = \frac{S_X}{N}, \qquad m_{2,X}' = \frac{Q_X}{N}, \qquad m_{3,X}' = \frac{S_{3,X}}{N}, \qquad m_{4,X}' = \frac{S_{4,X}}{N}$$

$$D_X = m_{2,X}' - \mu_X^2$$

---

## 3. Compound Spin Moments, Skewness ($\gamma_1$), and Excess Kurtosis ($\gamma_2$)

Because $M$ and $X$ are independent, the $k$-th raw moment of the total spin payout $W = M \cdot X$ equals the product of the corresponding raw moments ($E[W^k] = E[M^k] \cdot E[X^k]$):

1. **Expected Value ($EV$):**

$$EV = \mu_M \cdot \mu_X = \frac{14}{9} \cdot \mu_X$$

2. **Total Variance ($DX$) & Standard Deviation ($\sigma$):**

$$DX = E[M^2] \cdot m_{2,X}' - EV^2 = \frac{50}{9} \cdot \frac{Q_X}{N} - \left(\frac{14}{9}\mu_X\right)^2$$

Equivalently in terms of variances:

$$DX = E[M^2] D_X + D_M \mu_X^2 = \frac{50}{9} D_X + \frac{254}{81} \mu_X^2, \qquad \sigma = \sqrt{DX}$$

3. **Third & Fourth Central Moments ($\mu_3, \mu_4$):**
First compute the compound raw moments:

$$m_{3,W}' = E[M^3] \cdot m_{3,X}' = \frac{332}{9} \cdot \frac{S_{3,X}}{N}, \qquad m_{4,W}' = E[M^4] \cdot m_{4,X}' = \frac{2654}{9} \cdot \frac{S_{4,X}}{N}$$

Then convert to central moments about $\mu = EV$:

$$\mu_3 = m_{3,W}' - 3\mu \cdot DX - \mu^3$$

$$\mu_4 = m_{4,W}' - 4\mu \cdot \mu_3 - 6\mu^2 \cdot DX - \mu^4$$

4. **Skewness ($\gamma_1$) & Excess Kurtosis ($\gamma_2$):**

$$\gamma_1 = \frac{\mu_3}{\sigma^3} = \frac{\mu_3}{DX^{3/2}}, \qquad \gamma_2 = \frac{\mu_4}{\sigma^4} - 3 = \frac{\mu_4}{DX^2} - 3$$

> Note: If a specific game build leaves unmultiplied payouts $X_{\text{fixed}}$, such as scatters, outside the mini-slot multiplier so that $W = X_{\text{fixed}} + M \cdot X_{\text{mult}}$, include the cross-covariance term $2\mu_M \cdot \text{Cov}(X_{\text{fixed}}, X_{\text{mult}})$ in $DX$.

---

## Summary Table

| Metric | Formula | Notes |
| --- | --- | --- |
| **Mean Multiplier ($\mu_M$)** | $\dfrac{14}{9} \approx 1.55556$ | $E[M^2] = \frac{50}{9}$, $E[M^3] = \frac{332}{9}$, $E[M^4] = \frac{2654}{9}$ |
| **Total Expected Value ($EV$)** | $\dfrac{14}{9} \cdot \mu_X$ | Total RTP including mini-slot multiplier |
| **Total Variance ($DX$)** | $\dfrac{50}{9} \cdot \dfrac{Q_X}{N} - EV^2$ | Equivalent to $\frac{50}{9}D_X + \frac{254}{81}\mu_X^2$ |
| **3rd Central Moment ($\mu_3$)** | $\dfrac{332}{9}\dfrac{S_{3,X}}{N} - 3 EV \cdot DX - EV^3$ | Expressed in cubed base bet units |
| **4th Central Moment ($\mu_4$)** | $\dfrac{2654}{9}\dfrac{S_{4,X}}{N} - 4 EV \cdot \mu_3 - 6 EV^2 \cdot DX - EV^4$ | Expressed in fourth-power base bet units |
| **Skewness & Excess Kurtosis** | $\gamma_1 = \dfrac{\mu_3}{DX^{3/2}}, \quad \gamma_2 = \dfrac{\mu_4}{DX^2} - 3$ | Fed directly into Cornish–Fisher & Edgeworth adjustments |
