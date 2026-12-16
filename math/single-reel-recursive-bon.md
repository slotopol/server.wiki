
# Mathematical Model: Single-Reel Set with Recursive Free Spins, Bonus Mini-Games, and Exact Covariance

This document defines the exact closed-form equations for calculating the Expected Value ($EV$ / $RTP$) and Total Variance ($DX$) of a slot machine utilizing a **single reel set**, **recursive free spins**, and up to $M \in \{0..4\}$ **bonus mini-game features**.

The model explicitly accounts for:

1. Bet-cost normalization of all raw counters ($S, Q, S_{\text{tf}}, S_{\text{tb}}$) by $C_{\text{spin}}$ (`cost`).
2. Concurrent line wins on spins that trigger bonus mini-games via single-spin trigger payout counter $S_{\text{tb}}$.
3. Substantial scatter/line payouts occurring on spins that trigger free spin series via single-spin trigger payout counter $S_{\text{tf}}$.
4. Mutual exclusivity between free spin triggers and mini-game triggers on the same spin.
5. Both bonus multiplier regimes (Variant A and Variant B).

---

## 1. Combinatorial Scope, Bet-Cost Normalization & Accumulated Counters

### Full Search Space & Spin Cost

For a 5-reel slot with reel strip lengths $\{r_1, r_2, r_3, r_4, r_5\}$, the total number of reel combinations is:

$$N = r_1 \cdot r_2 \cdot r_3 \cdot r_4 \cdot r_5$$

Let $C_{\text{spin}}$ (`cost`, where $C_{\text{spin}} > 0$) denote the base spin cost in credit units. Normalizing raw payout counters by powers of $C_{\text{spin}}$ expresses all moments and covariances in **base bet multiples** ($\times\text{BaseBet}$).

### Accumulated Counters from Full Combinatorial Search

Let $x_n$ denote the raw base reel payout (lines and scatters, excluding mini-games) on combination $n \in \{1 \dots N\}$, and let $k_n \in \{0, L_3, L_4, L_5\}$ denote the initial free spins awarded on combination $n$ with trigger indicator $I_n = \mathbf{1}_{k_n > 0} \in \{0, 1\}$:

* **$S$**: Total raw sum of base reel payouts across all $N$ combinations ($\sum_{n=1}^{N} x_n$).
* **$Q$**: Raw sum of squared base reel payouts across all $N$ combinations ($\sum_{n=1}^{N} x_n^2$).
* **$C_{\text{fg}}$**: Total count of combinations triggering a free spin series ($C_{\text{fg}} = \sum_{n=1}^{N} I_n$).
* **$C_{\text{fs}}$**: Total count of initial free spins awarded across all trigger events ($\sum_{n=1}^{N} k_n$).
* **$Q_{\text{fs}}$**: Sum of squared initial free spin series lengths across all trigger events ($\sum_{n=1}^{N} k_n^2$).
* **$C_b[i]$**: Array of counters ($i = 1 \dots M$) recording the number of combinations that trigger the $i$-th bonus mini-game.
* **$S_{\text{tf}}$** *(Sum of Trigger Freespin-Initiating Payouts)*: Raw sum of single-spin base reel payouts on combinations that trigger free spins (without multiplying by $k_n$):

$$S_{\text{tf}} = \sum_{n=1}^{N} x_n \cdot I_n = \sum_{k_n > 0} x_n$$

* **$S_{\text{tb}}$** *(Sum of Trigger Bonus-Initiating Payouts)*: Raw sum of single-spin base reel payouts $x_n$ on spins where any bonus mini-game is triggered:

$$S_{\text{tb}} = \sum_{n \in \text{bonus}} x_n$$

---

## 2. Base Reel Statistics (Excl. Mini-Games & Free Spins, Normalized)

* **Base Reel Expected Value ($\mu$):**

$$\mu = \frac{S}{N \cdot C_{\text{spin}}}$$

* **Base Reel Variance ($D$):**

$$D = \frac{Q}{N \cdot C_{\text{spin}}^2} - \mu^2$$

