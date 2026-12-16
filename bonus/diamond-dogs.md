# Diamond Dogs bonus

Here is the exact derivation and calculation for the **Diamond Dogs** bonus round with prize array $\text{src} = \{10, 20, 20, 40, 40, 80, 120, 120, 450\}$ ($n = 9$ non-zero elements and $m = 3$ zeros), using indicator random variables.

---

## 1. Inclusion Probabilities in the Winning Prefix

Let $I_i \in \{0, 1\}$ be the indicator that the $i$-th element of $\text{src}$ is included in the continuous prefix of non-zero elements at the start of `res` (before the first zero). The total bonus win is:

$$X = \sum_{i=1}^{9} x_i I_i$$

### Single-element inclusion probability ($p_1 = P(I_i = 1)$)

For any fixed element $x_i$, there are two disjoint cases:

1. **It is selected for the 1st position** (probability $\frac{1}{9}$) — it is always included (probability $1$).
2. **It is placed in the remaining 11 slots** together with the 3 zeros (probability $\frac{8}{9}$) — to appear before the first zero, it must come first among the 4 items (itself plus the 3 zeros), which happens with probability $\frac{1}{4}$.

$$p_1 = \frac{1}{9} \cdot 1 + \frac{8}{9} \cdot \frac{1}{4} = \frac{1}{9} + \frac{2}{9} = \mathbf{\frac{1}{3}}$$

### Pairwise joint inclusion probability ($p_2 = P(I_i = 1, I_j = 1)$ for $i \neq j$)

For any pair of distinct positions $i \neq j$ in $\text{src}$:

1. **One of the two elements is chosen 1st** (probability $\frac{2}{9}$) — the other lands in the remaining 11 slots and must appear before all 3 zeros (probability $\frac{1}{4}$).
2. **Neither is chosen 1st** (probability $\frac{7}{9}$) — both land in the remaining 11 slots and must both appear before all 3 zeros (out of $\binom{5}{2} = 10$ relative orderings of 2 items and 3 zeros, only 1 puts both items ahead of all zeros, giving probability $\frac{1}{10}$).

$$p_2 = \frac{2}{9} \cdot \frac{1}{4} + \frac{7}{9} \cdot \frac{1}{10} = \frac{1}{18} + \frac{7}{90} = \frac{12}{90} = \mathbf{\frac{2}{15}}$$

---

## 2. Precomputed Sums over `src`

* Sum of all 9 prizes:

$$S_1 = \sum_{i=1}^{9} x_i = 10 + 20 + 20 + 40 + 40 + 80 + 120 + 120 + 450 = \mathbf{900}$$

* Sum of squared prizes:

$$S_2 = \sum_{i=1}^{9} x_i^2 = 100 + 400 + 400 + 1\,600 + 1\,600 + 6\,400 + 14\,400 + 14\,400 + 202\,500 = \mathbf{241\,800}$$

* Sum of cross-products ($i \neq j$):

$$\sum_{i \neq j} x_i x_j = S_1^2 - S_2 = 900^2 - 241\,800 = 810\,000 - 241\,800 = \mathbf{568\,200}$$

---

## 3. Expected Value $E[X]$

By linearity of expectation:

$$E[X] = \sum_{i=1}^{9} x_i E[I_i] = p_1 \cdot S_1 = \frac{1}{3} \cdot 900 = \mathbf{300}$$

---

## 4. Variance $\text{Var}(X)$ and Standard Deviation $\sigma$

First, compute the second raw moment $E[X^2]$:

$$E[X^2] = E\left[\left(\sum_{i=1}^{9} x_i I_i\right)^2\right] = p_1 \sum_{i=1}^{9} x_i^2 + p_2 \sum_{i \neq j} x_i x_j$$

$$E[X^2] = \frac{1}{3} \cdot 241\,800 + \frac{2}{15} \cdot 568\,200 = 80\,600 + 75\,760 = \mathbf{156\,360}$$

Now compute the variance:

$$\text{Var}(X) = E[X^2] - (E[X])^2 = 156\,360 - 300^2 = 156\,360 - 90\,000 = \mathbf{66\,360}$$

Standard deviation of the bonus payout:

$$\sigma = \sqrt{66\,360} \approx \mathbf{257.6043}$$

---

## Summary Table

| Metric | Value |
| --- | --- |
| **Expected Value $E[X]$** | **300** |
| **Second Raw Moment $E[X^2]$** | **156,360** |
| **Variance $\text{Var}(X)$** | **66,360** |
| **Standard Deviation $\sigma$** | **257.6043** |
| **Min / Max Payout** | **10 / 900** |
