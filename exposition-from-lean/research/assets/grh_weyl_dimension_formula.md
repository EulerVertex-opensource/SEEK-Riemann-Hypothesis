---
type: lemma
title: "Weyl’s Dimension Formula for the Lowest K-Type of the Compact Unitary Group"
status: draft
source:
  kind: note
depends_on: [grh_weyl_character_k_type_char, grh_weyl_denominator, grh_two_mul_lowest_k_type, grh_gap_is_k_dominant_lowest_k_type]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_lowest_k_type, grh_weyl_dimension_poly, grh_lower_count, grh_k_type_char, grh_weight_minors, grh_haar_k, grh_k_type_norm_sq]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "weyl_dimension_formula"
  module: "Lib.DiscreteSeries.Character.SectorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/SectorBound.lean"
  lines: "115-132"
  statement_hash: "fbf45d9e412b"
  proof_hash: "20d89d4636ce"
---

## Statement

Let $`I`$ be a finite index set of cardinality $`N`$, let $`l\colon I\to\mathbb Z`$ be a weight with all signs equal to $`+1`$, and let $`h\in\mathbb R`$. Assume $`l`$ is injective and $`l_i+N-1`$ is even for every $`i\in I`$. These are the conditions for $`l`$ to [have gap](../definitions/grh_hc_param_has_gap.md) $`h`$ apart from the gap condition, which bounds only pairs of opposite signs and so imposes no further condition here. Put $`\lambda_i=l_i/2`$, $`r_i=\#\{j\in I:l_j< l_i\}`$, $`\rho_i=r_i-(N-1)/2`$, and $`\Lambda_i=\lambda_i-\rho_i`$. Thus $`\Lambda`$ is the integral weight given by the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$.

Let $`dk`$ be Haar probability measure on $`\mathrm U(I)`$, the group of unitary matrices indexed by $`I`$. For $`S\subseteq I`$, write $`k[S,S]`$ for the principal submatrix on $`S`$, with empty determinant $`1`$. The [weight-minor function](../definitions/grh_weight_minors.md) $`m_\Lambda`$ is the product over $`t\in\mathbb Z`$ of $`\det k[S_t,S_t]`$, where $`S_t=\{i\in I:\Lambda_i\ge t\}`$, with each factor for $`t\le0`$ divided by $`\det k`$. All but finitely many factors are $`1`$. Then

```math
\left(\int_{\mathrm U(I)} |m_\Lambda(k)|^2\,dk\right)^{-1}
=\frac{\displaystyle\prod_{i\in I}\prod_{\substack{j\in I\\\lambda_j<\lambda_i}}(\lambda_i-\lambda_j)}{\displaystyle\prod_{a=0}^{N-1} a!}.
```

The reciprocal uses the convention $`0^{-1}=0`$. All products with empty index sets are $`1`$, including when $`I`$ is empty.

## Proof

Throughout, $`\varepsilon\equiv1`$ is the constant sign family on $`I`$. We write $`c=\int_{\mathrm U(I)}|m_\Lambda(k)|^2\,dk\in\mathbb R`$, $`s_i=\#\{j\in I:l_i< l_j\}`$, and $`P=\{(a,b)\in I\times I:l_b< l_a\}`$, $`M=\#P`$. For a point $`y\in\mathbb C^I`$, put

```math
D(y)=\prod_{(a,b)\in P}(y_a-y_b).
```

Since $`\lambda=l/2`$, the conditions $`\lambda_b<\lambda_a`$ and $`l_b< l_a`$ are equivalent. So the numerator on the right of the statement is $`\prod_{(a,b)\in P}(\lambda_a-\lambda_b)`$.

**Step 1 (setup).** *Claim 1: $`r_i+s_i=N-1`$ for every $`i`$.* By injectivity, every $`j\ne i`$ satisfies exactly one of $`l_j< l_i`$ and $`l_i< l_j`$, while $`j=i`$ satisfies neither.

