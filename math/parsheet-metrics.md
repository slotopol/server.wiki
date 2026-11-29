
# PAR Sheet Statistical Metrics: Volatility, Bankroll, Convergence, and Hit Quantiles

This document defines the closed-form equations used in Probability Accounting Report (PAR) sheets to evaluate game volatility, confidence intervals, casino/player bankroll requirements, convergence horizons, and event occurrence quantiles.

All interval metrics are derived from the game's core cycle statistics:

* **$EV$**: Total Expected Value (Return to Player, expressed as a decimal fraction of base bet, e.g., $0.9650$).
* **$DX$**: Total Game Variance per base bet cycle.
* **$\sigma = \sqrt{DX}$**: Standard Deviation per base bet cycle.
* **$HR_{fg}$**: Overall Free Spins Hit Rate per paid spin.
* **$HR_{mw}$**: Major / Max Win Hit Rate per paid spin cycle.

---

## 1. Standard Normal $Z$-Quantile Calculation ($\text{erf}^{-1}$)

Under the Central Limit Theorem (CLT), the cumulative payout over $N$ independent spins converges to a normal distribution. For a target confidence level $P_{\text{conf}} \in (0, 1)$ (e.g., $0.90$, $0.95$, $0.99$), the standard normal quantile $Z$ is computed directly from the inverse error function $\text{erf}^{-1}(x)$:

### A. Two-Sided Confidence Interval ($Z_{\text{two}}$)

Used for symmetric RTP confidence bands ($EV \pm \Delta$) and the standard Volatility Index ($VI$), leaving $\frac{1 - P_{\text{conf}}}{2}$ probability in each tail:

$$Z_{\text{two}}(P_{\text{conf}}) = \sqrt{2} \cdot \text{erf}^{-1}\left( P_{\text{conf}} \right)$$

### B. One-Sided Confidence Interval ($Z_{\text{one}}$)

Used for risk-of-ruin and bankroll calculations (where only the adverse tail threatens the casino or player), leaving $1 - P_{\text{conf}}$ probability in a single tail:

$$Z_{\text{one}}(P_{\text{conf}}) = \sqrt{2} \cdot \text{erf}^{-1}\left( 2 P_{\text{conf}} - 1 \right)$$

### Reference $Z$-Values

| Confidence Level ($P_{\text{conf}}$) | Two-Sided $Z_{\text{two}}$ | One-Sided $Z_{\text{one}}$ |
| --- | --- | --- |
| **$90\%$ ($0.90$)** | $1.6449$ | $1.2816$ |
| **$95\%$ ($0.95$)** | $1.9600$ | $1.6449$ |
| **$99\%$ ($0.99$)** | $2.5758$ | $2.3263$ |
| **$99.9\%$ ($0.999$)** | $3.2905$ | $3.0902$ |

---

## 2. Volatility Index ($VI$)

The **Volatility Index ($VI$)** quantifies the single-spin standard deviation scaled by the chosen two-sided confidence factor $Z = Z_{\text{two}}(P_{\text{conf}})$ (typically $Z = 1.96$ for $95\%$ confidence):

$$VI = Z \cdot \sigma = Z \cdot \sqrt{DX}$$

*(Note: Expressed in base bet multiples; multiply by $100\%$ when reporting $EV$ and $VI$ as percentages.)*

---

## 3. Payout Spread & RTP Confidence Interval over $N$ Spins

Over a session of $N$ independent paid spins, the standard error of the mean RTP decreases proportionally to $\sqrt{N}$:

$$\Delta(N) = \frac{VI}{\sqrt{N}} = \frac{Z \cdot \sigma}{\sqrt{N}}$$

### Actual RTP Confidence Band

$$RTP_{\text{actual}}(N) \in \left[ EV - \frac{Z \cdot \sigma}{\sqrt{N}}, \;\; EV + \frac{Z \cdot \sigma}{\sqrt{N}} \right]$$

### Cumulative Payout Confidence Band (in Base Bets)

$$W(N) \in \left[ N \cdot EV - Z \cdot \sigma \sqrt{N}, \;\; N \cdot EV + Z \cdot \sigma \sqrt{N} \right]$$

---

## 4. Casino Bankroll Requirement ($BR_{\text{casino}}$) & Peak Risk Point

Assuming a positive house edge $h = 1 - EV > 0$, casino reserve calculations use the **one-sided** confidence quantile $Z = Z_{\text{one}}(P_{\text{conf}})$ to protect against adverse upward variance swings.

### A. Bankroll for a Finite Interval of $N$ Spins

Over $N$ spins, expected house profit is $N(1 - EV)$ while the adverse player win deviation is $Z \cdot \sigma \sqrt{N}$. The required casino reserve (in base bets) is:

$$BR_{\text{casino}}(N) = \max\Big(0, \;\; Z \cdot \sigma \sqrt{N} - N \cdot (1 - EV)\Big)$$

### B. Point of Maximum Bankroll Exposure ($N_{\max}$)

