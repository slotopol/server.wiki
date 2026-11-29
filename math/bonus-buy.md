
# Mathematical Model: Bonus Buy (Feature Buy) Pricing & Variance

This document defines the closed-form equations for calculating the minimum bet multiplier cost ($C_{\text{buy}}$), effective Return to Player ($RTP_{\text{buy}}$), and round variance ($DX_{\text{buy}}$) for a **Bonus Buy** feature that triggers a recursive free spin session.

---

## 1. Fundamental RTP Parity Condition

Let $C_{\text{buy}}$ denote the purchase price expressed as a multiple of the base bet ($\times\text{Bet}$), and $E[W_{\text{buy}}]$ denote the total expected payout (in base bets) awarded by the purchased feature round.

To maintain mathematical parity with the base game's target Return to Player ($EV$):

$$RTP_{\text{buy}} = \frac{E[W_{\text{buy}}]}{C_{\text{buy}}} \le EV$$

Solving for the minimum break-even purchase price yields:

$$C_{\text{buy, min}} = \frac{E[W_{\text{buy}}]}{EV}$$

In industry practice, providers evaluate $E[W_{\text{buy}}]$ using one of two trigger-generation methodologies.

---

## 2. Approach 1: Minimum Guaranteed Trigger ($L_{\min}$)

In the standard industry implementation, purchasing the bonus forces a minimum qualifying scatter trigger (typically 3 scatters awarding $L_3$ initial free spins) while suppressing concurrent line wins on the triggering spin.

### A. Expected Total Recursive Free Spins

Given a deterministic initial award of $L_3$ spins, the expected total number of free spins played in the recursive series is:

$$E[N_{fg} \mid L_3] = \frac{L_3}{1 - E[K_f]}$$

*(Note: For a single-reel set model, $E[K_f] = E[K] = \frac{C_{fs}}{N}$; for a dual-reel set model, $E[K_f] = \frac{C_{fs,f}}{N_f}$.)*

### B. Expected Series Payout

Let $\mu_{fg}$ and $D_{fg}$ be the effective single-spin expected value and variance during free spins (incorporating multiplier $m$ and any mini-games per Variant A or Variant B). The expected payout accumulated across all free spins in the series is:

$$E[W_{\text{series}} \mid L_3] = \frac{L_3}{1 - E[K_f]} \cdot \mu_{fg}$$

### C. Direct Trigger Spin Payout ($W_{\text{trig}, 3}$)

* If 3 scatters award a direct scatter payout $P_{\text{scat}, 3}$ on the paytable, then $W_{\text{trig}, 3} = P_{\text{scat}, 3}$.
* If scatters do not pay independently, then $W_{\text{trig}, 3} = 0$.

### D. Minimum Purchase Price ($C_{\text{buy, min}}$)

$$C_{\text{buy, min}} = \frac{W_{\text{trig}, 3} + \frac{L_3}{1 - E[K_f]} \cdot \mu_{fg}}{EV}$$

---

## 3. Approach 2: Natural / Fair Trigger Distribution

In games featuring progressive initial awards (e.g., $L_3, L_4, L_5$ free spins for 3, 4, or 5 scatters), the Bonus Buy RNG may sample a triggering spin directly from the base reel set's actual triggering combinations ($n \in \text{trigger}_r$) proportional to their combinatorial weights. Under this regime, the player receives the full natural distribution of initial spin lengths as well as concurrent scatter and line wins on the triggering spin.

### A. Conditional Initial Free Spin Length ($\bar{L}_r$)

Using the accumulated base reel counters ($C_{fg,r}$ and $C_{fs,r}$):

$$\bar{L}_r = E[K_r \mid \text{trigger}] = \frac{C_{fs,r}}{C_{fg,r}}$$

### B. Conditional Trigger Spin Payout ($\bar{X}_{\text{trig}}$)

Let $S_{\text{trig}, r} = \sum_{n \in \text{trigger}_r} x_{n,r}$ be the sum of base reel payouts across all triggering combinations:

$$\bar{X}_{\text{trig}} = \frac{S_{\text{trig}, r}}{C_{fg,r}}$$

*(Note: If $S_{\text{trig}, r}$ is not tracked separately and initial spin awards are constant across all triggers such that $L_3 = L_4 = L_5 = L_r$, this value is recovered exactly from $S_{tf,r}$ via $\bar{X}_{\text{trig}} = \frac{S_{tf,r}}{C_{fs,r}}$.)*

### C. Expected Total Feature Payout ($E[W_{\text{buy}}]$)

$$E[W_{\text{buy}}] = \bar{X}_{\text{trig}} + \frac{\bar{L}_r}{1 - E[K_f]} \cdot \mu_{fg}$$

### D. Minimum Purchase Price ($C_{\text{buy, fair}}$)

$$C_{\text{buy, fair}} = \frac{\bar{X}_{\text{trig}} + \frac{C_{fs,r}}{C_{fg,r}(1 - E[K_f])} \cdot \mu_{fg}}{EV}$$

---

## 4. Feature-Level Variance ($DX_{\text{buy}}$) & Industry Adjustments

### A. Variance of a Purchased Bonus Round ($DX_{\text{buy}}$)

Because base game dead spins are eliminated, the single-round variance of a purchased bonus feature (under Approach 1 with fixed initial length $L_3$ and deterministic trigger payout $W_{\text{trig},3}$) is:

$$DX_{\text{buy}} = \left(\frac{L_3}{1 - E[K_f]}\right) D_{fg} + \left(\frac{L_3 \cdot \text{Var}(K_f)}{(1 - E[K_f])^3}\right) \mu_{fg}^2 + 2 \cdot \frac{L_3 \cdot \mu_{fg}}{(1 - E[K_f])^2} \cdot C_{\text{spin},K,f}$$

where $C_{\text{spin},K,f}$ is the effective single-spin re-trigger covariance on the free spin reels.

### B. Commercial Pricing Grid & Regulatory Compliance

1. **Standard Price Rounding:** Commercial UI pricing typically rounds $C_{\text{buy, min}}$ to standard market increments ($50\times, 75\times, 80\times, 100\times, 120\times, 150\times, 200\times$).
2. **Effective Buy RTP:** Once a commercial price $C_{\text{buy}}$ is selected, the certified Bonus Buy RTP is reported as:

$$RTP_{\text{buy}} = \frac{E[W_{\text{buy}}]}{C_{\text{buy}}}$$

Providers typically target $RTP_{\text{buy}} \in [EV - 0.5\%, \; EV + 0.5\%]$ while ensuring compliance with jurisdictional RTP ceilings (e.g., MGA, UKGC, GLI).

---

## Summary Table of Bonus Buy Parameters

| Variable | Formula | Description |
| --- | --- | --- |
| **$E[N_{fg} \mid L_3]$** | $\frac{L_3}{1 - E[K_f]}$ | Expected total free spins for a minimum 3-scatter trigger |
| **$C_{\text{buy, min}}$** | $\frac{W_{\text{trig}, 3} + E[N_{fg} \mid L_3] \cdot \mu_{fg}}{EV}$ | Minimum purchase price under **Approach 1** (Fixed $L_3$) |
| **$\bar{L}_r$** | $C_{fs,r} / C_{fg,r}$ | Conditional mean initial free spins under **Approach 2** |
| **$\bar{X}_{\text{trig}}$** | $S_{\text{trig}, r} / C_{fg,r}$ | Conditional mean payout of the triggering spin |
| **$C_{\text{buy, fair}}$** | $\frac{\bar{X}_{\text{trig}} + \frac{\bar{L}_r}{1 - E[K_f]} \cdot \mu_{fg}}{EV}$ | Minimum purchase price under **Approach 2** (Natural Trigger) |
| **$RTP_{\text{buy}}$** | $E[W_{\text{buy}}] / C_{\text{buy}}$ | Actual certified RTP at chosen commercial price $C_{\text{buy}}$ |
| **$DX_{\text{buy}}$** | *See Section 4.A* | Round variance of a single purchased bonus feature |