Because all signs are equal, the gap condition of the definition [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$, which concerns pairs with $`\varepsilon(i)\ne\varepsilon(j)`$, is vacuous. With injectivity and parity, $`l`$ therefore has gap $`h`$ as a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon\equiv1`$. Let $`\Lambda'`$ be its [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type. By [twice the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type, $`2\Lambda'_i=l_i+2\rho_{\ne}(i)-2\rho_{=}(i)`$. Here $`2\rho_{\ne}(i)=0`$ because no index has a different sign. Also $`2\rho_{=}(i)=r_i-s_i=2r_i-(N-1)`$ by Claim 1. Hence

```math
\Lambda'_i=\frac{l_i-2r_i+N-1}{2}=\lambda_i-\Bigl(r_i-\frac{N-1}{2}\Bigr)=\Lambda_i .
```

So $`\Lambda=\Lambda'`$, and in particular $`\Lambda`$ is integer-valued. By [the K-dominance of the lowest](grh_gap_is_k_dominant_lowest_k_type.md) $`K`$-type, $`\Lambda_b\le\Lambda_a`$ whenever $`l_b< l_a`$ (the sign condition $`\varepsilon(a)=\varepsilon(b)`$ holds automatically). Define $`\mu_a=\Lambda_a+r_a\in\mathbb Z`$. Then

```math
\mu_a=\lambda_a+\frac{N-1}{2},\qquad \mu_a-\mu_b=\lambda_a-\lambda_b\quad(a,b\in I).
```

For $`\varepsilon\equiv1`$ the sign matrix is the identity, so $`K_\varepsilon=U(\mathbf 1)\cap U(\mathbf 1)=\mathrm U(I)`$. The relation "equal signs" always holds, so the [lower count](../definitions/grh_lower_count.md) for that relation is $`\delta_a=\#\{b:l_b< l_a\}=r_a`$, and the subgroup $`\{w:\varepsilon\circ w=\varepsilon\}`$ is all of $`\mathrm{Sym}(I)`$. The [Haar probability measure](../definitions/grh_haar_k.md) on $`K_\varepsilon`$ is $`dk`$, so the [squared](../definitions/grh_k_type_norm_sq.md) $`K`$-type norm $`c_\Lambda`$ equals $`c`$. Let $`\chi_\Lambda`$ be the [normalized](../definitions/grh_k_type_char.md) $`K`$-type character, $`\chi_\Lambda(g)=c^{-1}\int m_\Lambda(k^{-1}gk)\,dk`$, with division by $`0`$ giving $`0`$. It is a continuous function on $`\mathrm U(I)`$.

**Step 2 (principal specialization).** For $`t\in\mathbb R`$ and $`a\in I`$ put $`x_a(t)=e^{2\pi i t r_a}`$ and $`z_a(t)=e^{2\pi i t\mu_a}`$. Both $`x(t)`$ and $`z(t)`$ lie in $`\mathbb T^I`$. The hypotheses of [the Weyl character formula for the compact diagonal torus](grh_weyl_character_k_type_char.md), with $`\nu=\Lambda`$, hold by Step 1: $`l`$ is injective, and $`\Lambda_b\le\Lambda_a`$ whenever $`\varepsilon_b=\varepsilon_a`$ and $`l_b< l_a`$. Its identity at $`x=x(t)`$ reads

```math
D(x(t))\,\chi_\Lambda(\mathrm{diag}x(t))=\sum_{w\in\mathrm{Sym}(I)}\mathrm{sgn}(w)\prod_{a\in I}x_a(t)^{\mu_{w(a)}}.
```

*Claim 2: the right-hand side equals $`D(z(t))`$.* For each $`w`$, substitute $`a=w^{-1}(b)`$:

```math
\prod_{a}x_a(t)^{\mu_{w(a)}}=\prod_a e^{2\pi i t\,r_a\mu_{w(a)}}=\prod_b e^{2\pi i t\,\mu_b r_{w^{-1}(b)}}=\prod_b z_b(t)^{r_{w^{-1}(b)}}.
```

Since $`\mathrm{sgn}(w^{-1})=\mathrm{sgn}(w)`$ and $`w\mapsto w^{-1}`$ is a bijection of $`\mathrm{Sym}(I)`$, the right-hand side equals $`\sum_{v}\mathrm{sgn}(v)\prod_bz_b(t)^{r_{v(b)}}`$. By [the Weyl denominator formula](grh_weyl_denominator.md) for $`\varepsilon\equiv1`$ (where $`\delta=r`$ and the sum runs over all of $`\mathrm{Sym}(I)`$), this Laurent-polynomial identity, evaluated at the point $`z(t)`$ with all coordinates nonzero, is exactly $`D(z(t))`$. Hence for every $`t\in\mathbb R`$,

```math
D(x(t))\,\chi_\Lambda(\mathrm{diag}x(t))=D(z(t)).
```

**Step 3 (the limit $`t\to0`$).** *Claim 3: for real $`\alpha,\beta`$, $`\bigl(e^{2\pi it\alpha}-e^{2\pi it\beta}\bigr)/t\to2\pi i(\alpha-\beta)`$ as $`t\to0`$, $`t\ne0`$.* The function $`t\mapsto e^{2\pi it\alpha}-e^{2\pi it\beta}`$ vanishes at $`0`$ and has derivative $`2\pi i(\alpha-\beta)`$ there, and the quotient is its difference quotient at $`0`$.

Divide the identity of Step 2 by $`t^M`$ for $`t\ne0`$, distributing one factor $`t^{-1}`$ to each of the $`M`$ factors of $`D`$:

```math
\Bigl(\prod_{(a,b)\in P}\frac{x_a(t)-x_b(t)}{t}\Bigr)\chi_\Lambda(\mathrm{diag}x(t))=\prod_{(a,b)\in P}\frac{z_a(t)-z_b(t)}{t}.
```

As $`t\to0`$ with $`t\ne0`$, Claim 3 and the continuity of finite products show the following. The first product tends to $`\prod_P2\pi i(r_a-r_b)`$, and the right side tends to $`\prod_P2\pi i(\mu_a-\mu_b)`$. The map $`t\mapsto\mathrm{diag}x(t)\in\mathrm U(I)`$ is continuous with value the identity matrix $`1`$ at $`t=0`$, and $`\chi_\Lambda`$ is continuous, so $`\chi_\Lambda(\mathrm{diag}x(t))\to\chi_\Lambda(1)`$. The left side therefore tends to $`(2\pi i)^M\prod_P(r_a-r_b)\,\chi_\Lambda(1)`$. The point $`0`$ is a limit point of $`\mathbb R\setminus\{0\}`$, so limits in $`\mathbb C`$ are unique, and

```math
(2\pi i)^M\prod_{(a,b)\in P}(r_a-r_b)\;\chi_\Lambda(1)=(2\pi i)^M\prod_{(a,b)\in P}(\mu_a-\mu_b).
```

**Step 4 (value at the identity).** *Claim 4: $`m_\Lambda(1)=1`$.* Every principal submatrix of the identity matrix is an identity matrix, with determinant $`1`$ (also when empty), and $`\det1=1`$. So every factor of the [weight-minor function](../definitions/grh_weight_minors.md) equals $`1`$, and the product is $`1`$. Since $`dk`$ has total mass one,

```math
\chi_\Lambda(1)=\frac{\int_{\mathrm U(I)}m_\Lambda(k^{-1}k)\,dk}{c}=\frac{m_\Lambda(1)}{c}=c^{-1},
```

where both sides are $`0`$ if $`c=0`$, matching the convention $`0^{-1}=0`$ of the statement.

**Step 5 (counting and conclusion).** *Claim 5: $`\prod_{(a,b)\in P}(r_a-r_b)=\prod_{p=0}^{N-1}p!`$.* Since $`l`$ is injective and $`I`$ is finite, list $`I=\{i_0,\dots,i_{N-1}\}`$ with $`l_{i_0}< l_{i_1}<\dots< l_{i_{N-1}}`$ (sort the $`N`$ distinct values). Then $`r_{i_p}=p`$, and $`(i_p,i_q)\in P`$ exactly when $`q< p`$. So the product is $`\prod_{p=0}^{N-1}\prod_{q=0}^{p-1}(p-q)=\prod_{p=0}^{N-1}p!`$.

In particular this product is a positive integer. Combine Steps 3 and 4 with $`\mu_a-\mu_b=\lambda_a-\lambda_b`$ (Step 1), and cancel the nonzero factor $`(2\pi i)^M`$:

```math
c^{-1}\prod_{p=0}^{N-1}p!=\prod_{(a,b)\in P}(\lambda_a-\lambda_b).
```

Both sides are real. Dividing by the positive number $`\prod_{p< N}p!`$ gives

```math
\left(\int_{\mathrm U(I)}|m_\Lambda(k)|^2\,dk\right)^{-1}=c^{-1}=\frac{\displaystyle\prod_{i\in I}\prod_{\substack{j\in I\\\lambda_j<\lambda_i}}(\lambda_i-\lambda_j)}{\displaystyle\prod_{a=0}^{N-1}a!}.
```

For $`I=\varnothing`$ every product above is empty and the argument goes through unchanged. $`\qquad\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/SectorBound.lean#L115-L132)

```lean
/-- Weyl's dimension formula for U(n): for a parameter l = 2λ and Λ = λ−ρ, (∏_{i<n} i!) /
∫_{U(n)} |m_Λ(k)|² dk = ∏_{λ_j<λ_i} (λ_i−λ_j), for Haar measure of mass one. -/
lemma weyl_dimension_formula {n} [Fintype n] {l : @HCParam n 1} {h} (hg : l.HasGap h) :
  l.lowestKType.kTypeNormSq⁻¹ = weylDimensionPoly l := by
  have L (a : HCParam 1) := tendsto_finsetProd ⊤ fun i _ ↦ tendsto_finsetProd {j | l j < l i} fun j
    _ ↦ ((hasDerivAt_fourier 1 (a i) 0).sub (hasDerivAt_fourier 1 (a j) 0)).tendsto_slope_zero
  have E (t : ℝ) := ((weyl_character_kTypeChar hg.1 hg.isKDominant_lowestKType).2 (@toCircle 1 t ^
    l.lowerCount Eq ·)).trans (by rw [torusEval_alternant, ← det_transpose]; simp [weyl_denominator
    hg.1, torusEval_alternant, transpose, zpow_comm] :
    _ = Orbital.torusEval (@toCircle 1 t ^ (l.lowestKType + l.lowerCount Eq) ·) (l.rootProd Eq))
  simp [rootProd, Orbital.torusEval, toCircle_zsmul, ← mul_sub] at E L
  obtain ⟨t, k, e, he⟩ := tendsto_nhds_unique (((L _).mul (by fun_prop : ContinuousWithinAt ..)
    ).congr ((mul_assoc ..).trans <| congrArg _ <| E ·)) (L _), fun a ↦ congr(($(two_mul_lowestKType
    hg a) : ℂ) + $(card_lt_add_card_gt_add_one hg.1 a)), exists_equiv_fin_lt_iff hg.1
  simp [kTypeChar, diagTorus, prod_eq_zero_iff, mul_assoc, lowerCount, twoRho] at t k
  rw [weylDimensionPoly, eq_div_iff (by positivity), ← ofReal_inj, mul_comm]; push_cast
  convert t <;> try grind
  simp_rw [← map_univ_equiv e, filter_map, prod_map, prod_range, ← descFactorial_self,
    descFactorial_eq_prod_range, ← prod_range_natCast_sub]
  simp [he, filter_gt_eq_Iio, ← Iio_eq_range, ← Fin.map_valEmbedding_Iio]
```
