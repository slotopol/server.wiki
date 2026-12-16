# Aztec Gold (Megajack) Bonus Round

This document combines the exact derivations and numerical calculations for **Part 2** (the multi-level pyramid/diamond room) and **Part 1** (the initial pyramid selection with $k = 3$ picks) of the **Aztec Gold** bonus round, including the corrected covariance term in variance and the inverse-weight probability model for Part 1.

---

## 1. Part 2: Multi-Level Room ($E_{\text{room}}$, $D_{\text{room}}$)

### 1.1 Level Structure and Payout Rules

The second part consists of $L = 5$ sequential levels (`line1` through `line5`). At level $i$, a cell is drawn uniformly at random from `line_i` of length $N_i$:

* **Snake (`sym == 13`):** Payout is $0$ and the bonus terminates immediately at level $i$.
* **Line Wild (`sym == 14`):** Payout equals the sum of payouts of the next 4 symbols in `line_i` (using cyclic indexing), and the player advances to level $i + 1$.
* **Rescue / Safe Symbol (`sym == 15`):** Treated in the math model as a safe non-snake outcome with payout $0$ and advancement to level $i + 1$ (any visual "snake rescue" animation is a client-side presentation layer).
* **Other Prize Symbols:** Payout is given directly by `paytable[sym]`, and the player advances to level $i + 1$.

Let $N_{z,i}$ be the count of snake symbols (`13`) in `line_i`. For a single level $i$:

* Probability of advancing past level $i$:

$$p_i = 1 - \frac{N_{z,i}}{N_i}$$

* First and second raw moments of the single-level payout $X_i$ (unconditional over all $N_i$ entries of `line_i`, where snake entries contribute $0$):

$$E[X_i] = \frac{1}{N_i} \sum_{j=1}^{N_i} \text{pay}_{i,j}, \qquad M_{2,i} = E[X_i^2] = \frac{1}{N_i} \sum_{j=1}^{N_i} \text{pay}_{i,j}^2$$

---

### 1.2 Backward Induction for Exact Moments

Let $R_i$ denote the total cumulative win starting from level $i$ through the end of Part 2, with boundary condition $R_{L+1} = 0$.

At level $i$:

* If a snake (`13`) is drawn (probability $1 - p_i$), the bonus stops and $R_i = 0$.
* If a non-snake symbol is drawn (probability $p_i$), level $i$ yields payout $W_i$ (conditional on advancing, so $E[W_i] = \frac{E[X_i]}{p_i}$ and $E[W_i^2] = \frac{M_{2,i}}{p_i}$) and the remaining levels yield $R_{i+1}$, which is independent of $W_i$. Thus $R_i \mid (\text{advance}) = W_i + R_{i+1}$.

#### Expected Value Recurrence

$$E[R_i] = p_i \left(E[W_i] + E[R_{i+1}]\right) = E[X_i] + p_i E[R_{i+1}]$$

#### Second Raw Moment Recurrence

$$E[R_i^2] = p_i E\left[(W_i + R_{i+1})^2\right] = p_i \left(E[W_i^2] + 2 E[W_i] E[R_{i+1}] + E[R_{i+1}^2]\right)$$

Substituting $p_i E[W_i^2] = M_{2,i}$ and $p_i E[W_i] = E[X_i]$:

$$E[R_i^2] = M_{2,i} + 2 E[X_i] E[R_{i+1}] + p_i E[R_{i+1}^2]$$

> **Why naive variance summation is wrong:** Summing level variances as $\sum \text{pr}_i \cdot D_i$ ignores the positive covariance between level payouts and advancement into deeper levels, as well as the between-branch variance when stopping on a snake vs. advancing. Backward induction on $E[R_i]$ and $E[R_i^2]$ automatically includes all covariance and cross-terms.

Starting from $i = L$ down to $i = 1$:

$$E_{\text{room}} = E[R_1], \qquad D_{\text{room}} = E[R_1^2] - \left(E[R_1]\right)^2$$

---

