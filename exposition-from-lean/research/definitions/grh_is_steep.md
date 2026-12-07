---
type: definition
title: "Steepness of a Signed Harish–Chandra Parameter"
status: draft
depends_on: [grh_lowest_k_type]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSteep"
  module: "New.DiscreteSeries.TwoFactorSetup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/TwoFactorSetup.lean"
  lines: "24-29"
  statement_hash: "0c7afde8c205"
  proof_hash: "ef5adf57c796"
---

## Statement

Let $`n`$ be a finite set and let $`X`$ be a set. Fix a sign function $`\varepsilon\colon n\to\{1,-1\}`$, an integer-valued Harish–Chandra parameter $`l\colon n\to\mathbb Z`$ attached to $`\varepsilon`$, a real number $`B`$, a natural number $`M`$, and a bijection $`e\colon X\sqcup\{0,\ldots,M-1\}\to n`$, where $`\{0,\ldots,M-1\}`$ has its usual order. Write $`e_L(x)=e(x)`$ for $`x`$ in the first summand $`X`$ and $`e_R(i)=e(i)`$ for $`i`$ in the second summand $`\{0,\ldots,M-1\}`$.

For a relation $`r`$ on $`n`$ and $`a\in n`$, define the integer

```math
R_r(a)=\#\{b\in n:r(a,b)\text{ and }l(b)< l(a)\}-\#\{b\in n:r(a,b)\text{ and }l(a)< l(b)\}.
```

Let $`r_{\mathrm{all}}`$ hold for every pair, and let $`r_\varepsilon(a,b)`$ hold exactly when $`\varepsilon(a)=\varepsilon(b)`$. The integer-valued [lowest](grh_lowest_k_type.md) $`K`$-type $`\Lambda=\Lambda(l)`$ is given by

```math
\Lambda(a)=\left\lfloor\frac{l(a)+R_{r_{\mathrm{all}}}(a)}{2}\right\rfloor-R_{r_\varepsilon}(a).
```

We say that $`l`$ is steep for $`B`$ and $`e`$ if the following five conditions hold.

- $`\varepsilon(e_L(x))=1`$ for every $`x\in X`$.
- $`\varepsilon(e_R(i))=(-1)^i`$ for every $`i\in\{0,\ldots,M-1\}`$.
- $`\Lambda(e_L(x))=0`$ for every $`x\in X`$.
- $`\Lambda(e_R(j))<\Lambda(e_R(i))`$ for all $`i,j\in\{0,\ldots,M-1\}`$ with $`i< j`$.
- $`-3B\leq\Lambda(e_R(i))\leq-B`$ for every $`i\in\{0,\ldots,M-1\}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/TwoFactorSetup.lean#L24-L29)

```lean
/-- With indices numbered by X and 0 ≤ i < M: sign + and Λ = 0 on X; on the rest, signs (−1)^i
and Λ strictly decreasing within [−3B, −B]. -/
structure IsSteep where
  sign_inl x : ε (e (.inl x)) = 1
  sign_inr i : ε (e (.inr i)) = (-1) ^ i.1
  weight_eq_zero x : l.lowestKType (e (.inl x)) = 0
  weight_strictAnti : StrictAnti fun i ↦ l.lowestKType (e (.inr i))
  weight_mem i : (l.lowestKType (e (.inr i)) : ℝ) ∈ Icc (-3 * B) (-B)
```
