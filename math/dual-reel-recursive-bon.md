# Mathematical Model: Dual-Reel Set with Recursive Free Spins, Bonus Mini-Games, and Exact Covariances

This document defines the exact closed-form equations for calculating the Expected Value ($EV$ / $RTP$), Total Variance ($DX$), and Hit Rates of a slot machine utilizing **two independent reel sets**:

1. **Regular Reel Set ($r$)** — evaluated during paid base spins.
2. **Free Spin Reel Set ($f$)** — evaluated during recursive free spins.

Both reel sets can trigger free spin series and up to $M \in \{0..4\}$ independent bonus mini-game features (subscript $b$). The parameters $\mu_f$ and $D_f$ represent the **unscaled**, cost-normalized reel statistics of the free spin reels (excluding mini-games and multiplier $m$).

---

## 1. Combinatorial Scope, Bet-Cost Normalization & Accumulated Counters

Let $C_{\text{spin},r}$ (`cost_r`) and $C_{\text{spin},f}$ (`cost_f`) denote the spin cost in credit units on the regular and free spin reel sets, respectively ($C_{\text{spin},r} > 0$, $C_{\text{spin},f} > 0$; typically $C_{\text{spin},r} = C_{\text{spin},f} = C_{\text{spin}}$). Normalizing raw payout counters by powers of spin cost expresses all moments and covariances in **base bet multiples** ($\times\text{BaseBet}$).

### A. Regular Game Reel Set ($r$)

Let $x_{n,r}$ denote the raw base line/scatter payout on combination $n \in \{1 \dots N_r\}$, and let $k_{n,r} \in \{0, L_{3,r}, L_{4,r}, L_{5,r}\}$ denote the initial free spins awarded with trigger indicator $`I_{n,r} = \mathbf{1}_{k_{n,r} > 0} \in \{0, 1\}`$:

* **Total Combinations ($N_r$):** $N_r = r_{1,r} \cdot r_{2,r} \cdot r_{3,r} \cdot r_{4,r} \cdot r_{5,r}$
* **$S_r$**: Raw sum of line/scatter payouts across all $N_r$ regular combinations ($\sum_{n=1}^{N_r} x_{n,r}$).
* **$Q_r$**: Raw sum of squared line/scatter payouts across all $N_r$ regular combinations ($\sum_{n=1}^{N_r} x_{n,r}^2$).
* **$C_{\text{fg},r}$**: Count of regular combinations triggering a free spin series ($C_{\text{fg},r} = \sum_{n=1}^{N_r} I_{n,r}$).
* **$C_{\text{fs},r}$**: Total initial free spins awarded across all regular triggers ($\sum_{n=1}^{N_r} k_{n,r}$).
* **$Q_{\text{fs},r}$**: Sum of squared initial free spin series lengths across all regular triggers ($\sum_{n=1}^{N_r} k_{n,r}^2$).
* **$C_{b,r}[i]$**: Array of counters ($i = 1 \dots M$) recording the count of regular combinations triggering the $i$-th bonus mini-game.
* **$S_{\text{tf},r}$** *(Sum of Trigger Freespin-Initiating Payouts — Regular)*: Raw sum of single-spin regular reel payouts on combinations that trigger free spins (without multiplying by $k_{n,r}$):

$$S_{\text{tf},r} = \sum_{n=1}^{N_r} x_{n,r} \cdot I_{n,r} = \sum_{k_{n,r} > 0} x_{n,r}$$

* **$S_{\text{tb},r}$** *(Sum of Trigger Bonus-Initiating Payouts — Regular)*: Raw sum of single-spin regular reel payouts $x_{n,r}$ on spins where any bonus mini-game triggers:

$$S_{\text{tb},r} = \sum_{n \in \text{bonus}_r} x_{n,r}$$

### B. Free Spin Reel Set ($f$)

Let $x_{n,f}$ denote the raw unscaled line/scatter payout on free spin combination $n \in \{1 \dots N_f\}$, and let $`k_{n,f} \in \{0, L_{3,f}, L_{4,f}, L_{5,f}\}`$ denote the re-triggered free spins awarded with re-trigger indicator $`I_{n,f} = \mathbf{1}_{k_{n,f} > 0} \in \{0, 1\}`$:

* **Total Combinations ($N_f$):** $N_f = r_{1,f} \cdot r_{2,f} \cdot r_{3,f} \cdot r_{4,f} \cdot r_{5,f}$
* **$S_f$**: Raw sum of unscaled line/scatter payouts across all $N_f$ free spin combinations ($\sum_{n=1}^{N_f} x_{n,f}$).
* **$Q_f$**: Raw sum of squared unscaled line/scatter payouts across all $N_f$ free spin combinations ($\sum_{n=1}^{N_f} x_{n,f}^2$).
* **$C_{\text{fg},f}$**: Count of free spin combinations triggering a re-trigger ($C_{\text{fg},f} = \sum_{n=1}^{N_f} I_{n,f}$).
* **$C_{\text{fs},f}$**: Total re-triggered free spins awarded across all free spin triggers ($\sum_{n=1}^{N_f} k_{n,f}$).
* **$Q_{\text{fs},f}$**: Sum of squared re-triggered free spin series lengths across all free spin triggers ($\sum_{n=1}^{N_f} k_{n,f}^2$).
* **$C_{b,f}[i]$**: Array of counters ($i = 1 \dots M$) recording the count of free spin combinations triggering the $i$-th bonus mini-game.
* **$S_{\text{tf},f}$** *(Sum of Trigger Freespin-Initiating Payouts — Free Spins)*: Raw sum of unscaled single-spin free spin reel payouts on combinations that trigger a re-trigger (without multiplying by $k_{n,f}$):

$$S_{\text{tf},f} = \sum_{n=1}^{N_f} x_{n,f} \cdot I_{n,f} = \sum_{k_{n,f} > 0} x_{n,f}$$

* **$S_{\text{tb},f}$** *(Sum of Trigger Bonus-Initiating Payouts — Free Spins)*: Raw sum of unscaled single-spin free spin reel payouts $x_{n,f}$ on spins where any bonus mini-game triggers:

$$S_{\text{tb},f} = \sum_{n \in \text{bonus}_f} x_{n,f}$$

---

## 2. Unscaled Reel-Only Statistics (Excl. Mini-Games & Free Spins, Normalized)

### Regular Reel Set ($r$)

* **Reel Expected Value ($\mu_r$):**

$$\mu_r = \frac{S_r}{N_r \cdot C_{\text{spin},r}}$$

* **Reel Variance ($D_r$):**

$$D_r = \frac{Q_r}{N_r \cdot C_{\text{spin},r}^2} - \mu_r^2$$

### Free Spin Reel Set ($f$)

* **Unscaled Reel Expected Value ($\mu_f$):**

$$\mu_f = \frac{S_f}{N_f \cdot C_{\text{spin},f}}$$

* **Unscaled Reel Variance ($D_f$):**

$$D_f = \frac{Q_f}{N_f \cdot C_{\text{spin},f}^2} - \mu_f^2$$

---

## 3. Bonus Mini-Game Statistics ($b$)

Each $i$-th mini-game ($i \in \{1 \dots M\}$) is characterized in normalized base-bet units ($\times\text{BaseBet}$) by its conditional expected payout $\mu_{b,i}$ and conditional variance $D_{b,i}$ upon triggering. If the $i$-th mini-game is line-triggered and its raw parameters $(E_{b,i}, D_{b,i})$ were computed per line bet with $N_{\text{lines}}$ active lines, normalize them first:

$$\mu_{b,i} = \frac{E_{b,i}}{N_{\text{lines}}}, \qquad D_{b,i} = \frac{D_{b,i,\text{line}}}{N_{\text{lines}}^2}$$

Its trigger probabilities on each reel set are:

$$p_{b,r}[i] = \frac{C_{b,r}[i]}{N_r}, \qquad p_{b,f}[i] = \frac{C_{b,f}[i]}{N_f}$$

For any reel set $s \in \{r, f\}$, the expected mini-game payout per single spin is:

$$\mu_{\text{mini},s} = \sum_{i=1}^{M} p_{b,s}[i] \cdot \mu_{b,i}$$

### Mini-Game Variance per Single Spin ($D_{\text{mini},s}$)

* **Case 1: Mutually Exclusive Mini-Games (Standard — at most one mini-game per spin):**