---

## 3. Bonus Mini-Game Statistics

Each $i$-th mini-game ($i \in \{1 \dots M\}$) is evaluated independently of reel positions in normalized bet units and characterized by:

* **Trigger Probability per Spin ($p_{b,i}$):**

$$p_{b,i} = \frac{C_b[i]}{N}$$

* **Conditional Expected Value ($\mu_{b,i}$):** Normalized expected payout when the $i$-th mini-game is triggered.
* **Conditional Variance ($D_{b,i}$):** Normalized variance of the payout when the $i$-th mini-game is triggered.

Let $Y_i$ be the normalized random payout contributed by the $i$-th mini-game on a single spin. The total expected mini-game payout per spin is:

$$\mu_{\text{mini}} = \sum_{i=1}^{M} p_{b,i} \cdot \mu_{b,i}$$

### Total Mini-Game Variance per Spin ($D_{\text{mini}}$)

#### Case 1: Mutually Exclusive Mini-Games (Standard)

At most one mini-game type can trigger per spin:

$$D_{\text{mini}} = \sum_{i=1}^{M} p_{b,i} \left( D_{b,i} + \mu_{b,i}^2 \right) - \mu_{\text{mini}}^2$$

#### Case 2: Independent / Simultaneous Mini-Games

Different mini-game types can trigger independently on the same spin:

$$D_{\text{mini}} = \sum_{i=1}^{M} \left[ p_{b,i} \cdot D_{b,i} + p_{b,i}(1 - p_{b,i}) \cdot \mu_{b,i}^2 \right]$$

---

## 4. Exact Covariance Terms

### A. Covariance Between Base Payout and Mini-Games ($C_{XY}$)

Let $C_{b,\text{tot}} = \sum_{i=1}^{M} C_b[i]$ and $p_{b,\text{tot}} = \sum_{i=1}^{M} p_{b,i} = \frac{C_{b,\text{tot}}}{N}$ be the total probability of triggering any mini-game (for mutually exclusive mini-games), and let $`\bar{\mu}_b = \frac{\mu_{\text{mini}}}{p_{b,\text{tot}}}`$ be the average conditional mini-game payout (if $p_{b,\text{tot}} = 0$, $C_{XY} = 0$).

The normalized mean base-reel payout on spins that trigger a bonus mini-game is:

$$\mu_{\text{tb}} = \begin{cases} \dfrac{S_{\text{tb}}}{C_{b,\text{tot}} \cdot C_{\text{spin}}}, & C_{b,\text{tot}} > 0 \\ 0, & C_{b,\text{tot}} = 0 \end{cases}$$

Using $S_{\text{tb}}$, the exact covariance between the normalized base reel payout $X$ and the mini-game payout $Y_{\text{mini}}$ on a single spin is:

$$C_{XY} = \text{Cov}(X, Y_{\text{mini}}) = p_{b,\text{tot}} \cdot \mu_{\text{tb}} \cdot \bar{\mu}_b - \mu \cdot \mu_{\text{mini}} = \left( \frac{S_{\text{tb}}}{N \cdot C_{\text{spin}}} \cdot \bar{\mu}_b \right) - \mu \cdot \mu_{\text{mini}}$$

> **Note:** If $S_{\text{tb}}$ is accumulated per mini-game type weighted by each triggered mini-game's expected value $\mu_{b,i(n)}$, this simplifies directly to $C_{XY} = \frac{S_{\text{tb}}}{N \cdot C_{\text{spin}}} - \mu \cdot \mu_{\text{mini}}$ .

### B. Covariance Between Base Payout and Free Spin Length ($C_{XK}$)

Let $p = HR_{\text{fg}} = \frac{C_{\text{fg}}}{N}$ be the free-spin trigger probability, and let $L_{\text{eff}} = \frac{C_{\text{fs}}}{C_{\text{fg}}}$ (for $C_{\text{fg}} > 0$, else $0$) be the mean initial free spins awarded per trigger. Because $S_{\text{tf}}$ stores single-spin trigger payouts, the normalized mean payout of a triggering spin is:

$$\mu_{\text{tf}} = E[X \mid K > 0] = \begin{cases} \dfrac{S_{\text{tf}}}{C_{\text{fg}} \cdot C_{\text{spin}}}, & C_{\text{fg}} > 0 \\ 0, & C_{\text{fg}} = 0 \end{cases}$$

The covariance between the normalized base reel payout $X$ and the binary trigger indicator $`I = \mathbf{1}_{K > 0}`$ is $`C_{\text{tr}} = p \cdot (\mu_{\text{tf}} - \mu)`$. Scaling by $L_{\text{eff}}$ gives the covariance between $X$ and the initial free spin award $K$:

$$C_{XK} = \text{Cov}(X, K) = L_{\text{eff}} \cdot p \cdot (\mu_{\text{tf}} - \mu) = \frac{S_{\text{tf}} \cdot L_{\text{eff}}}{N \cdot C_{\text{spin}}} - \mu \cdot E[K]$$

> **Note:** When all trigger tiers award the same initial length $L_3 = L_4 = L_5 = L$, $K = L \cdot I$ holds identically and $C_{XK} = L \cdot C_{\text{tr}}$ is exact.

### C. Covariance Between Mini-Games and Free Spin Length ($C_{YK}$)

Because free spin triggers and mini-game triggers are mutually exclusive on the same spin ($Y_{\text{mini}} \cdot K = 0$):

$$C_{YK} = \text{Cov}(Y_{\text{mini}}, K) = -\mu_{\text{mini}} \cdot E[K]$$

---

## 5. Combined Single-Spin Parameters ($\mu_{\text{spin}}, D_{\text{spin}}$)

Incorporating the exact base-to-mini-game covariance $C_{XY}$:

* **Combined Single-Spin Expected Value ($\mu_{\text{spin}}$):**

$$\mu_{\text{spin}} = \mu + \mu_{\text{mini}}$$

* **Combined Single-Spin Variance ($D_{\text{spin}}$):**

$$D_{\text{spin}} = D + D_{\text{mini}} + 2 \cdot C_{XY}$$

---

## 6. Recursive Free Spins Model

* **Bonus Hit Rate ($HR_{\text{fg}}$):**

$$HR_{\text{fg}} = p = \frac{C_{\text{fg}}}{N}$$

* **Mean Initial Free Spins per Trigger ($L_{\text{eff}}$):**

$$L_{\text{eff}} = \begin{cases} \dfrac{C_{\text{fs}}}{C_{\text{fg}}}, & C_{\text{fg}} > 0 \\ 0, & C_{\text{fg}} = 0 \end{cases}$$

* **Expected Initial Free Spins ($E[K]$):**

$$E[K] = \frac{C_{\text{fs}}}{N} = p \cdot L_{\text{eff}}$$

* **Variance of Initial Free Spins ($\text{Var}(K)$):**

$$\text{Var}(K) = \frac{Q_{\text{fs}}}{N} - \left(\frac{C_{\text{fs}}}{N}\right)^2$$

* **Recursive Free Spin Ratio ($q$):** Total expected free spins generated per paid spin (converging under $E[K] < 1$):

$$q = \frac{E[K]}{1 - E[K]} = \frac{C_{\text{fs}}}{N - C_{\text{fs}}}$$

* **Variance of Total Free Spins Series Length ($\text{Var}(N_{\text{fg}})$):**

$$\text{Var}(N_{\text{fg}}) = \frac{\text{Var}(K)}{(1 - E[K])^3}$$

---

## 7. Total Expected Value ($EV$) and Total Variance ($DX$)

### Variant A: Multiplier $m$ Applies to Both Reel Wins and Mini-Games

During free spins, all spin wins are multiplied by $m$. The total covariance of a single spin with its awarded free spins is $C_{\text{spin},K} = C_{XK} + C_{YK}$:

* **Total Expected Value ($EV$):**

$$EV = \mu_{\text{spin}} \cdot (1 + m \cdot q)$$

* **Total Variance ($DX$):**