Because variance grows as $\sqrt{N}$ while house hold grows linearly as $N$, casino exposure reaches a unique global maximum before declining to zero. Setting $\frac{d}{dN} BR_{\text{casino}}(N) = 0$:

$$\frac{Z \cdot \sigma}{2\sqrt{N}} - (1 - EV) = 0 \implies N_{\max} = \left( \frac{Z \cdot \sigma}{2 \cdot (1 - EV)} \right)^2 = \frac{Z^2 \cdot DX}{4 \cdot (1 - EV)^2}$$

### C. Maximum Casino Bankroll for Infinite Spins ($N \to \infty$)

Evaluating $BR_{\text{casino}}(N)$ at $N = N_{\max}$ yields the absolute peak reserve required to cover **any** finite or infinite spin horizon at confidence level $P_{\text{conf}}$:

$$BR_{\text{casino, max}} = \frac{Z^2 \cdot \sigma^2}{4 \cdot (1 - EV)} = \frac{Z^2 \cdot DX}{4 \cdot (1 - EV)}$$

---

## 5. Convergence Interval ($CI$)

The **Convergence Interval ($CI$)** is the spin count at which the upper confidence bound of the realized RTP reaches the break-even threshold of $100\%$ ($1.0$), meaning positive variance fluctuations no longer overcome the house edge ($1 - EV$).

### A. Primary One-Sided Definition ($CI_{\text{one}}$)

Because exceeding break-even ($RTP_{\text{actual}}(N) > 1.0$) is a single-tail event, strict statistical consistency with bankroll and risk-of-ruin metrics requires the **one-sided** quantile $Z_{\text{one}} = \sqrt{2} \cdot \text{erf}^{-1}(2 P_{\text{conf}} - 1)$:

$$P\Big(RTP_{\text{actual}}(CI) > 1.0\Big) \le 1 - P_{\text{conf}} \implies EV + \frac{Z_{\text{one}} \cdot \sigma}{\sqrt{CI_{\text{one}}}} = 1$$

Solving for $CI_{\text{one}}$ yields:

$$CI_{\text{one}} = \left( \frac{Z_{\text{one}} \cdot \sigma}{1 - EV} \right)^2 = \frac{Z_{\text{one}}^2 \cdot DX}{(1 - EV)^2}$$

*(Note: Under the one-sided quantile convention, $CI_{\text{one}} = 4 \cdot N_{\max}$. At $N = CI_{\text{one}}$, expected house profit equals the adverse one-sided variance swing, so $BR_{\text{casino}}(CI_{\text{one}}) = 0$ and the player bankroll formula $BR_{\text{player}}(CI_{\text{one}}) = \frac{2 \cdot Z_{\text{one}}^2 \cdot DX}{1 - EV}$ maintains exact quantile parity.)*

### B. Symmetric Two-Sided Convention ($CI_{\text{two}}$)

In PAR sheets that define convergence using the symmetric two-sided RTP confidence band $\left[EV - \Delta(N), \; EV + \Delta(N)\right]$ with $Z_{\text{two}} = \sqrt{2} \cdot \text{erf}^{-1}(P_{\text{conf}})$, the upper bound crosses $1.0$ at:

$$CI_{\text{two}} = \left( \frac{Z_{\text{two}} \cdot \sigma}{1 - EV} \right)^2 = \frac{Z_{\text{two}}^2 \cdot DX}{(1 - EV)^2}$$

### C. Relationship Between $CI_{\text{one}}$ and $CI_{\text{two}}$

For any given confidence level $P_{\text{conf}}$, the two horizons are linked by the squared ratio of their respective normal quantiles:

$$CI_{\text{two}} = CI_{\text{one}} \cdot \left( \frac{Z_{\text{two}}}{Z_{\text{one}}} \right)^2 = CI_{\text{one}} \cdot \left( \frac{\text{erf}^{-1}(P_{\text{conf}})}{\text{erf}^{-1}(2 P_{\text{conf}} - 1)} \right)^2$$

* At $P_{\text{conf}} = 95\%$, $\left(\frac{1.9600}{1.6449}\right)^2 \approx 1.4199$, meaning $CI_{\text{two}}$ requires approximately $42\%$ more spins than $CI_{\text{one}}$ (since a two-sided $95\%$ band restricts the upper tail to $2.5\%$ rather than $5\%$).
* When substituting $CI_{\text{two}}$ into $BR_{\text{player}}(N)$, both terms must explicitly carry the chosen quantile $Z_{\text{two}}$ to avoid mixing confidence levels:

$$BR_{\text{player}}(CI_{\text{two}}) = CI_{\text{two}} \cdot (1 - EV) + Z_{\text{two}} \cdot \sigma \sqrt{CI_{\text{two}}} = \frac{2 \cdot Z_{\text{two}}^2 \cdot DX}{1 - EV}$$

---

## 6. Player Bankroll Requirement ($BR_{\text{player}}$)

For a player facing a negative expected return ($EV < 1$), bankroll requirements use the **one-sided** quantile $Z = Z_{\text{one}}(P_{\text{conf}})$ to prevent ruin across $N$ spins:

