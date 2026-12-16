# Bonus Buy (Feature Buy) Pricing & Variance

This document defines the closed-form equations for pricing **Bonus Buy (Feature Buy)** modes and computing their payout variance, volatility index, bankroll requirements, convergence intervals, and higher-order distribution moments with explicit accounting for the free-spin win multiplier $m$.

---

## 1. Core Notation & Multiplier Scaling ($m$)

Unless explicitly stated otherwise, payout variables are expressed in **base bet multiples** ($\times\text{BaseBet}$), and $m \ge 1$ denotes the win multiplier applied to free-spin (and multiplier-scaled bonus) winnings:

* $W_{\text{trig}}$: Payout on the triggering spin in base bet multiples (unmultiplied by $m$, with mean $\mu_{\text{trig}}$ and variance $\text{Var}(W_{\text{trig}})$ ).
* $Y_{\text{fg}}$: Cumulative unmultiplied payout across a full free-spin bonus session (before applying $m$), with mean $\mu_{Y,\text{fg}} = E[Y_{\text{fg}}]$ and variance $DX_{Y,\text{fg}} = \text{Var}(Y_{\text{fg}})$.
* $m$: Free-spin win multiplier applied to bonus session winnings (e.g., $m = 1$, $m = 3$, $m = 5$).
* $RTP_{\text{buy}}$: Target return-to-player ratio for the Bonus Buy feature (e.g., $0.960$ or $0.965$).

---

## 2. Bonus Buy Fair Price $C_{\text{buy}}(m)$

The expected total payout of a purchased bonus round (in base bet multiples) is:

$$E[W_{\text{bonus}}(m)] = \mu_{\text{trig}} + m \cdot \mu_{Y,\text{fg}}$$

Dividing expected bonus payout by the target feature return $RTP_{\text{buy}}$ yields the fair Bonus Buy cost $C_{\text{buy}}(m)$ in base bet multiples:

$$C_{\text{buy}}(m) = \frac{\mu_{\text{trig}} + m \cdot \mu_{Y,\text{fg}}}{RTP_{\text{buy}}}$$

### Special Cases

1. **Zero Trigger Payout ($\mu_{\text{trig}} = 0$):**

$$C_{\text{buy}}(m) = m \cdot C_{\text{buy}}(1)$$

The feature buy price scales strictly linearly with $m$ (for example, $m = 3$ increases the cost by exactly $3\times$).
2. **Non-Zero Trigger Payout ($\mu_{\text{trig}} > 0$):**

$$C_{\text{buy}}(m) = m \cdot C_{\text{buy}}(1) - (m - 1)\frac{\mu_{\text{trig}}}{RTP_{\text{buy}}}$$

When $\mu_{Y,\text{fg}} \gg \mu_{\text{trig}}$, the price increases by slightly less than $m\times$ ($\approx m\times$) because $W_{\text{trig}}$ is not multiplied by $m$.

---

## 3. Bonus Round Variance & Buy-Normalized Metrics

Because the triggering spin payout $W_{\text{trig}}$ and the bonus session payout $Y_{\text{fg}}$ are independent across feature triggers, the unnormalized variance of a purchased bonus round (in squared base bets) is:

$$DX_{\text{bonus}}(m) = \text{Var}(W_{\text{trig}}) + m^2 \cdot DX_{Y,\text{fg}}$$

> If the Bonus Buy deterministically awards a fixed trigger payout, then $\text{Var}(W_{\text{trig}}) = 0$ and $DX_{\text{bonus}}(m) = m^2 \cdot DX_{Y,\text{fg}}$.

### A. Buy-Cost Normalized Payouts

To evaluate the Bonus Buy mode on a per-purchase basis where one feature buy costs $C_{\text{buy}}(m)$ base bets, define the normalized single-buy return variable:

$$\widetilde{X}_{\text{buy}}(m) = \frac{W_{\text{bonus}}(m)}{C_{\text{buy}}(m)}$$

Its mean and variance per feature purchase are:

$$\widetilde{\mu}_{\text{buy}}(m) = \frac{\mu_{\text{trig}} + m \cdot \mu_{Y,\text{fg}}}{C_{\text{buy}}(m)} = RTP_{\text{buy}}$$

$$\widetilde{DX}_{\text{buy}}(m) = \frac{\text{Var}(W_{\text{trig}}) + m^2 \cdot DX_{Y,\text{fg}}}{\big(C_{\text{buy}}(m)\big)^2}, \qquad \widetilde{\sigma}_{\text{buy}}(m) = \sqrt{\widetilde{DX}_{\text{buy}}(m)}$$

* When $\mu_{\text{trig}} = 0$ and $\text{Var}(W_{\text{trig}}) = 0$, the factor $m^2$ cancels out completely in $`\widetilde{DX}_{\text{buy}}(m)`$, leaving normalized variance, Volatility Index ($`\widetilde{VI}_{\text{buy}}`$), peak risk horizon ($`N_{\max,\text{buy}}`$), and convergence interval ($CI_{\text{buy}}$) invariant to $m$, while base-bet bankroll requirements scale linearly with $m$.

### B. Volatility Index, Convergence, and Bankroll Formulas

