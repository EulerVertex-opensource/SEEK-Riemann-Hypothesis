---
type: lemma
title: "Square costs add under pointwise multiplication"
status: draft
source:
  kind: note
depends_on: [grh_height_le_mono, grh_height_le_mul]
uses_definitions: [grh_costs_squares, grh_m_fold_twist, grh_data_x_2, grh_is_fit_family, grh_height_le, grh_prime_padic_iso]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.CostsSquares.mul"
  module: "New.Exchange.CostOfSquares"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CostOfSquares.lean"
  lines: "22-24"
  statement_hash: "c3849030c384"
  proof_hash: "d96ffdf151d1"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an admissible data record for $`P`$. Let $`n,n',N\in\mathbb N`$ and let $`c,c'\colon\mathrm{Twist}^{(m)}\to\mathbb C`$ be functions on the set of $`m`$-fold [twists](../definitions/grh_m_fold_twist.md) of $`D`$. If $`c`$ [costs](../definitions/grh_costs_squares.md) $`n`$ squares, $`c'`$ costs $`n'`$ squares, and $`n+n'\le N`$, then the pointwise product $`cc'`$ costs $`N`$ squares.

Here $`t=5r`$ for the row rank $`r`$ of $`D`$, $`x=\exp(\log x)`$ is the [scale](../definitions/grh_data_x_2.md) $`x`$ of $`D`$, and $`1`$ denotes the trivial $`m`$-fold twist. A function $`f`$ costs $`k`$ squares if for every family $`\theta\colon\mathcal I\to\mathrm{Twist}^{(m)}`$ that is a [fit family](../definitions/grh_is_fit_family.md), the complex-valued family
```math
\iota\longmapsto \left|\frac{f(\theta(\iota))}{f(1)}\right|^{-2}
```
has [height at most](../definitions/grh_height_le.md) $`2ktx^{999}`$. The indices $`\iota\in\mathcal I`$ are [pairs](../definitions/grh_prime_padic_iso.md) consisting of a prime $`\ell`$ and a field isomorphism $`\mathbb C\simeq\overline{\mathbb Q_\ell}`$. Division by zero is defined to be zero, and the inverse of a zero squared modulus is zero.

## Proof

Fix a fit family $`\theta`$ and write $`A=2tx^{999}`$. For each index $`\iota`$ put $`y_f(\iota)=|f(\theta(\iota))/f(1)|^{-2}`$ with the conventions above. The two cost hypotheses give height bounds $`nA`$ for $`y_c`$ and $`n'A`$ for $`y_{c'}`$. By the [subadditivity of height under pointwise multiplication](grh_height_le_mul.md), the pointwise product $`y_cy_{c'}`$ has height at most $`nA+n'A`$.

For every $`\iota`$, pointwise multiplication gives
```math
\frac{(cc')(\theta(\iota))}{(cc')(1)}
=\frac{c(\theta(\iota))}{c(1)}\,\frac{c'(\theta(\iota))}{c'(1)}.
```
Indeed, field inversion preserves products with the convention $`0^{-1}=0`$, so this equality holds even when one or both factors of the denominator vanish. The complex modulus is multiplicative, squaring preserves products, and inversion of the squared modulus again preserves products, including at zero. Thus $`y_{cc'}(\iota)=y_c(\iota)y_{c'}(\iota)`$, with the real inverse squared moduli viewed in $`\mathbb C`$.

Since $`t`$ is a natural number and $`x>0`$, we have $`A\ge0`$. After casting the inequality $`n+n'\le N`$ to $`\mathbb R`$ and multiplying by $`A`$, we obtain $`nA+n'A=(n+n')A\le NA`$. The pointwise identity gives equality of the norms of $`y_{cc'}(\iota)`$ and $`(y_cy_{c'})(\iota)`$ after applying the field isomorphism in $`\iota`$. This supplies the pointwise norm comparison in [the monotonicity of the height bound](grh_height_le_mono.md), which gives height at most $`NA`$ for $`y_{cc'}`$. Since the fit family was arbitrary, $`cc'`$ costs $`N`$ squares.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CostOfSquares.lean#L22-L24)

```lean
/-- Costs add in products: if the functions c, c′ on twists cost n and n′ squares in the sense
of `Data.CostsSquares`, and n + n′ ≤ N, then the pointwise product c·c′ costs N squares. -/
lemma CostsSquares.mul (h : D.CostsSquares n c) (h' : D.CostsSquares n' c') (e : n + n' ≤ N) :
  D.CostsSquares N (c * c')
  | θ, o => ((h θ o).mul (h' θ o)).mono (by grw [← e]; grind) (by simp [field])
```
