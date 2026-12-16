# Mathematical Model for Novomatic / Fairy Queen

This document defines the closed-form equations for calculating Expected Value ($EV$) and Variance ($DX$) of **Novomatic / Fairy Queen** from base-game combinatorial statistics and an array of brute-force free-game snapshots indexed by active bonus symbol $i \in \{1, \dots, M\}$.

Unlike *Book of Ra* (where one bonus symbol is chosen once per bonus series), *Fairy Queen* selects a bonus symbol **independently before each individual free spin** and expands it across the leftmost 2 or 3 reels. Consequently, the free-spin round is modeled as a mixture distribution over bonus symbols with independent recursive retriggers.

---

## 1. Input Notation & Reel Brute-Force Counters

All payout totals are expressed in **base bet multiples** ($\times\text{BaseBet}$).

### A. Regular (Base) Reels ($N_r$ Combinations)

* $\mu_r = \frac{S_r}{N_r}$: Expected payout of one regular base spin.
* $D_r = \frac{Q_r}{N_r} - \mu_r^2$: Variance of one regular base spin.
* $p_r = \frac{C_{\text{trig}, r}}{N_r}$: Probability of triggering a free-game series of $L_r$ spins (typically $L_r = 10$) on a regular spin.
* $HR_{\text{fg}} = p_r$: Free-game hit rate per paid base spin.
* $\mu_{\text{tr}} = \frac{S_{\text{tf}, r}}{C_{\text{trig}, r}}$ (for $C_{\text{trig}, r} > 0$, else $0$): Mean payout on a triggering base spin (including scatter and line wins).
* $C_{\text{tr}} = p_r \cdot (\mu_{\text{tr}} - \mu_r)$: Covariance between the regular spin payout $X_r$ and the free-game trigger indicator $I_r \in \{0, 1\}$.

### B. Free-Game Reels Across Bonus Symbols ($i = 1, \dots, M$)

For each bonus symbol $i$ with selection weight $w_i$ ($\sum_{i=1}^{M} w_i = 1$) and brute-force combination count $N_{f, i}$ over the remaining right reels:

* $\mu_{f, i} = \frac{S_{f, i}}{N_{f, i}}$: Conditional mean payout of one free spin with bonus symbol $i$.
* $D_{f, i} = \frac{Q_{f, i}}{N_{f, i}} - \mu_{f, i}^2$: Conditional variance of one free spin with bonus symbol $i$.
* $p_{f, i} = \frac{C_{\text{trig}, f, i}}{N_{f, i}}$: Conditional retrigger probability ($+L_f$ free spins, typically $L_f = 10$) with bonus symbol $i$.
* $\mu_{\text{tf}, i} = \frac{S_{\text{tf}, f, i}}{C_{\text{trig}, f, i}}$ (for $C_{\text{trig}, f, i} > 0$, else $0$): Conditional mean free-spin payout given a retrigger with symbol $i$.

---

## 2. Mixture Parameters for One Average Free Spin

Because symbol $i$ is drawn independently with probability $w_i$ prior to each free spin, one average free spin is a mixture of $M$ conditional distributions:

* **Mean Free-Spin Payout ($\mu_{\text{fg}}$):**

$$\mu_{\text{fg}} = \sum_{i=1}^{M} w_i \cdot \mu_{f, i}$$

* **Free-Spin Variance ($D_{\text{fg}}$):**

$$D_{\text{fg}} = \sum_{i=1}^{M} w_i \cdot D_{f, i} + \sum_{i=1}^{M} w_i \cdot (\mu_{f, i} - \mu_{\text{fg}})^2 = \left(\sum_{i=1}^{M} w_i \cdot \frac{Q_{f, i}}{N_{f, i}}\right) - \mu_{\text{fg}}^2$$

* **Retrigger Probability per Free Spin ($p_f$):**

$$p_f = \sum_{i=1}^{M} w_i \cdot p_{f, i}$$

* **Mean Retrigger Spin Payout ($\mu_{\text{tf}}$) & Retrigger Covariance ($C_{\text{tf}}$):**

$$\mu_{\text{tf}} = \begin{cases} \dfrac{1}{p_f} \displaystyle\sum_{i=1}^{M} w_i \cdot p_{f, i} \cdot \mu_{\text{tf}, i}, & p_f > 0 \\ 0, & p_f = 0 \end{cases}$$

$$C_{\text{tf}} = p_f \cdot (\mu_{\text{tf}} - \mu_{\text{fg}}) = \sum_{i=1}^{M} w_i \cdot p_{f, i} \cdot (\mu_{\text{tf}, i} - \mu_{\text{fg}})$$

---

## 3. Retrigger Series Length & Expected Value ($EV$)

