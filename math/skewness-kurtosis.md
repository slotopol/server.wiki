# Higher-Order Moments, Skewness, Kurtosis, and Cornish–Fisher / Edgeworth Expansion

This document defines the closed-form equations for computing third- and fourth-order distribution moments from accumulated combinatorial counters ($S, Q, S_3, S_4$), deriving **Skewness ($\gamma_1$)** and **Excess Kurtosis ($\gamma_2$)**, and applying the **Cornish–Fisher** and **Edgeworth** expansions to adjust confidence intervals, convergence horizons, peak casino exposure, and bankroll requirements for heavy-tailed slot payout distributions over finite spin horizons.

---

## 1. Raw & Central Moments from Accumulated Counters

Let $N$ denote the combinatorial search space size (or total evaluated cycles), and let $x_n = \frac{\text{payout}_n}{\text{bet}}$ represent the normalized cycle payout expressed strictly in **base bet multiples** ($\times\text{Bet}$) prior to exponentiation to prevent unit scaling errors and integer overflow:

$$S = \sum_{n=1}^{N} x_n, \qquad Q = \sum_{n=1}^{N} x_n^2, \qquad S_3 = \sum_{n=1}^{N} x_n^3, \qquad S_4 = \sum_{n=1}^{N} x_n^4$$

### A. Raw Moments ($m_1', m_2', m_3', m_4'$)

$$\mu = m_1' = \frac{S}{N}, \qquad m_2' = \frac{Q}{N}, \qquad m_3' = \frac{S_3}{N}, \qquad m_4' = \frac{S_4}{N}$$

### B. Central Moments ($D, \mu_3, \mu_4$)

* **Variance ($D = \mu_2$) and Standard Deviation ($\sigma$):**

$$D = m_2' - \mu^2, \qquad \sigma = \sqrt{D}$$

* **Third Central Moment ($\mu_3 = E[(X - \mu)^3]$):**

$$\mu_3 = m_3' - 3\mu \cdot D - \mu^3$$

* **Fourth Central Moment ($\mu_4 = E[(X - \mu)^4]$):**

$$\mu_4 = m_4' - 4\mu \cdot \mu_3 - 6\mu^2 \cdot D - \mu^4$$

---

## 2. Shape Coefficients: Skewness ($\gamma_1$) and Kurtosis ($\beta_2, \gamma_2$)

### A. Skewness ($\gamma_1$)

Quantifies the asymmetry of the payout distribution around its mean:

$$\gamma_1 = \frac{\mu_3}{\sigma^3} = \frac{\mu_3}{D^{3/2}}$$

* $\gamma_1 > 0$ indicates **right-skewness**, which is inherent to slot machines (a high frequency of zero or sub-bet outcomes balanced by rare, high-multiple payouts in the right tail).

### B. Pearson Kurtosis ($\beta_2$) and Excess Kurtosis ($\gamma_2$)

Quantifies tail heaviness relative to a standard normal distribution (where $\beta_2 = 3$):

$$\beta_2 = \frac{\mu_4}{\sigma^4} = \frac{\mu_4}{D^2}, \qquad \gamma_2 = \beta_2 - 3 = \frac{\mu_4}{D^2} - 3$$

* $\gamma_2 > 0$ (**leptokurtic** distribution) indicates heavy tails and sharp central concentration. High-volatility slots with cascading multipliers or multi-line top symbol hits typically exhibit $\gamma_1 \in [10, 50]$ and $\gamma_2 \in [200, 5000]$.

---

## 3. Scaling of Moments Across $n$ Independent Spins

For the cumulative payout $W(n) = \sum_{j=1}^{n} X_j$ and realized return $RTP_{\text{actual}}(n) = \frac{W(n)}{n}$ over $n$ independent paid spins:

* **Cumulative Variance:** $\text{Var}(W(n)) = n \cdot D$
* **Cumulative Third Central Moment:** $\mu_{3,\text{sum}}(n) = n \cdot \mu_3$
* **Cumulative Fourth Central Moment:** $\mu_{4,\text{sum}}(n) = n \cdot \mu_4 + 3 n (n - 1) D^2$

Consequently, the standardized skewness and excess kurtosis of the sample mean $RTP_{\text{actual}}(n)$ decay as $n$ increases:

$$\gamma_1(n) = \frac{\gamma_1}{\sqrt{n}}, \qquad \gamma_2(n) = \frac{\gamma_2}{n}$$

On short-to-medium player sessions (e.g., $n = 100$ to $2{,}000$ spins), $\gamma_1(n)$ remains substantial, causing symmetric Central Limit Theorem (CLT) bounds to overestimate downside loss and underestimate upside variance swings.

---

## 4. Cornish–Fisher & Edgeworth Expansions

Let $z_p$ denote the standard normal quantile for target cumulative probability $p \in (0, 1)$, computed via the inverse error function:

$$z_p = \sqrt{2} \cdot \text{erf}^{-1}(2p - 1)$$

### A. Edgeworth Cumulative Distribution Approximation

The second-order Edgeworth expansion approximates the cumulative distribution function $F_n(z)$ of the standardized sum $\frac{W(n) - n \cdot EV}{\sigma \sqrt{n}}$:

$$F_n(z) \approx \Phi(z) - \phi(z) \left[ \frac{\gamma_1}{6\sqrt{n}}(z^2 - 1) + \frac{\gamma_2}{24n}(z^3 - 3z) + \frac{\gamma_1^2}{72n}(z^5 - 10z^3 + 15z) \right]$$

where $\Phi(z) = \frac{1}{2}\left(1 + \text{erf}\left(\frac{z}{\sqrt{2}}\right)\right)$ and $\phi(z) = \frac{1}{\sqrt{2\pi}} e^{-z^2/2}$.

### B. Cornish–Fisher Quantile Adjustment ( $w_p(n)$ )

Inverting the Edgeworth expansion yields the **second-order Cornish–Fisher adjusted quantile** $w_p(n)$, which directly replaces $z_p$ in confidence and bankroll formulas:

$$w_p(n) = z_p + \frac{c_1(z_p)}{\sqrt{n}} + \frac{c_2(z_p)}{n}$$

where the quantile-dependent shift coefficients are:

$$c_1(z_p) = \frac{z_p^2 - 1}{6}\gamma_1, \qquad c_2(z_p) = \frac{z_p^3 - 3z_p}{24}\gamma_2 - \frac{2z_p^3 - 5z_p}{36}\gamma_1^2$$

---

## 5. Lower & Upper Quantiles, Confidence Intervals, and Fixed-Horizon Bankroll

### A. Asymmetric Lower and Upper Quantiles ($w_{\text{low}}, w_{\text{high}}$)

Because $z_p^2$ retains a positive sign for both negative and positive $z_p$, skewness shifts **both** tails upward. For a two-sided confidence level $P_{\text{conf}} \in (0, 1)$, let $Z_{\text{two}} = \sqrt{2} \cdot \text{erf}^{-1}(P_{\text{conf}})$, corresponding to tail probabilities $p_{\text{low}} = \frac{1 - P_{\text{conf}}}{2}$ ($z_{\text{low}} = -Z_{\text{two}}$) and $p_{\text{high}} = \frac{1 + P_{\text{conf}}}{2}$ ($z_{\text{high}} = +Z_{\text{two}}$):

$$w_{\text{low}}(n) = -Z_{\text{two}} + \frac{Z_{\text{two}}^2 - 1}{6\sqrt{n}}\gamma_1 - \frac{Z_{\text{two}}^3 - 3Z_{\text{two}}}{24n}\gamma_2 + \frac{2Z_{\text{two}}^3 - 5Z_{\text{two}}}{36n}\gamma_1^2$$