$$D_{\text{mini},s} = \sum_{i=1}^{M} p_{b,s}[i] \left( D_{b,i} + \mu_{b,i}^2 \right) - \mu_{\text{mini},s}^2$$

* **Case 2: Independent / Simultaneous Mini-Games (multiple mini-games can trigger together):**

$$D_{\text{mini},s} = \sum_{i=1}^{M} \left[ p_{b,s}[i] \cdot D_{b,i} + p_{b,s}[i]\left(1 - p_{b,s}[i]\right) \cdot \mu_{b,i}^2 \right]$$

---

## 4. Exact Cross-Covariances per Reel Set ($s \in \{r, f\}$)

For each reel set $s \in \{r, f\}$, let:

* $C_{b,\text{tot},s} = \sum_{i=1}^{M} C_{b,s}[i]$ and $p_{b,\text{tot},s} = \sum_{i=1}^{M} p_{b,s}[i] = \frac{C_{b,\text{tot},s}}{N_s}$,
* $`\bar{\mu}_{b,s} = \frac{\mu_{\text{mini},s}}{p_{b,\text{tot},s}}`$ (with $`\bar{\mu}_{b,s} = 0`$ if $`p_{b,\text{tot},s} = 0`$),
* $\mu_{\text{tb},s} = \frac{S_{\text{tb},s}}{C_{b,\text{tot},s} \cdot C_{\text{spin},s}}$ (with $\mu_{\text{tb},s} = 0$ if $C_{b,\text{tot},s} = 0$) — normalized mean reel payout on bonus-triggering spins,
* $p_s = HR_{\text{fg},s} = \frac{C_{\text{fg},s}}{N_s}$ — free-spin trigger/re-trigger probability per spin,
* $L_{\text{eff},s} = \frac{C_{\text{fs},s}}{C_{\text{fg},s}}$ (with $L_{\text{eff},s} = 0$ if $C_{\text{fg},s} = 0$) — mean free spins awarded per trigger/re-trigger,
* $\mu_{\text{tf},s} = \frac{S_{\text{tf},s}}{C_{\text{fg},s} \cdot C_{\text{spin},s}}$ (with $\mu_{\text{tf},s} = 0$ if $C_{\text{fg},s} = 0$) — normalized mean reel payout on free-spin triggering spins.

### A. Reel Payout vs. Mini-Game Payout Covariance ($C_{XY,s}$)

$$C_{XY,s} = \text{Cov}(X_s, Y_{\text{mini},s}) = p_{b,\text{tot},s} \cdot \mu_{\text{tb},s} \cdot \bar{\mu}_{b,s} - \mu_s \cdot \mu_{\text{mini},s} = \left( \frac{S_{\text{tb},s}}{N_s \cdot C_{\text{spin},s}} \cdot \bar{\mu}_{b,s} \right) - \mu_s \cdot \mu_{\text{mini},s}$$

> **Note:** If $S_{\text{tb},s}$ is accumulated per mini-game type weighted by each triggered mini-game's normalized expected value $\mu_{b,i(n)}$, this simplifies directly to $C_{XY,s} = \frac{S_{\text{tb},s}}{N_s \cdot C_{\text{spin},s}} - \mu_s \cdot \mu_{\text{mini},s}$ .

### B. Reel Payout vs. Free Spin Length Covariance ($C_{XK,s}$)

The covariance between the normalized reel payout $X_s$ and the binary trigger indicator $`I_s = \mathbf{1}_{K_s > 0}`$ is $`C_{\text{tr},s} = p_s \cdot (\mu_{\text{tf},s} - \mu_s)`$. Scaling by $L_{\text{eff},s}$ gives the covariance between $X_s$ and the awarded free spin length $K_s$:

$$C_{XK,s} = \text{Cov}(X_s, K_s) = L_{\text{eff},s} \cdot p_s \cdot (\mu_{\text{tf},s} - \mu_s) = \frac{S_{\text{tf},s} \cdot L_{\text{eff},s}}{N_s \cdot C_{\text{spin},s}} - \mu_s \cdot E[K_s]$$

> **Note:** When all trigger tiers on reel set $s$ award an identical free spin count ($L_{3,s} = L_{4,s} = L_{5,s} = L_s$), $K_s = L_s \cdot I_s$ holds identically and $C_{XK,s} = L_s \cdot C_{\text{tr},s}$ is exact.

