# Mathematical Model for Novomatic / Chicago (Shared Reels & Random Free-Spin Multiplier)

This specification defines the closed-form equations for calculating Expected Value ($EV$), Variance ($DX$), third and fourth central moments ($\mu_3, \mu_4$), **Skewness ($\gamma_1$)**, and **Excess Kurtosis ($\gamma_2$)** for **Novomatic / Chicago**.

The game uses a **shared reel set** across base spins and free spins. Landing a scatter trigger awards $L = 12$ free spins with recursive retriggers ($+12$ free spins). On every individual free spin, an independent equiprobable multiplier $M \in \{1, 2, 3, 5, 10\}$ multiplies the total payout of that free spin (including scatter retrigger payouts).

---

## 1. Free-Spin Multiplier Distribution & Raw Moments ($M$)

The random free-spin multiplier $M$ is drawn uniformly ($p_k = \frac{1}{5}$) from $\{1, 2, 3, 5, 10\}$:

| Multiplier Value ($m_k$) | $1$ | $2$ | $3$ | $5$ | $10$ |
| --- | --- | --- | --- | --- | --- |
| **Probability ($p_k$)** | $1/5$ | $1/5$ | $1/5$ | $1/5$ | $1/5$ |

Raw moments of $M$ from order 1 through 4 ($E[M^k] = \frac{1}{5}\sum m_k^k$) and its variance $D_M$:

* **First Raw Moment (Mean Multiplier):**

$$\mu_M = E[M] = \frac{1 + 2 + 3 + 5 + 10}{5} = \frac{21}{5} = 4.2$$

* **Second Raw Moment & Variance:**

$$E[M^2] = \frac{1^2 + 2^2 + 3^2 + 5^2 + 10^2}{5} = \frac{139}{5} = 27.8$$

$$D_M = E[M^2] - \mu_M^2 = 27.8 - 4.2^2 = 10.16$$

* **Third & Fourth Raw Moments:**

$$E[M^3] = \frac{1^3 + 2^3 + 3^3 + 5^3 + 10^3}{5} = \frac{1161}{5} = 232.2$$

$$E[M^4] = \frac{1^4 + 2^4 + 3^4 + 5^4 + 10^4}{5} = \frac{10723}{5} = 2144.6$$

---

## 2. Bet-Cost Normalization & Shared Reel Statistics ($X$)

Let $N$ denote the total combinatorial scan space of the shared reel set, and let $C_{\text{spin}}$ (`cost`) denote the base spin cost in credit units. Raw accumulated counters ($S, Q, S_3, S_4, S_{\text{tf}}$) must be normalized by powers of $C_{\text{spin}}$ to express all payouts in **base bet multiples** ($\times\text{BaseBet}$):

$$m_{1,X}' = \mu_r = \frac{S}{N \cdot C_{\text{spin}}}, \qquad m_{2,X}' = \frac{Q}{N \cdot C_{\text{spin}}^2}, \qquad m_{3,X}' = \frac{S_3}{N \cdot C_{\text{spin}}^3}, \qquad m_{4,X}' = \frac{S_4}{N \cdot C_{\text{spin}}^4}$$

Base spin variance and central moments (unmultiplied by $M$):

$$D_r = m_{2,X}' - \mu_r^2$$

$$\mu_{3,r} = m_{3,X}' - 3\mu_r D_r - \mu_r^3, \qquad \mu_{4,r} = m_{4,X}' - 4\mu_r \mu_{3,r} - 6\mu_r^2 D_r - \mu_r^4$$

### Trigger Counters & Covariance

* **Trigger / Retrigger Probability per Spin ($p$):**

$$p = \frac{C_{\text{fg}}}{N}$$

* **Mean Unmultiplied Trigger Spin Payout ($\mu_t$):**

$$\mu_t = \begin{cases} \dfrac{S_{\text{tf}}}{C_{\text{fg}} \cdot C_{\text{spin}}}, & C_{\text{fg}} > 0 \\ 0, & C_{\text{fg}} = 0 \end{cases}$$