$$DX = D_{\text{spin}} \left(1 + q \cdot m^2\right) + (m \cdot \mu_{\text{spin}})^2 \cdot \frac{\text{Var}(K)}{(1 - E[K])^3} + 2 \cdot \frac{m \cdot \mu_{\text{spin}}}{1 - E[K]} \cdot (C_{XK} + C_{YK}) \cdot (1 + q \cdot m)$$

---

### Variant B: Multiplier $m$ Applies Only to Reel Wins (Mini-Games Unscaled)

During free spins, regular reel payouts are multiplied by $m$, while mini-game payouts remain unscaled ($1\times$). The single free spin parameters are:

$$\mu_{\text{fg}} = m \cdot \mu + \mu_{\text{mini}}$$

$$D_{\text{fg}} = m^2 \cdot D + D_{\text{mini}} + 2 \cdot m \cdot C_{XY}$$

Applying the Law of Total Variance with exact trigger covariances yields:

* **Total Expected Value ($EV$):**

$$EV = \mu_{\text{spin}} + q \cdot \mu_{\text{fg}} = \mu \cdot (1 + m \cdot q) + \mu_{\text{mini}} \cdot (1 + q)$$

* **Total Variance ($DX$):**

$$DX = D_{\text{spin}} + q \cdot D_{\text{fg}} + \mu_{\text{fg}}^2 \cdot \frac{\text{Var}(K)}{(1 - E[K])^3} + 2 \cdot \frac{\mu_{\text{fg}}}{1 - E[K]} \Big[ (C_{XK} + C_{YK}) + q \cdot (m \cdot C_{XK} + C_{YK}) \Big]$$

---

## Summary Table of Variables

| Variable | Formula / Source | Description |
| --- | --- | --- |
| **$N$** | $r_1 \cdot r_2 \cdot r_3 \cdot r_4 \cdot r_5$ | Total combinatorial search space |
| **$\mu, D$** | $\frac{S}{N \cdot C_{\text{spin}}}, \quad \frac{Q}{N \cdot C_{\text{spin}}^2} - \mu^2$ | Normalized base reel EV and Variance (excl. mini-games) |
| **$p_{b,i}$** | $C_b[i] / N$ | Trigger probability of mini-game $i$ per spin |
| **$\mu_{\text{mini}}, D_{\text{mini}}$** | *See Section 3* | Normalized total mini-game EV and Variance per spin |
| **$C_{XY}$** | $`\left(\frac{S_{\text{tb}}}{N \cdot C_{\text{spin}}} \cdot \bar{\mu}_b\right) - \mu \cdot \mu_{\text{mini}}`$ | Exact covariance between reel wins and mini-games |
| **$\mu_{\text{tf}}$** | $S_{\text{tf}} / (C_{\text{fg}} \cdot C_{\text{spin}})$ | Normalized mean base payout of a triggering spin |
| **$C_{XK}$** | $L_{\text{eff}} \cdot p \cdot (\mu_{\text{tf}} - \mu)$ | Exact covariance between reel wins and free spin length |
| **$C_{YK}$** | $-\mu_{\text{mini}} \cdot E[K]$ | Covariance between mini-games and free spin length |
| **$\mu_{\text{spin}}, D_{\text{spin}}$** | $\mu + \mu_{\text{mini}}, \quad D + D_{\text{mini}} + 2 C_{XY}$ | Combined EV and Variance of 1 base spin |
| **$q$** | $C_{\text{fs}} / (N - C_{\text{fs}})$ | Expected total free spins per paid spin |
| **$\text{Var}(N_{\text{fg}})$** | $\frac{Q_{\text{fs}}/N - (C_{\text{fs}}/N)^2}{(1 - C_{\text{fs}}/N)^3}$ | Variance of total free spin series length |
| **$EV$** | Variant A or Variant B | **Total Game Expected Value (RTP)** |
| **$DX$** | Variant A or Variant B | **Total Game Variance** |
| **$\sigma$** | $\sqrt{DX}$ | Standard Deviation ($\sigma$) |