### C. Mini-Game Payout vs. Free Spin Length Covariance ($C_{YK,s}$)

Assuming free spins and mini-games are mutually exclusive on the same spin ($Y_{\text{mini},s} \cdot K_s = 0$):

$$C_{YK,s} = \text{Cov}(Y_{\text{mini},s}, K_s) = -\mu_{\text{mini},s} \cdot E[K_s]$$

---

## 5. Combined Single-Spin Parameters

### A. Regular Spin (Base Paid Spin)

$$\mu_{\text{spin},r} = \mu_r + \mu_{\text{mini},r}$$

$$D_{\text{spin},r} = D_r + D_{\text{mini},r} + 2 \cdot C_{XY,r}$$

### B. Free Spin (Effective Single-Spin Parameters)

The effective parameters of a single free spin depend on whether multiplier $m$ applies to mini-games:

* **Variant A (Multiplier $m$ scales both reel wins and mini-game wins):**

$$\mu_{\text{fg}} = m \cdot (\mu_f + \mu_{\text{mini},f})$$

$$D_{\text{fg}} = m^2 \cdot \left( D_f + D_{\text{mini},f} + 2 \cdot C_{XY,f} \right)$$

$$C_{\text{spin},K,f} = m \cdot \left( C_{XK,f} + C_{YK,f} \right)$$

* **Variant B (Multiplier $m$ scales reel wins only; mini-games remain unscaled $1\times$):**

$$\mu_{\text{fg}} = m \cdot \mu_f + \mu_{\text{mini},f}$$

$$D_{\text{fg}} = m^2 \cdot D_f + D_{\text{mini},f} + 2 \cdot m \cdot C_{XY,f}$$

$$C_{\text{spin},K,f} = m \cdot C_{XK,f} + C_{YK,f}$$

And for the regular spin's total payout covariance with $K_r$ (independent of $m$):

$$C_{\text{spin},K,r} = C_{XK,r} + C_{YK,r}$$

---

## 6. Recursive Free Spin Series Parameters

* **Overall Free Spins Hit Rate ($HR_{\text{fg}}$):**

$$HR_{\text{fg}} = p_r = \frac{C_{\text{fg},r}}{N_r}$$

* **Mean Free Spins per Trigger / Re-Trigger ($L_{\text{eff},r}, L_{\text{eff},f}$):**

$$L_{\text{eff},r} = \begin{cases} \dfrac{C_{\text{fs},r}}{C_{\text{fg},r}}, & C_{\text{fg},r} > 0 \\ 0, & C_{\text{fg},r} = 0 \end{cases}, \qquad L_{\text{eff},f} = \begin{cases} \dfrac{C_{\text{fs},f}}{C_{\text{fg},f}}, & C_{\text{fg},f} > 0 \\ 0, & C_{\text{fg},f} = 0 \end{cases}$$

* **Expected Free Spin Awards per Spin:**

$$E[K_r] = \frac{C_{\text{fs},r}}{N_r} = p_r \cdot L_{\text{eff},r}, \qquad E[K_f] = \frac{C_{\text{fs},f}}{N_f} = p_f \cdot L_{\text{eff},f}$$

* **Variances of Free Spin Awards:**

$$\text{Var}(K_r) = \frac{Q_{\text{fs},r}}{N_r} - (E[K_r])^2, \qquad \text{Var}(K_f) = \frac{Q_{\text{fs},f}}{N_f} - (E[K_f])^2$$

* **Recursive Free Spin Ratio ($q$):** Total expected free spins generated per paid spin (converging under $E[K_f] < 1$):

$$q = E[N_{\text{fg}}] = \frac{E[K_r]}{1 - E[K_f]} = \frac{C_{\text{fs},r} \cdot N_f}{N_r \cdot (N_f - C_{\text{fs},f})}$$

* **Variance of Total Free Spin Series Length ($`\text{Var}(N_{\text{fg}})`$):**

$$\text{Var}(N_{\text{fg}}) = \frac{\text{Var}(K_r)}{(1 - E[K_f])^2} + \frac{E[K_r] \cdot \text{Var}(K_f)}{(1 - E[K_f])^3}$$