* **Base Trigger Covariance ($C_{\text{tr}}$):**

$$C_{\text{tr}} = p \cdot (\mu_t - \mu_r)$$

---

## 3. Single Free-Spin Moments ($X_{\text{fg}} = M \cdot X$)

Because $M$ and the unmultiplied spin outcome $X$ are independent on shared reels, the raw moments of a single free spin are:

$$\mu_{\text{fg}} = \mu_M \cdot \mu_r = 4.2 \cdot \mu_r$$

$$m_{2,\text{fg}}' = E[M^2] \cdot m_{2,X}' = 27.8 \cdot m_{2,X}'$$

$$m_{3,\text{fg}}' = E[M^3] \cdot m_{3,X}' = 232.2 \cdot m_{3,X}'$$

$$m_{4,\text{fg}}' = E[M^4] \cdot m_{4,X}' = 2144.6 \cdot m_{4,X}'$$

Converting to single free-spin variance, central moments, and retrigger covariance:

$$D_{\text{fg}} = m_{2,\text{fg}}' - \mu_{\text{fg}}^2 = 27.8 \cdot D_r + 10.16 \cdot \mu_r^2$$

$$\mu_{3,\text{fg}} = m_{3,\text{fg}}' - 3\mu_{\text{fg}} D_{\text{fg}} - \mu_{\text{fg}}^3$$

$$\mu_{4,\text{fg}} = m_{4,\text{fg}}' - 4\mu_{\text{fg}} \mu_{3,\text{fg}} - 6\mu_{\text{fg}}^2 D_{\text{fg}} - \mu_{\text{fg}}^4$$

$$C_{\text{tf}} = p \cdot (\mu_M \mu_t - \mu_{\text{fg}}) = \mu_M \cdot C_{\text{tr}} = 4.2 \cdot C_{\text{tr}}$$

---

## 4. Recursive Series Length, Expected Value ($EV$), and Variance ($DX$)

With $L = 12$ free spins awarded per trigger/retrigger (requiring $L \cdot p < 1$):

* **Expected Free Spins Awarded per Spin ($E[K]$):**

$$E[K] = \frac{C_{\text{fs}}}{N} = p \cdot L$$

* **Expected Total Free Spins per Bonus Trigger ($\langle L \rangle$):**

$$\langle L \rangle = \frac{L}{1 - L \cdot p}$$

* **Expected Free Spins per Paid Base Spin ($q$):**

$$q = p \cdot \langle L \rangle = \frac{E[K]}{1 - E[K]} = \frac{p \cdot L}{1 - L \cdot p}$$

* **Total Cycle Expected Value ($EV$):**

$$EV = \mu_r + q \cdot \mu_{\text{fg}} = \mu_r \left( 1 + \frac{4.2 \cdot p \cdot L}{1 - L \cdot p} \right)$$

### Recursive Bonus Variance & Total Cycle Variance ($DX$)

Let $\mu_{\text{sf}} = \mu_{\text{bon}} = \langle L \rangle \cdot \mu_{\text{fg}} = \frac{L \cdot \mu_{\text{fg}}}{1 - L \cdot p}$ denote the expected payout of a bonus series of $L$ free spins.

1. **Single Recursive Free-Spin Block Variance ($D_{\text{bf}}$):**

$$D_{\text{bf}} = \frac{D_{\text{fg}} + p(1 - p)\mu_{\text{sf}}^2 + 2 C_{\text{tf}} \mu_{\text{sf}}}{1 - L \cdot p}$$

2. **Full Bonus Round Variance ($D_{\text{bon}}$):**

$$D_{\text{bon}} = L \cdot D_{\text{bf}}$$

3. **Total Cycle Variance ($DX$) and Standard Deviation ($\sigma$):**