With initial free spins $L_r$, retrigger award $L_f$, and retrigger probability $p_f$ (requiring $L_f \cdot p_f < 1$):

* **Expected Total Free Spins per Bonus Trigger ($\langle L \rangle$):**

$$\langle L \rangle = \frac{L_r}{1 - L_f \cdot p_f}$$

* **Expected Retriggers per Bonus Trigger ($E[K]$):**

$$E[K] = \langle L \rangle \cdot p_f = \frac{L_r \cdot p_f}{1 - L_f \cdot p_f}$$

* **Expected Free Spins per Paid Base Spin ($q$):**

$$q = p_r \cdot \langle L \rangle = \frac{p_r \cdot L_r}{1 - L_f \cdot p_f}$$

* **Total Expected Value ($EV$):**

$$EV = \mu_r + q \cdot \mu_{\text{fg}} = \mu_r + \frac{p_r \cdot L_r}{1 - L_f \cdot p_f} \cdot \mu_{\text{fg}}$$

---

## 4. Recursive Free-Spin Variance & Total Variance ($DX$)

### A. Single Recursive Free-Spin Block Variance ($D_{\text{bf}}$)

Let $\mu_{\text{sf}}$ denote the expected payout of a recursive retrigger sub-series of $L_f$ spins:

$$\mu_{\text{sf}} = \frac{L_f \cdot \mu_{\text{fg}}}{1 - L_f \cdot p_f}$$

Accounting for within-spin variance $D_{\text{fg}}$, Bernoulli retrigger variance $p_f(1 - p_f)\mu_{\text{sf}}^2$, and trigger covariance $2 C_{\text{tf}} \mu_{\text{sf}}$ across recursive branches gives:

$$D_{\text{bf}} = \frac{D_{\text{fg}} + p_f (1 - p_f) \cdot \mu_{\text{sf}}^2 + 2 \cdot C_{\text{tf}} \cdot \mu_{\text{sf}}}{1 - L_f \cdot p_f}$$

### B. Full Bonus Round Mean & Variance ($\mu_{\text{bon}}, D_{\text{bon}}$)

Across the $L_r$ initial free spins and their independent recursive retrigger trees:

$$\mu_{\text{bon}} = \langle L \rangle \cdot \mu_{\text{fg}} = \frac{L_r \cdot \mu_{\text{fg}}}{1 - L_f \cdot p_f}$$

$$D_{\text{bon}} = L_r \cdot D_{\text{bf}}$$

### C. Total Cycle Variance ($DX$)

Combining the regular base spin payout $X_r$ (variance $D_r$) with the triggered bonus series (probability $p_r$, mean $\mu_{\text{bon}}$, variance $D_{\text{bon}}$, and trigger covariance $C_{\text{tr}}$):

$$DX = D_r + p_r \cdot D_{\text{bon}} + p_r (1 - p_r) \cdot \mu_{\text{bon}}^2 + 2 \cdot C_{\text{tr}} \cdot \mu_{\text{bon}}$$

---

## Summary Table

| Quantity | Formula | Notes |
| --- | --- | --- |
| **Average Free Spin ($\mu_{\text{fg}}$)** | $\sum_{i=1}^{M} w_i \mu_{f, i}$ | Weighted across all bonus symbol states $i$ |
| **Free-Spin Variance ($D_{\text{fg}}$)** | $\left(\sum_{i=1}^{M} w_i \frac{Q_{f, i}}{N_{f, i}}\right) - \mu_{\text{fg}}^2$ | Captures both intra-symbol and inter-symbol variance |
| **Total Free Spins ($\langle L \rangle$)** | $\dfrac{L_r}{1 - L_f p_f}$ | Includes all recursive retriggers |
| **Total Expected Value ($EV$)** | $\mu_r + \dfrac{p_r L_r}{1 - L_f p_f}\mu_{\text{fg}}$ | Combined base + free-game RTP |
| **Recursive Block Var ($D_{\text{bf}}$)** | $\dfrac{D_{\text{fg}} + p_f(1 - p_f)\mu_{\text{sf}}^2 + 2 C_{\text{tf}}\mu_{\text{sf}}}{1 - L_f p_f}$ | Where $\mu_{\text{sf}} = \frac{L_f \mu_{\text{fg}}}{1 - L_f p_f}$ |
| **Total Variance ($DX$)** | $D_r + p_r D_{\text{bon}} + p_r(1 - p_r)\mu_{\text{bon}}^2 + 2 C_{\text{tr}}\mu_{\text{bon}}$ | With $D_{\text{bon}} = L_r D_{\text{bf}}$ and $\mu_{\text{bon}} = \langle L \rangle \mu_{\text{fg}}$ |