---

## 7. Total Expected Value ($EV$) and Total Variance ($DX$)

Using the unified effective single-spin terms ($\mu_{\text{spin},r}, D_{\text{spin},r}, \mu_{\text{fg}}, D_{\text{fg}}, C_{\text{spin},K,r}, C_{\text{spin},K,f}$ defined in Section 5 for Variant A or Variant B):

### Total Expected Value ($EV$ / $RTP$)

$$EV = \mu_{\text{spin},r} + q \cdot \mu_{\text{fg}}$$

### Total Variance ($DX$)

Applying the Law of Total Variance for dual-reel recursive branching processes with exact trigger covariances on both reel sets:

$$DX = D_{\text{spin},r} + q \cdot D_{\text{fg}} + \mu_{\text{fg}}^2 \cdot \text{Var}(N_{\text{fg}}) + 2 \cdot \frac{\mu_{\text{fg}}}{1 - E[K_f]} \left( C_{\text{spin},K,r} + q \cdot C_{\text{spin},K,f} \right)$$

---

## Summary Table of Variables

| Variable | Formula / Source | Description |
| --- | --- | --- |
| **$N_r, N_f$** | $\prod r_{i,r}, \quad \prod r_{i,f}$ | Search space sizes for regular ($r$) and free spin ($f$) reels |
| **$\mu_r, D_r$** | $\frac{S_r}{N_r \cdot C_{\text{spin},r}}, \quad \frac{Q_r}{N_r \cdot C_{\text{spin},r}^2} - \mu_r^2$ | Normalized regular reel-only EV and Variance |
| **$\mu_f, D_f$** | $\frac{S_f}{N_f \cdot C_{\text{spin},f}}, \quad \frac{Q_f}{N_f \cdot C_{\text{spin},f}^2} - \mu_f^2$ | Unscaled, normalized free spin reel-only EV and Variance |
| **$p_{b,s}[i]$** | $C_{b,s}[i] / N_s$ | Trigger probability of mini-game $i$ on reel set $s \in \{r, f\}$ |
| **$\mu_{\text{mini},s}, D_{\text{mini},s}$** | *See Section 3* | Normalized total mini-game EV and Variance per spin on set $s$ |
| **$C_{XY,s}$** | $`\left(\frac{S_{\text{tb},s}}{N_s \cdot C_{\text{spin},s}} \cdot \bar{\mu}_{b,s}\right) - \mu_s \mu_{\text{mini},s}`$ | Exact covariance between reel wins and mini-games on set $s$ |
| **$\mu_{\text{tf},s}$** | $S_{\text{tf},s} / (C_{\text{fg},s} \cdot C_{\text{spin},s})$ | Normalized mean reel payout of a free-spin triggering spin on set $s$ |
| **$C_{XK,s}$** | $L_{\text{eff},s} \cdot p_s \cdot (\mu_{\text{tf},s} - \mu_s)$ | Exact covariance between reel wins and free spin award on set $s$ |
| **$C_{YK,s}$** | $-\mu_{\text{mini},s} E[K_s]$ | Covariance between mini-games and free spin award on set $s$ |
| **$\mu_{\text{spin},r}, D_{\text{spin},r}$** | $\mu_r + \mu_{\text{mini},r}, \quad D_r + D_{\text{mini},r} + 2 C_{XY,r}$ | Combined EV and Variance of 1 paid regular spin |
| **$\mu_{\text{fg}}, D_{\text{fg}}$** | *Variant A or Variant B (Section 5)* | Effective EV and Variance of 1 free spin |
| **$q$** | $E[K_r] / (1 - E[K_f])$ | Expected total free spins per paid spin |
| **$\text{Var}(N_{\text{fg}})$** | $\frac{\text{Var}(K_r)}{(1 - E[K_f])^2} + \frac{E[K_r] \text{Var}(K_f)}{(1 - E[K_f])^3}$ | Variance of total free spin series length |
| **$EV$** | $\mu_{\text{spin},r} + q \cdot \mu_{\text{fg}}$ | **Total Game Expected Value (RTP)** |
| **$DX$** | *See Section 7* | **Total Game Variance** |
| **$\sigma$** | $\sqrt{DX}$ | Standard Deviation ($\sigma$) |