Using confidence factor $Z$ ($Z_{\text{one}}$ for one-sided risk, $Z_{\text{two}}$ for two-sided confidence intervals):

* **Buy Volatility Index (in Feature Buy units):**

$$\widetilde{VI}_{\text{buy}}(m) = Z_{\text{two}} \cdot \widetilde{\sigma}_{\text{buy}}(m)$$

* **Convergence Interval (in Feature Purchases):**

$$CI_{\text{buy}}(m) = \frac{Z_{\text{one}}^2 \cdot \widetilde{DX}_{\text{buy}}(m)}{(1 - RTP_{\text{buy}})^2}$$

* **Peak Casino Risk Horizon (in Feature Purchases):**

$$N_{\max,\text{buy}}(m) = \frac{Z_{\text{one}}^2 \cdot \widetilde{DX}_{\text{buy}}(m)}{4(1 - RTP_{\text{buy}})^2} = \frac{CI_{\text{buy}}(m)}{4}$$

* **Peak Casino Bankroll (in Feature Buy units and in Base Bets):**

$$\widetilde{BR}_{\text{casino, max, buy}}(m) = \frac{Z_{\text{one}}^2 \cdot \widetilde{DX}_{\text{buy}}(m)}{4(1 - RTP_{\text{buy}})}$$

$$BR_{\text{casino, max, buy}}^{\text{(base bets)}}(m) = \widetilde{BR}_{\text{casino, max, buy}}(m) \cdot C_{\text{buy}}(m) = \frac{Z_{\text{one}}^2 \cdot DX_{\text{bonus}}(m)}{4\big(C_{\text{buy}}(m) - E[W_{\text{bonus}}(m)]\big)}$$

* **Peak Player Bankroll at $N_{\max,\text{buy}}(m)$ (in Base Bets):**

$$BR_{\text{player, max, buy}}^{\text{(base bets)}}(m) = 3 \cdot BR_{\text{casino, max, buy}}^{\text{(base bets)}}(m)$$

---

## 4. Higher-Order Moments Under Multiplier $m$

For independent $W_{\text{trig}}$ and $Y_{\text{fg}}$, the central moments of the unnormalized bonus round payout $W_{\text{bonus}}(m) = W_{\text{trig}} + m \cdot Y_{\text{fg}}$ (in base bets) are:

$$\mu_{3,\text{bonus}}(m) = \mu_3(W_{\text{trig}}) + m^3 \cdot \mu_3(Y_{\text{fg}})$$

$$\mu_{4,\text{bonus}}(m) = \mu_4(W_{\text{trig}}) + m^4 \cdot \mu_4(Y_{\text{fg}}) + 6 m^2 \cdot \text{Var}(W_{\text{trig}}) \cdot DX_{Y,\text{fg}}$$

When $\text{Var}(W_{\text{trig}}) = \mu_3(W_{\text{trig}}) = \mu_4(W_{\text{trig}}) = 0$, skewness $\gamma_1$ and excess kurtosis $\gamma_2$ are invariant to $m$:

$$\gamma_{1,\text{bonus}}(m) = \frac{m^3 \mu_3(Y_{\text{fg}})}{\big(m \sigma(Y_{\text{fg}})\big)^3} = \gamma_{1,\text{bonus}}(1), \qquad \gamma_{2,\text{bonus}}(m) = \frac{m^4 \mu_4(Y_{\text{fg}})}{\big(m \sigma(Y_{\text{fg}})\big)^4} - 3 = \gamma_{2,\text{bonus}}(1)$$

---

## Summary Table

| Metric | Formula | Units / Notes |
| --- | --- | --- |
| **Fair Feature Buy Price** | $C_{\text{buy}}(m) = \dfrac{\mu_{\text{trig}} + m \cdot \mu_{Y,\text{fg}}}{RTP_{\text{buy}}}$ | Base bets; scales $\approx m\times$ (exact $m\times$ if $\mu_{\text{trig}} = 0$) |
| **Raw Bonus Variance** | $DX_{\text{bonus}}(m) = \text{Var}(W_{\text{trig}}) + m^2 \cdot DX_{Y,\text{fg}}$ | Squared base bets |
| **Normalized Buy Variance** | $`\widetilde{DX}_{\text{buy}}(m) = \dfrac{DX_{\text{bonus}}(m)}{C_{\text{buy}}(m)^2}`$ | Squared Feature Buy units |
| **Buy Convergence ($CI_{\text{buy}}$)** | $`\dfrac{Z_{\text{one}}^2 \cdot \widetilde{DX}_{\text{buy}}(m)}{(1 - RTP_{\text{buy}})^2}`$ | Number of Feature Purchases |
| **Peak Casino Risk ($N_{\max,\text{buy}}$)** | $`\dfrac{Z_{\text{one}}^2 \cdot \widetilde{DX}_{\text{buy}}(m)}{4(1 - RTP_{\text{buy}})^2}`$ | Number of Feature Purchases |
| **Peak Casino Bankroll** | $\dfrac{Z_{\text{one}}^2 \cdot DX_{\text{bonus}}(m)}{4\big(C_{\text{buy}}(m) - E[W_{\text{bonus}}(m)]\big)}$ | Base bets |