$$w_{\text{high}}(n) = +Z_{\text{two}} + \frac{Z_{\text{two}}^2 - 1}{6\sqrt{n}}\gamma_1 + \frac{Z_{\text{two}}^3 - 3Z_{\text{two}}}{24n}\gamma_2 - \frac{2Z_{\text{two}}^3 - 5Z_{\text{two}}}{36n}\gamma_1^2$$

### B. Skew-Adjusted Confidence Intervals over $n$ Spins

Since slot payouts are strictly non-negative ($W(n) \ge 0$), the lower bound is floored at zero:

* **Realized RTP Confidence Band ( $RTP_{\text{actual}}(n)$ ):**

$$RTP_{\text{actual}}(n) \in \left[ \max\left(0, \;\; EV + w_{\text{low}}(n) \frac{\sigma}{\sqrt{n}}\right), \;\; EV + w_{\text{high}}(n) \frac{\sigma}{\sqrt{n}} \right]$$

* **Cumulative Payout Confidence Band ($W(n)$ in Base Bets):**

$$W(n) \in \left[ \max\Big(0, \;\; n \cdot EV + w_{\text{low}}(n) \cdot \sigma \sqrt{n}\Big), \;\; n \cdot EV + w_{\text{high}}(n) \cdot \sigma \sqrt{n} \right]$$

### C. Skew-Adjusted Bankroll Requirements over Finite Horizon $n$

Using the one-sided confidence quantile $Z_{\text{one}} = \sqrt{2} \cdot \text{erf}^{-1}(2P_{\text{conf}} - 1)$:

* **Casino Bankroll Requirement ( $BR_{\text{casino, CF}}(n)$ ):**
Using the adjusted upper tail quantile $w_{\text{one, high}}(n)$ (evaluated at $z_p = +Z_{\text{one}}$):

$$BR_{\text{casino, CF}}(n) = \max\Big(0, \;\; w_{\text{one, high}}(n) \cdot \sigma \sqrt{n} - n \cdot (1 - EV)\Big)$$

* **Player Bankroll Requirement ( $BR_{\text{player, CF}}(n)$ ):**
Using the adjusted lower tail quantile $w_{\text{one, low}}(n)$ (evaluated at $z_p = -Z_{\text{one}}$, where the downside excursion magnitude is $-w_{\text{one, low}}(n) \cdot \sigma \sqrt{n}$):

$$BR_{\text{player, CF}}(n) = \max\Big(0, \;\; n \cdot (1 - EV) - w_{\text{one, low}}(n) \cdot \sigma \sqrt{n}\Big)$$

---

## 6. Derivation of Skew-Adjusted Convergence ($CI_{\text{CF}}$), Peak Risk ($N_{\max, \text{CF}}$), and Peak Casino Bankroll ($BR_{\text{casino, max, CF}}$)

When accounting for skewness and kurtosis, the one-sided upper quantile $w(n) = z + \frac{c_1}{\sqrt{n}} + \frac{c_2}{n}$ (with $z = Z_{\text{one}}$, $c_1 = c_1(+Z_{\text{one}})$, and $c_2 = c_2(+Z_{\text{one}})$ ) is a function of the spin count $n$. Substituting $u = \sqrt{n} > 0$ ($n = u^2$) reduces both the break-even convergence condition and the casino bankroll extremum condition to cubic equations in $u$.

### A. Skew-Adjusted Convergence Interval ($CI_{\text{CF}}$)

Setting the upper RTP confidence bound equal to break-even ($1.0$):

$$EV + \frac{w(n) \cdot \sigma}{\sqrt{n}} = 1 \implies \left(z + \frac{c_1}{u} + \frac{c_2}{u^2}\right)\sigma = (1 - EV) u$$

Multiplying through by $u^2$ yields the cubic equation for $u = \sqrt{CI_{\text{CF}}}$:

$$(1 - EV) u^3 - (z \sigma) u^2 - (c_1 \sigma) u - (c_2 \sigma) = 0$$