### 1.3 Numerical Evaluation of Part 2

Using `line1`, `line2`, `line3`, `line5`, and corrected `line4 = {15, 13, 16, 13, 16, 13, 17, 13}`:

| Level $i$ | Length $N_i$ | Advance Prob $p_i$ | Level Mean $E[X_i]$ | Level 2nd Moment $M_{2,i}$ | Cumulative $E[R_i]$ | Cumulative $E[R_i^2]$ |
| --- | --- | --- | --- | --- | --- | --- |
| **5** | $5$ | $\frac{1}{5} = 0.2$ | $50.0$ | $12\,500.0$ | $50.0$ | $12\,500.0$ |
| **4** | $8$ | $\frac{4}{8} = 0.5$ | $25.0$ | $1\,625.0$ | $35.0$ | $6\,625.0$ |
| **3** | $20$ | $1.0$ | $25.5$ | $897.4$ | $60.5$ | $11\,247.4$ |
| **2** | $20$ | $1.0$ | $20.35$ | $576.45$ | $80.85$ | $14\,275.2$ |
| **1** | $20$ | $1.0$ | $16.1$ | $359.7$ | **$111.95$** | **$21\,167.2$** |

Therefore, for Part 2:

$$E_{\text{room}} = \frac{2239}{20} = \mathbf{111.95}$$

$$D_{\text{room}} = 21\,167.2 - 111.95^2 = 21\,167.2 - 12\,532.8025 = \frac{3\,454\,027}{400} = \mathbf{8635.0675}, \qquad \sigma_{\text{room}} = \sqrt{8635.0675} \approx \mathbf{92.9251}$$

---

## 2. Part 1: Pyramid Selection ($E_{\text{pyr}}$, $D_{\text{pyr}}$)

### 2.1 Pyramid Probabilities from Inverse Multiplier Weights

Let the 6 pyramid multipliers be $m_1, m_2, \dots, m_6$ (`apm = {10, 12, 15, 20, 25, 30}`), with sum $S_1 = \sum_{i=1}^{6} m_i$. Using inverse weights proportional to $\frac{S_1}{m_i}$ and normalizing by $S_2 = \sum_{j=1}^{6} \frac{S_1}{m_j}$:

$$p_i^{\text{pyr}} = \frac{S_1 / m_i}{S_2} = \frac{1 / m_i}{\sum_{j=1}^{6} (1 / m_j)}$$

If any of the $k = 3$ independent picks lands on pyramid $6$ (multiplier $30$), the game enters **Part 2** (yielding payout $X_{\text{room}}$ with mean $E_{\text{room}}$ and variance $D_{\text{room}}$). If none of the $k = 3$ picks lands on pyramid $6$, the final payout of Part 1 is the multiplier $m_j$ ($j \in \{1..5\}$) obtained on the last pick.

---

### 2.2 Entry Probability into Part 2 and Conditional Moments

Let $q = 1 - p_6^{\text{pyr}}$ be the probability of drawing a non-room pyramid ($1$–$5$) on a single pick. Across $k = 3$ independent picks:

* Probability of never hitting pyramid $6$:

$$q^k = q^3$$

* Probability of entering Part 2 at least once:

$$P_{\text{room}} = 1 - q^k = 1 - q^3$$

Conditional on not entering Part 2 (every pick in $\{1..5\}$), the conditional first and second raw moments of the final multiplier are:

$$M_1 = \frac{1}{q} \sum_{i=1}^{5} m_i \, p_i^{\text{pyr}}, \qquad M_2 = \frac{1}{q} \sum_{i=1}^{5} m_i^2 \, p_i^{\text{pyr}}$$

---

### 2.3 Expected Value and Variance of Part 1

By the law of total expectation over the two disjoint outcomes (enter Part 2 with probability $P_{\text{room}}$, or finish on multipliers $1$–$5$ with probability $q^3$):

$$E_{\text{pyr}} = E[B_1] = P_{\text{room}} \, E_{\text{room}} + q^3 M_1$$

