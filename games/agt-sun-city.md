# Mathematical Model for AGT / Sun City (Geometric Stop-Scatter Free Spins)

This specification defines the closed-form equations for calculating Expected Value ($EV$) and Variance ($DX$) of **AGT / Sun City**. In this game, landing 2 scatters (on reels 1 and 5) on a base spin triggers a free-game series that continues across bonus reels until 2 scatters land again. Scatters pay no standalone scatter award, line wins may occur on any spin (including trigger and stop spins), and the stopping spin counts as the final free spin of the bonus series with its line payouts accumulated in `Stf`.

---

## 1. Bet-Cost Normalization & Brute-Force Counters

Let $C_{\text{spin}}$ (`cost`) denote the spin cost in credit units. All raw counters ($S, Q, S_{\text{tf}}$) are normalized to **base bet multiples** ($\times\text{BaseBet}$).

### A. Regular (Base) Reels ($N_r$ Combinations)

* **Mean Base Spin Payout ($\mu_r$):**

$$\mu_r = \frac{S_r}{N_r \cdot C_{\text{spin}}}$$

* **Base Spin Variance ($D_r$):**

$$D_r = \frac{Q_r}{N_r \cdot C_{\text{spin}}^2} - \mu_r^2$$

* **Free-Game Trigger Probability per Base Spin ($p_r$):**

$$p_r = \frac{C_{\text{fg}, r}}{N_r}$$

* **Mean Trigger Spin Payout ($\mu_{\text{tr}}$):**

$$\mu_{\text{tr}} = \begin{cases} \dfrac{S_{\text{tf}, r}}{C_{\text{fg}, r} \cdot C_{\text{spin}}}, & C_{\text{fg}, r} > 0 \\ 0, & C_{\text{fg}, r} = 0 \end{cases}$$

* **Base Trigger Covariance ($C_{\text{tr}}$):**

$$C_{\text{tr}} = p_r \cdot (\mu_{\text{tr}} - \mu_r)$$

### B. Bonus Reels ($N_f$ Combinations)

* **Stop Probability per Free Spin ($p_f$):**

$$p_f = \frac{C_{\text{fg}, f}}{N_f} \quad (0 < p_f < 1)$$

* **Unconditional Mean Free-Spin Payout ($\mu_f$):**

$$\mu_f = \frac{S_f}{N_f \cdot C_{\text{spin}}}$$

* **Unconditional Free-Spin Variance ($D_f$):**

$$D_f = \frac{Q_f}{N_f \cdot C_{\text{spin}}^2} - \mu_f^2$$

* **Mean Stopping Spin Payout ($\mu_{\text{stop}}$):**

$$\mu_{\text{stop}} = \begin{cases} \dfrac{S_{\text{tf}, f}}{C_{\text{fg}, f} \cdot C_{\text{spin}}}, & C_{\text{fg}, f} > 0 \\ 0, & C_{\text{fg}, f} = 0 \end{cases}$$

---

## 2. Bonus Series Length & Expected Value ($EV$)

Because the stopping spin is included in the bonus series, the number of free spins $L$ per triggered bonus follows a geometric distribution on $\{1, 2, 3, \dots\}$ with stopping probability $p_f$:

$$P(L = k) = (1 - p_f)^{k - 1} p_f, \qquad k = 1, 2, 3, \dots$$

* **Expected Free Spins per Bonus Trigger ($\langle L \rangle$):**

$$\langle L \rangle = E[L] = \frac{1}{p_f}, \qquad \text{Var}(L) = \frac{1 - p_f}{p_f^2}$$

* **Expected Free Spins per Paid Base Spin ($q$):**

$$q = p_r \cdot \langle L \rangle = \frac{p_r}{p_f}$$

* **Expected Bonus Series Payout ($\mu_{\text{bon}}$):**
A bonus series of $L$ free spins comprises $(L - 1)$ continuing spins with conditional mean $\mu_{\text{cont}} = \frac{\mu_f - p_f \mu_{\text{stop}}}{1 - p_f}$ plus $1$ stopping spin with mean $\mu_{\text{stop}}$:

$$\mu_{\text{bon}} = E[L - 1] \cdot \mu_{\text{cont}} + \mu_{\text{stop}} = \frac{1 - p_f}{p_f} \cdot \frac{\mu_f - p_f \mu_{\text{stop}}}{1 - p_f} + \mu_{\text{stop}} = \frac{\mu_f}{p_f} = \langle L \rangle \cdot \mu_f$$

* **Total Expected Value ($EV$):**

$$EV = \mu_r + p_r \cdot \mu_{\text{bon}} = \mu_r + \frac{p_r}{p_f} \cdot \mu_f = \mu_r + q \cdot \mu_f$$

---

## 3. Bonus Series Variance ($D_{\text{bon}}$) & Total Cycle Variance ($DX$)

### A. Continuing Spin Moments & Bonus Series Variance ($D_{\text{bon}}$)

With $m_{2,f}' = D_f + \mu_f^2$ and baseline stop-spin second moment approximation $m_{2,\text{stop}}' \approx \mu_{\text{stop}}^2$ ($D_{\text{stop}} \approx 0$ when no separate stop-spin squared counter $Q_{\text{tf}, f}$ is stored):

$$\mu_{\text{cont}} = \frac{\mu_f - p_f \cdot \mu_{\text{stop}}}{1 - p_f}$$

$$m_{2,\text{cont}}' \approx \frac{m_{2,f}' - p_f \cdot \mu_{\text{stop}}^2}{1 - p_f}, \qquad D_{\text{cont}} \approx m_{2,\text{cont}}' - \mu_{\text{cont}}^2$$

> If a dedicated squared counter $Q_{\text{tf}, f}$ for stop spins is available, set $m_{2,\text{stop}}' = \frac{Q_{\text{tf}, f}}{C_{\text{fg}, f} \cdot C_{\text{spin}}^2}$ and $D_{\text{stop}} = m_{2,\text{stop}}' - \mu_{\text{stop}}^2$.

Applying the law of total variance across $(L - 1)$ continuing spins and the stopping spin gives:

$$D_{\text{bon}} = D_{\text{stop}} + \frac{1 - p_f}{p_f} \cdot D_{\text{cont}} + \frac{1 - p_f}{p_f^2} \cdot \mu_{\text{cont}}^2$$

### B. Total Cycle Variance ($DX$)

For total spin cycle payout $W_{\text{cycle}} = X_r + I_r \cdot W_{\text{bon}}$ with $I_r \sim \text{Bernoulli}(p_r)$ and $\text{Cov}(X_r, I_r) = C_{\text{tr}} = p_r(\mu_{\text{tr}} - \mu_r)$:

$$DX = D_r + p_r \cdot D_{\text{bon}} + p_r(1 - p_r) \cdot \mu_{\text{bon}}^2 + 2 \cdot C_{\text{tr}} \cdot \mu_{\text{bon}}, \qquad \sigma = \sqrt{DX}$$

---

## Summary Table

| Metric | Formula | Notes |
| --- | --- | --- |
| **Mean Series Length ($\langle L \rangle$)** | $\dfrac{1}{p_f}$ | Geometric on $\{1, 2, \dots\}$ including stop spin |
| **Free Spins per Base Spin ($q$)** | $\dfrac{p_r}{p_f}$ | Equals $p_r \cdot \langle L \rangle$ |
| **Expected Bonus Payout ($\mu_{\text{bon}}$)** | $\dfrac{\mu_f}{p_f}$ | Independent of stop-spin line-win split |
| **Total Expected Value ($EV$)** | $\mu_r + \dfrac{p_r}{p_f}\mu_f$ | Combined base and bonus RTP |
| **Bonus Variance ($D_{\text{bon}}$)** | $D_{\text{stop}} + \dfrac{1 - p_f}{p_f}D_{\text{cont}} + \dfrac{1 - p_f}{p_f^2}\mu_{\text{cont}}^2$ | Accounts for geometric length variance & stop spin |
| **Total Variance ($DX$)** | $D_r + p_r D_{\text{bon}} + p_r(1 - p_r)\mu_{\text{bon}}^2 + 2 C_{\text{tr}}\mu_{\text{bon}}$ | Includes base-to-trigger covariance $C_{\text{tr}}$ |
