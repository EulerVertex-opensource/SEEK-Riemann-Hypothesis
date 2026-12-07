---
type: lemma
title: "Jet-size bound for an index at most r + e"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound, grh_has_log_bound_index_types, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [grh_jet_size, grh_g_prod, grh_parameters_2, grh_data_2, grh_big_omega, grh_has_log_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.jetSize_le_add"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "55-60"
  statement_hash: "dbf90362b9a8"
  proof_hash: "d61fe86e84e0"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Write $`g=g_0g_1`$ for the [product of the two level primes](../definitions/grh_g_prod.md) of $`D`$ and $`\Omega=\Omega_{\mathrm{arch}}(P,s)`$ for the [archimedean constant](../definitions/grh_big_omega.md) at the exponent $`s`$ of $`D`$. For $`j\in\mathbb N`$, the [jet size](../definitions/grh_jet_size.md) is

```math
\mathrm{jet}(j)=\log(j!)-j\log(\Omega/g).
```

For all $`\ell,r,e\in\mathbb N`$ with $`\ell\le r+e`$, one has

```math
\mathrm{jet}(\ell)\le \mathrm{jet}(r)+e\bigl(\log(r+e+1)-\log(\Omega/g)\bigr).
```

The factorials are taken in $`\mathbb N`$, and the logarithms, quotient, and jet-size arithmetic are over $`\mathbb R`$.

## Proof

Set $`A=\Omega/g`$, and write $`\xi=\log x`$ and $`B=\log b`$ for the first and weight logarithmic scales of $`D`$. For this admissible datum, the [period-factor bounds, part 3](grh_has_log_bound_index_types.md) give [logarithmic bounds](../definitions/grh_has_log_bound.md) on $`\Omega`$ with upper exponent $`0`$ and lower exponent $`-13\xi`$. The [scale bounds, part 15](grh_has_log_bound_scales.md) apply to the product $`g=g_0g_1`$ of its two primes and give upper exponent $`22B`$ and lower exponent $`20B`$.

By parts 7 and 8 of the [arithmetic rules for logarithmic bounds](grh_has_log_bound_rules.md), the lower bound on $`g`$ gives upper exponent $`-20B`$ for $`g^{-1}`$, and the two bounds on $`g`$ together give lower exponent $`-22B`$ for $`g^{-1}`$. Part 9 adds the corresponding exponents of $`\Omega`$ and $`g^{-1}`$, giving $`A`$ upper exponent $`-20B`$ and lower exponent $`-13\xi-22B`$. These two bounds on $`A`$ give $`A^{-1}`$ lower exponent $`20B`$ by part 8.

The datum has $`s=22(k+1)>0`$ for some $`k\in\mathbb N`$. Thus $`s\le32\xi`$ gives $`\xi>0`$, and the scale inequalities give $`B\ge10^6\log x_1\ge10^{12}\xi>0`$. Part 3 of the arithmetic rules gives $`1`$ upper exponent $`0`$. Since $`0<20B`$, the [weak comparison of logarithmic bounds](grh_le_of_has_log_bound.md) yields $`1\le A^{-1}`$. The lower bound on $`A`$ gives $`A>0`$, so taking logarithms gives $`0\le\log(A^{-1})=-\log A`$.

Monotonicity of the factorial gives $`\ell!\le(r+e)!`$. Splitting off the last $`e`$ factors gives

```math
(r+e)!=r!\prod_{k=1}^{e}(r+k)\le r!(r+e+1)^e,
```

since each factor $`r+k`$ is at most $`r+e+1`$. When $`e=0`$, the product is empty and equals $`1`$. The factorials and the base $`r+e+1`$ are positive, so taking real logarithms and expanding the product and power yields

```math
\log(\ell!)\le\log(r!)+e\log(r+e+1).
```

Viewing $`\ell\le r+e`$ as an inequality of reals and multiplying it by $`-\log A\ge0`$ gives $`-\ell\log A\le-r\log A-e\log A`$. Adding the two inequalities and substituting the definition of $`\mathrm{jet}`$ proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L55-L60)

```lean
/-- For natural numbers l ≤ r + e, the Stirling term st = `Data.jetSize` satisfies st(l) ≤ st(r)
+ e·(log(r + e + 1) − log(Ω/g)), with Ω = `Parameters.bigOmega` and g = g₀g₁. -/
lemma jetSize_le_add {l r e : ℕ} (h : l ≤ r + e) :
    D.jetSize l ≤ D.jetSize r + (.log (↑(r + e) + 1) - (P.bigOmega D.s / D.gProd).log) * e := by
  grw [jetSize, jetSize, factorial_le h, ← factorial_mul_ascFactorial,
    (ascFactorial_le_pow_add ..).trans (by grw [le_succ (_ + _)])]
  simp (disch := positivity) [log_mul]; rify at h
  nlinarith [(P.bigOmega D.s / D.gProd).log_inv ▸ log_nonneg D.le_of_hasLogBound]
```
