---
type: lemma
title: "Uniform bound for the normalized weighted sum at an exponential argument"
status: draft
source:
  kind: note
depends_on: [grh_lambda_class_nonneg_and_abs_le]
uses_definitions: [grh_lambda_sum, grh_lambda_class]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "abs_lambdaSum_exp_le"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "45-48"
  statement_hash: "c872034fcc55"
  proof_hash: "b79c01c98935"
---

## Statement

For every prime natural number $`d`$, every $`M\in\mathbb N`$, every $`r\in\mathbb N`$, and every $`v\in\mathbb R`$, let $`\lambda_{d,M}`$ denote the [quadratic-character-weighted von Mangoldt function in the residue class](../definitions/grh_lambda_class.md). Then the [normalized weighted sum](../definitions/grh_lambda_sum.md) $`S_{d,M,r}`$ satisfies
```math
\left|S_{d,M,r}(e^v)\right|
=
\left|\frac{\displaystyle\sum_{k=1}^{\lfloor e^v\rfloor}\frac{\lambda_{d,M}(k)}{k}\,k^r}{(e^v)^r}\right|
\le 2e^v.
```
The sum is over natural numbers $`k`$ with $`1\le k\le\lfloor e^v\rfloor`$, and is zero when this set is empty. All arithmetic inside the sum is real arithmetic. There is no positivity assumption on $`M`$ or $`r`$, and no sign restriction on $`v`$.

## Proof

Fix $`d,M,r,v`$ as stated, and put $`y=e^v>0`$ and $`N=\lfloor y\rfloor`$. Since $`y>0`$, $`N`$ is the ordinary floor, and $`0\le N\le y`$.

For each natural number $`k`$ with $`1\le k\le N`$, we have $`0< k\le y`$. The [nonnegativity and absolute bound for the residue-class von Mangoldt weight](grh_lambda_class_nonneg_and_abs_le.md) give $`|\lambda_{d,M}(k)|\le 2k`$. Also $`k^r\le y^r`$, by monotonicity of natural powers on nonnegative real numbers. Consequently,
```math
\left|\frac{\lambda_{d,M}(k)}{k}\,k^r\right|
=\frac{|\lambda_{d,M}(k)|}{k}\,k^r
\le 2k^r
\le 2y^r.
```
There are exactly $`N`$ natural numbers in the interval from $`1`$ to $`N`$, including when $`N=0`$. Applying the triangle inequality for finite sums and summing this bound yields
```math
\left|\sum_{k=1}^{N}\frac{\lambda_{d,M}(k)}{k}\,k^r\right|
\le\sum_{k=1}^{N}\left|\frac{\lambda_{d,M}(k)}{k}\,k^r\right|
\le 2Ny^r.
```
Since $`y^r>0`$, the definition of $`S_{d,M,r}`$ now gives
```math
|S_{d,M,r}(y)|
\le\frac{2Ny^r}{y^r}
=2N
\le 2y
=2e^v.
```
This also covers $`r=0`$, when $`y^r=1`$, and $`N=0`$, when the sum is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L45-L48)

```lean
lemma abs_lambdaSum_exp_le r v : |lambdaSum d M r (rexp v)| ≤ 2 * rexp v := by
  grw [lambdaSum, abs_div, abs_sum_le_sum_abs, sum_le_card_nsmul _ _ (2 * v.exp ^ r)] <;> simp
    +contextual [abs_div, le_floor_iff, exp_nonneg, mul_le_mul, div_le_of_le_mul₀, field,
    lambdaClass_nonneg_and_abs_le, pow_le_pow_left₀, floor_le]
```