### A. Bankroll to Complete a Target Horizon of $N$ Spins

$$BR_{\text{player}}(N) = N \cdot (1 - EV) + Z \cdot \sigma \sqrt{N}$$

### B. Bankroll to Reach the Convergence Interval ($N = CI$)

Substituting $N = CI = \frac{Z^2 \cdot DX}{(1 - EV)^2}$:

$$BR_{\text{player}}(CI) = \underbrace{\frac{Z^2 \cdot DX}{1 - EV}}_{\text{Expected Loss}} + \underbrace{\frac{Z^2 \cdot DX}{1 - EV}}_{\text{Variance Drawdown}} = \frac{2 \cdot Z^2 \cdot DX}{1 - EV} = 2 \cdot CI \cdot (1 - EV)$$

---

## 7. Spins Required for Guaranteed Free Spins ($N_{fg,\text{conf}}$)

Free spin triggers follow a geometric distribution with single-spin success probability $HR_{fg}$. The probability of observing at least one bonus trigger within $N$ spins is $1 - (1 - HR_{fg})^N$.

To guarantee at least one free spin feature with confidence $P_{\text{conf}} \in (0, 1)$:

$$1 - (1 - HR_{fg})^N \ge P_{\text{conf}} \implies N_{fg,\text{conf}} = \left\lceil \frac{\ln(1 - P_{\text{conf}})}{\ln(1 - HR_{fg})} \right\rceil$$

---

## 8. Spins Required for Guaranteed Major / Max Win ($N_{mw,\text{conf}}$)

Given the per-cycle probability $HR_{mw}$ of hitting a major or maximum win threshold, the number of paid spins required to achieve at least one such event with confidence $P_{\text{conf}} \in (0, 1)$ is:

$$N_{mw,\text{conf}} = \left\lceil \frac{\ln(1 - P_{\text{conf}})}{\ln(1 - HR_{mw})} \right\rceil$$

---

## Summary Table of PAR Sheet Metrics

| Metric | Symbol | Formula | Notes |
| --- | --- | --- | --- |
| **Two-Sided Quantile** | $Z_{\text{two}}$ | $\sqrt{2} \cdot \text{erf}^{-1}(P_{\text{conf}})$ | Symmetric intervals & $VI$ |
| **One-Sided Quantile** | $Z_{\text{one}}$ | $\sqrt{2} \cdot \text{erf}^{-1}(2 P_{\text{conf}} - 1)$ | Bankroll & risk-of-ruin |
| **Volatility Index** | $VI$ | $Z_{\text{two}} \cdot \sqrt{DX}$ | Single-spin confidence spread |
| **RTP Spread at $N$** | $\Delta(N)$ | $\frac{Z_{\text{two}} \cdot \sqrt{DX}}{\sqrt{N}}$ | Half-width of RTP confidence band |
| **Peak Casino Risk Point** | $N_{\max}$ | $\frac{Z_{\text{one}}^2 \cdot DX}{4 \cdot (1 - EV)^2}$ | Spin count of maximum house exposure |
| **Max Casino Bankroll** | $BR_{\text{casino, max}}$ | $\frac{Z_{\text{one}}^2 \cdot DX}{4 \cdot (1 - EV)}$ | Covers any horizon ($N \to \infty$) |
| **Convergence Interval (One-Sided)** | $CI_{\text{one}}$ | $\frac{Z_{\text{one}}^2 \cdot DX}{(1 - EV)^2}$ | Primary metric ($P(RTP > 1) \le 1 - P_{\text{conf}}$; equals $4 N_{\max}$) |
| **Convergence Interval (Two-Sided)** | $CI_{\text{two}}$ | $\frac{Z_{\text{two}}^2 \cdot DX}{(1 - EV)^2}$ | Symmetric RTP band convention ($CI_{\text{two}} = CI_{\text{one}} (Z_{\text{two}}/Z_{\text{one}})^2$) |
| **Player Bankroll ($N$)** | $BR_{\text{player}}(N)$ | $N(1 - EV) + Z_{\text{one}}\sqrt{DX \cdot N}$ | Starting balance for $N$ spins |
| **Player Bankroll ($CI$)** | $BR_{\text{player}}(CI)$ | $\frac{2 \cdot Z_{\text{one}}^2 \cdot DX}{1 - EV}$ | Starting balance to reach $CI_{\text{one}}$ (use $Z_{\text{two}}$ for $CI_{\text{two}}$) |
| **Spins to Bonus** | $N_{fg,\text{conf}}$ | $\left\lceil \frac{\ln(1 - P_{\text{conf}})}{\ln(1 - HR_{fg})} \right\rceil$ | Quantile horizon for bonus trigger |
| **Spins to Major Win** | $N_{mw,\text{conf}}$ | $\left\lceil \frac{\ln(1 - P_{\text{conf}})}{\ln(1 - HR_{mw})} \right\rceil$ | Quantile horizon for major/max win |