* **Closed-Form Solution:** Let $u_{\text{CI}} > 0$ denote the largest real positive root (obtained via Cardano's formula or Viète's trigonometric solution). Then:

$$CI_{\text{CF}} = u_{\text{CI}}^2$$

### B. Skew-Adjusted Peak Risk Horizon ($N_{\max, \text{CF}}$)

Expanding the casino bankroll function $BR_{\text{casino, CF}}(n)$:

$$BR_{\text{casino, CF}}(n) = \left(z + \frac{c_1}{\sqrt{n}} + \frac{c_2}{n}\right)\sigma\sqrt{n} - n(1 - EV) = z\sigma\sqrt{n} + c_1\sigma + \frac{c_2\sigma}{\sqrt{n}} - n(1 - EV)$$

Differentiating with respect to $n$ and setting the derivative to zero to locate the peak exposure:

$$\frac{d\,BR_{\text{casino, CF}}(n)}{dn} = \frac{z\sigma}{2\sqrt{n}} - \frac{c_2\sigma}{2n^{3/2}} - (1 - EV) = 0$$

Substituting $u = \sqrt{n} > 0$ and multiplying by $2u^3$ gives the depressed-linear cubic equation for $u = \sqrt{N_{\max, \text{CF}}}$:

$$2(1 - EV) u^3 - (z \sigma) u^2 + (c_2 \sigma) = 0$$

* **First-Order Special Case ($c_2 = 0$, skewness-only adjustment):** The peak location is invariant to $\gamma_1$:

$$N_{\max, \text{CF}}^{(1)} = \frac{z^2 \cdot DX}{4(1 - EV)^2} = N_{\max, \text{CLT}}$$

* **General Second-Order Case ($c_2 \neq 0$):** Let $u_{\text{peak}} > 0$ denote the largest real positive root of the cubic equation. Then:

$$N_{\max, \text{CF}} = u_{\text{peak}}^2$$

### C. Peak Casino Bankroll ($BR_{\text{casino, max, CF}}$) and Player Bankroll Ratio

Evaluating $BR_{\text{casino, CF}}(n)$ at $u_{\text{peak}} = \sqrt{N_{\max, \text{CF}}}$ and substituting $(1 - EV)u_{\text{peak}}^2 = \frac{z\sigma u_{\text{peak}}}{2} + \frac{c_2\sigma}{2u_{\text{peak}}}$ yields:

$$BR_{\text{casino, max, CF}} = \sigma \left( \frac{z}{2} u_{\text{peak}} + c_1 + \frac{3 c_2}{2 u_{\text{peak}}} \right)$$

* Under the first-order skewness-only approximation ($c_2 = 0$), this simplifies directly to:

$$BR_{\text{casino, max, CF}}^{(1)} = \frac{z^2 \cdot DX}{4(1 - EV)} + \frac{z^2 - 1}{6}\gamma_1 \sigma = BR_{\text{casino, max, CLT}} + c_1 \sigma$$

* Because right-skewness ($\gamma_1 > 0$) increases $BR_{\text{casino, max, CF}}$ while reducing $BR_{\text{player, CF}}(N_{\max, \text{CF}})$ via zero-floor truncation, the player-to-casino bankroll ratio at $N_{\max, \text{CF}}$ drops strictly below the CLT constant of $3:1$:

$$\frac{BR_{\text{player, CF}}(N_{\max, \text{CF}})}{BR_{\text{casino, max, CF}}} < 3$$

---

## 7. Derivation of Critical Horizon ($n_{\text{crit}}$) & Relative Position Analysis

Because the Cornish–Fisher series is an asymptotic expansion, applying it to ultra-short horizons can cause non-monotonic quantile folding ($\frac{dw_p(n)}{dz_p} \le 0$).

### A. Closed-Form Derivation of $n_{\text{crit}}$

Differentiating $w_p(n)$ with respect to $z = z_p$ and setting the derivative to zero:

$$\frac{dw_p(n)}{dz} = 1 + \frac{z}{3\sqrt{n}}\gamma_1 + \frac{z^2 - 1}{8n}\gamma_2 - \frac{6z^2 - 5}{36n}\gamma_1^2 = 0$$

Introducing the positive substitution $t = \frac{1}{\sqrt{n}} > 0$ ($n = \frac{1}{t^2}$) transforms the boundary condition into a quadratic equation in $t$:

$$A t^2 + B t + 1 = 0$$

where:

$$A = \frac{z^2 - 1}{8}\gamma_2 - \frac{6z^2 - 5}{36}\gamma_1^2, \qquad B = \frac{z}{3}\gamma_1$$

Because $t = 0$ corresponds to $n \to \infty$ (where $\frac{dw}{dz} = 1 > 0$), the Cornish–Fisher transformation remains strictly monotonic ($\frac{dw}{dz} > 0$) for all $t \in (0, t_{\min})$, where $t_{\min} > 0$ is the **smallest positive real root** of $A t^2 + B t + 1 = 0$:

$$t_{1,2} = \frac{-B \pm \sqrt{B^2 - 4A}}{2A}, \qquad t_{\min} = \min \{ t_i \in \mathbb{R} : t_i > 0 \}$$

Inverting $t = \frac{1}{\sqrt{n}}$ gives the exact critical spin threshold $n_{\text{crit}}$ above which ($n > n_{\text{crit}}$) monotonicity holds everywhere up to infinity:

$$n_{\text{crit}} = \begin{cases} \dfrac{1}{t_{\min}^2}, & \text{if at least one real root } t_i > 0 \text{ exists} \\ 1, & \text{if } B^2 - 4A < 0 \text{ or all real roots } t_i \le 0 \end{cases}$$

### B. Root Structure Across Signs of $A$ and $B$

1. **Case 1 — $A > 0$ (Upward-opening parabola in $t$):**

* *Upper tail ($`z > 0, \gamma_1 > 0 \implies B > 0`$):* No positive roots exist; the upper tail is monotonic for all $n \ge 1$.
* *Lower tail ($`z < 0, \gamma_1 > 0 \implies B < 0`$):* If $B^2 - 4A > 0$, two positive roots $0 < t_{\min} < t_{\max}$ exist, yielding $n_{\text{crit}} = \frac{1}{t_{\min}^2}$ and a secondary inner root $n_2 = \frac{1}{t_{\max}^2} < n_{\text{crit}}$. The region $0 < n < n_2$ is excluded because the asymptotic series does not converge at single-spin scales; the valid operating domain is strictly $n \in (n_{\text{crit}}, +\infty)$.

2. **Case 2 — $A < 0$ (Downward-opening parabola in $t$, low-kurtosis / capped games):**

* Because $y(0) = 1 > 0$, the parabola crosses the $t$-axis once at $t_2 < 0$ and once at $t_{\min} > 0$.
* Thus $y(t) > 0$ holds on $0 < t < t_{\min}$, which maps under $n = \frac{1}{t^2}$ directly to the semi-infinite valid domain $n \in (n_{\text{crit}}, +\infty)$.

### C. Position of $n_{\text{crit}}$ Relative to $N_{\max}$ and $CI$

While $N_{\max}$ and $CI$ scale inversely with the squared house edge $(1 - EV)^2$ and proportionally to variance $DX$, $n_{\text{crit}}$ depends **solely** on the shape parameters ($\gamma_1, \gamma_2$) and quantile $z$. Consequently, all three orderings can occur across different game designs:

1. **$n_{\text{crit}} < N_{\max} < CI$ (Standard High-Volatility Slots):**
Typical when $EV \in [0.92, 0.965]$ and $DX$ is moderate-to-high ($DX \ge 25$). Here $n_{\text{crit}}$ is on the order of $10^2$ spins while $N_{\max}$ is on the order of $10^4$ spins, so the Cornish–Fisher expansion is valid across the entire peak-risk and convergence range.
2. **$N_{\max} < n_{\text{crit}} < CI$ (High-RTP / Low-Kurtosis Asymmetric Slots):**
Occurs when $(1 - EV)$ is small or $DX$ is low-to-moderate while skewness $\gamma_1$ is large relative to excess kurtosis $\gamma_2$ ($A < 0$). Peak risk $N_{\max}$ occurs before lower-tail skewness dissipates, making Cornish–Fisher valid at $CI$ but non-monotonic at $N_{\max}$.
3. **$N_{\max} < CI < n_{\text{crit}}$ (Ultra-High RTP or Jackpot-Skewed Low-Variance Games):**
Occurs when $DX$ is very small (e.g., $DX \le 2$) alongside an extreme rare-jackpot tail ($\gamma_1 \ge 25$). Break-even convergence $CI$ occurs before the sample mean approaches normality, requiring Monte Carlo empirical quantiles or exact convolution instead of asymptotic series.

### D. Production Implementation Guardrails

1. **Combined Horizon Floor:** Enforce $`n > \max\left(100, \;\; n_{\text{crit}}(z, \gamma_1, \gamma_2)\right)`$ for both $z = +Z_{\text{one}}$ (casino bankroll / $CI_{\text{CF}}$) and $z = -Z_{\text{one}}$ (player bankroll).
2. **Fallback Hierarchy:** If $\frac{dw_p(n)}{dz_p} \le 0$ at a target horizon $n$, fall back to the first-order skewness-only adjustment ($c_2 = 0$, provided $1 + \frac{z}{3\sqrt{n}}\gamma_1 > 0$) or the baseline CLT quantile $z_p$.

---

## Summary Table

| Metric / Parameter | Formula | Notes |
| --- | --- | --- |
| **3rd & 4th Central Moments** | $\mu_3 = m_3' - 3\mu D - \mu^3$ <br> $\mu_4 = m_4' - 4\mu \mu_3 - 6\mu^2 D - \mu^4$ | Computed from bet-normalized $S_3/N$ and $S_4/N$ |
| **Skewness ($\gamma_1$)** | $\frac{\mu_3}{\sigma^3}$ | Measures right-tail asymmetry ($\gamma_1 > 0$ for slots) |
| **Excess Kurtosis ($\gamma_2$)** | $\frac{\mu_4}{\sigma^4} - 3$ | Measures tail heaviness relative to normal distribution |
| **Cornish–Fisher Quantile** | $z_p + \frac{c_1(z_p)}{\sqrt{n}} + \frac{c_2(z_p)}{n}$ | Replaces $z_p$ for finite horizon $n > \max(100, n_{\text{crit}})$ |
| **Critical Horizon ($n_{\text{crit}}$)** | $\frac{1}{t_{\min}^2}, \quad A t^2 + B t + 1 = 0$ | Minimum spin count for strict monotonicity ($\frac{dw_p}{dz_p} > 0$) |
| **Convergence ($CI_{\text{CF}}$)** | $u_{\text{CI}}^2, \quad (1 - EV)u^3 - z\sigma u^2 - c_1\sigma u - c_2\sigma = 0$ | Break-even convergence horizon under skew/kurtosis |
| **Peak Risk ($N_{\max, \text{CF}}$)** | $u_{\text{peak}}^2, \quad 2(1 - EV)u^3 - z\sigma u^2 + c_2\sigma = 0$ | Peak casino exposure horizon (invariant to $c_1$) |
| **Peak Casino BR ($BR_{\text{casino, max, CF}}$)** | $\sigma \left( \frac{z}{2} u_{\text{peak}} + c_1 + \frac{3 c_2}{2 u_{\text{peak}}} \right)$ | Peak reserve covering any finite or infinite horizon |
| **Skew-Adjusted Player BR** | $\max\Big(0, \; n(1 - EV) - w_{\text{one, low}}(n)\sigma\sqrt{n}\Big)$ | Accounts for zero-floor truncation on downside swings |