$$DX = D_r + p \cdot D_{\text{bon}} + p(1 - p)\mu_{\text{bon}}^2 + 2 C_{\text{tr}} \mu_{\text{bon}}, \qquad \sigma = \sqrt{DX}$$

---

## 5. Higher-Order Central Moments ($\mu_3, \mu_4$), Skewness ($\gamma_1$), and Kurtosis ($\gamma_2$)

1. **Bonus Series Central Moments ($\mu_{3,\text{bon}}, \mu_{4,\text{bon}}$):**

$$\mu_{3,\text{bon}} = \langle L \rangle \mu_{3,\text{fg}} + 3\langle L \rangle D_{\text{fg}} \mu_{\text{sf}} + \langle L \rangle(\langle L \rangle - 1) D_{\text{fg}} \mu_{\text{sf}}$$

$$\mu_{4,\text{bon}} = \langle L \rangle \mu_{4,\text{fg}} + 4\langle L \rangle \mu_{3,\text{fg}} \mu_{\text{sf}} + 6\langle L \rangle(\langle L \rangle - 1) D_{\text{fg}} \mu_{\text{sf}}^2 + 3\langle L \rangle(\langle L \rangle - 1) D_{\text{fg}}^2$$

2. **Full Cycle Central Moments ($\mu_3, \mu_4$):**

$$\mu_3 = \mu_{3,r} + p \cdot \mu_{3,\text{bon}} + 3p(1 - p) D_{\text{bon}} \mu_{\text{bon}} + p(1 - p)(1 - 2p)\mu_{\text{bon}}^3 + 3 C_{\text{tr}} D_{\text{bon}}$$

$$\mu_4 = \mu_{4,r} + p \cdot \mu_{4,\text{bon}} + 4p(1 - p)\mu_{3,\text{bon}} \mu_{\text{bon}} + 6p(1 - p)(1 - 2p) D_{\text{bon}} \mu_{\text{bon}}^2 + p(1 - p)(1 - 3p + 3p^2)\mu_{\text{bon}}^4$$

3. **Skewness ($\gamma_1$) and Excess Kurtosis ($\gamma_2$):**

$$\gamma_1 = \frac{\mu_3}{\sigma^3} = \frac{\mu_3}{DX^{3/2}}, \qquad \gamma_2 = \frac{\mu_4}{\sigma^4} - 3 = \frac{\mu_4}{DX^2} - 3$$

---

## Summary Table

| Metric | Formula | Notes |
| --- | --- | --- |
| **Multiplier Moments ($M$)** | $\mu_M = 4.2, \; E[M^2] = 27.8$ <br> $E[M^3] = 232.2, \; E[M^4] = 2144.6$ | Equiprobable draw from $\{1, 2, 3, 5, 10\}$ |
| **Normalized Base Moments** | $m_{k,X}' = \dfrac{S_k}{N \cdot C_{\text{spin}}^k}$ | Normalized to base spin cost $C_{\text{spin}}$ |
| **Single Free-Spin Variance** | $D_{\text{fg}} = 27.8 \cdot m_{2,X}' - (4.2 \cdot \mu_r)^2$ | Equivalent to $27.8 D_r + 10.16 \mu_r^2$ |
| **Total Expected Value ($EV$)** | $\mu_r + \dfrac{p L}{1 - p L}\mu_{\text{fg}}$ | Combined base and recursive free-spin RTP |
| **Total Variance ($DX$)** | $D_r + p D_{\text{bon}} + p(1 - p)\mu_{\text{bon}}^2 + 2 C_{\text{tr}} \mu_{\text{bon}}$ | With $D_{\text{bon}} = L \cdot D_{\text{bf}}$ and $\mu_{\text{bon}} = \langle L \rangle \mu_{\text{fg}}$ |
| **Skewness & Excess Kurtosis** | $\gamma_1 = \dfrac{\mu_3}{DX^{3/2}}, \quad \gamma_2 = \dfrac{\mu_4}{DX^2} - 3$ | Used in Cornish–Fisher & Edgeworth adjustments |