Since the second raw moment of Part 2 is $E[X_{\text{room}}^2] = D_{\text{room}} + E_{\text{room}}^2$, the second raw moment of Part 1 is:

$$E[B_1^2] = P_{\text{room}} \left(D_{\text{room}} + E_{\text{room}}^2\right) + q^3 M_2$$

Thus, the variance and standard deviation of Part 1 are:

$$D_{\text{pyr}} = \text{Var}(B_1) = E[B_1^2] - \left(E_{\text{pyr}}\right)^2, \qquad \sigma_{\text{pyr}} = \sqrt{D_{\text{pyr}}}$$

---

### 2.4 Numerical Evaluation of Part 1

With $k = 3$, `apm = {10, 12, 15, 20, 25, 30}`, $S_1 = 112$, and $S_2 = 44.8$:

| Pyramid | Multiplier $m_i$ | Probability $p_i^{\text{pyr}}$ | Hit Rate |
| --- | --- | --- | --- |
| **1** | $10$ | $\frac{15}{56} \approx 0.26785714$ | $1 / 3.7333$ |
| **2** | $12$ | $\frac{25}{112} \approx 0.22321429$ | $1 / 4.48$ |
| **3** | $15$ | $\frac{5}{28} \approx 0.17857143$ | $1 / 5.6$ |
| **4** | $20$ | $\frac{15}{112} \approx 0.13392857$ | $1 / 7.4667$ |
| **5** | $25$ | $\frac{3}{28} \approx 0.10714286$ | $1 / 9.3333$ |
| **6 (Room)** | $30$ | $\frac{5}{56} \approx 0.08928571$ | $1 / 11.2$ |

Intermediate and final values:

* Non-room single-pick probability: $q = 1 - \frac{5}{56} = \frac{51}{56}$
* Part 2 entry probability:

$$P_{\text{room}} = 1 - \left(\frac{51}{56}\right)^3 = \frac{42\,971}{175\,616} \approx \mathbf{0.24465311} \quad \left(\text{HR}_{\text{room}} = 1 / 4.08742\right)$$

* Conditional moments on pyramids $1$–$5$:

$$M_1 = \frac{250}{17} \approx 14.70588235, \qquad M_2 = \frac{3800}{17} \approx 223.52941176$$

* Bonus expected value:

$$E_{\text{pyr}} = \frac{27\,042\,727}{702\,464} \approx \mathbf{38.496957851221}$$

* Bonus variance and standard deviation:

$$D_{\text{pyr}} = \frac{9\,570\,427\,899\,163\,979}{2\,467\,278\,356\,480} \approx \mathbf{3878.9412933601}, \qquad \sigma_{\text{pyr}} \approx \mathbf{62.2811}$$

---

## 3. Summary of Key Results

| Quantity | Formula / Definition | Exact / Decimal Value |
| --- | --- | --- |
| **Part 2 Expected Win ($E_{\text{room}}$)** | $E[R_1]$ | **111.95** |
| **Part 2 Variance ($D_{\text{room}}$)** | $E[R_1^2] - E[R_1]^2$ | **8635.0675** |
| **Part 2 Hit Rate ($\text{HR}_{\text{all}}$)** | $\prod_{i=1}^{5} p_i$ | **1 / 50** ($0.02$) |
| **Part 2 Entry Probability ($P_{\text{room}}$)** | $1 - (1 - p_6^{\text{pyr}})^3$ | **0.24465311** ($1 / 4.08742$) |
| **Bonus Expected Win ($E_{\text{pyr}}$)** | $P_{\text{room}} E_{\text{room}} + q^3 M_1$ | **38.496957851221** |
| **Bonus Variance ($D_{\text{pyr}}$)** | $E[B_1^2] - E_{\text{pyr}}^2$ | **3878.9412933601** |
| **Bonus Std. Deviation ($\sigma_{\text{pyr}}$)** | $\sqrt{D_{\text{pyr}}}$ | **62.2811** |
