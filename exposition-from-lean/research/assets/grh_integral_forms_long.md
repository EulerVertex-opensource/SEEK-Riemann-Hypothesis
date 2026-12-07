---
type: lemma
title: "Integral forms are long: a lower bound for the covolume of an almost spanning family of rows of small index"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_fit_family, grh_volume_iota_eq_prod_lift_volume, grh_height_le_volume_rows, grh_height_le_volume_ratio_sq, grh_le_of_has_log_bound, grh_height_le_pow_2, grh_height_le_mul, grh_height_le_mono, grh_is_algebraic_of_padic, grh_exists_ring_equiv_extend_2, lib_product_formula, grh_card_infinite_place_e, grh_card_place_class_eq]
uses_definitions: [grh_row_dim, grh_main_height, grh_budget, grh_data_b, grh_data_2, grh_dir_cost, grh_data_rows, grh_index_le, grh_covolume_sq, grh_data_theta, grh_m_fold_twist, grh_data_u1d537, grh_height_le, grh_is_fit_family, grh_prime_padic_iso, grh_complex_to_cp, grh_parameters_c, grh_data_x_2, grh_data_a, grh_data_f, grh_data_e, grh_data_twist, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.integral_forms_long"
  module: "New.Endgame.LongForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/LongForms.lean"
  lines: "63-71"
  statement_hash: "fa9d0ec123b8"
  proof_hash: "88164302b329"
---

## Statement

Let $`P`$ be a parameter set and $`D`$ an admissible datum for $`P`$. Write $`\mathcal D=\dim_{\mathbb C}\mathcal R_D`$ (a natural number, viewed as real in the bounds), $`b=e^{\log b_D}`$ with $`\log b_D`$ the stored logarithm of $`b`$, $`L=\log b_D\cdot f\,a\,(\log b_D)^3`$, and $`h_{\rm main}=m\,k\,\mathrm{cost}_{\mathrm{dir}}`$.

Let $`n\in\mathbb N`$ and $`y:\{i\in\mathbb N\mid i<n\}\to \mathcal R_D`$. Let $`\delta,V\in\mathbb R`$. Assume:

1. $`y`$ is $`\mathbb C`$-linearly independent.
2. $`(1-4/b^2)\,\mathcal D\le n`$.
3. The family of rows $`y`$ has integrality index at most $`\delta`$.
4. For every $`\sigma`$ (every $`\sigma\in\mathrm{Aut}\,\mathbb C`$), $`\mathrm{covol}_{\mathrm{sq}}(\Theta_1\circ y)(\sigma)\le e^{V}`$. Here $`\Theta_1=\Theta_{D,1}`$ is the untwisted lift map.

Then

```math
\mathcal D\,\bigl(h_{\rm main}-3L\bigr)\;\le\;V+2\delta .
```

## Proof

Use the parameter record $`P`$ underlying $`D`$ ([Definition A.363](../definitions/grh_parameters_2.md)), and write $`m=m_D`$ for the number of lifts. The complex automorphisms here are field automorphisms, equivalently ring automorphisms.

Write $`L_B=\log b_D`$, $`L_X=\log x^{(D)}`$, $`x=\exp(L_X)`$, and $`\beta=faL_B^3=\mathrm{budget}(D)`$ ([Definition A.362](../definitions/grh_budget.md)). Thus $`L=L_B\beta`$, and $`h_{\rm main}=mk\,\mathrm{cost}_{\rm dir}(D)`$ is the main term in the reciprocal-square estimate ([Definition A.707](../definitions/grh_main_height.md)).
The index sets $`\mathcal I_{\mathrm{padic}}`$ and $`\mathcal I`$ both consist of pairs $`\iota=(\ell,\iota_2)`$ with $`\ell`$ prime and $`\iota_2\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$ a field isomorphism. Field and ring isomorphisms agree here (Definition 5.1 of the paper). The two height predicates have the same witnesses and inequalities on this set, including the same eventual prime-sum bound ([Definitions A.475](../definitions/grh_height_le.md) and 5.11 of the paper).

**Step 1. Fit family and nonzero determinants.** Choose $`\theta\colon\mathcal I_{\mathrm{padic}}\to\mathrm{Twist}^{(m)}`$ by [Lemma A.564](grh_exists_is_fit_family.md). Its three conditions are those of a fit family in [Definition A.563](../definitions/grh_is_fit_family.md). The trivial twist $`1`$ has trivial characters and empty support, so the $`m`$-fold power condition holds vacuously ([Definitions A.308](../definitions/grh_data_twist.md) and 5.7 of the paper). For each twist $`\vartheta`$, let $`\mathfrak z_\vartheta`$ be the square of the norm determinant of $`\Theta_{D,\vartheta}`$, viewed in $`\mathbb C`$. Equivalently,

```math
\mathfrak z_\vartheta=\det(\Theta_{D,\vartheta}^*\Theta_{D,\vartheta})
```

for the pairings in [Definition A.441](../definitions/grh_data_u1d537.md). The volume identity in [Lemma A.458](grh_volume_iota_eq_prod_lift_volume.md) gives $`\mathfrak z_\vartheta\ne0`$ for every $`\vartheta`$, in particular for $`1`$ and for every $`\theta_\iota`$.

**Step 2. Height estimates.** Put $`A=V+2\delta+\mathcal D b`$ and $`B=2\mathcal D(2L-h_{\rm main})`$. The integrality index hypothesis ([Definition A.717](../definitions/grh_index_le.md)) is the one used in [Lemma A.696](grh_height_le_volume_rows.md). For every $`\sigma`$, the absolute pairing determinant $`\mathrm{covol}_\sigma(\Theta_1\circ y)`$ in that lemma equals $`\mathrm{covol}_{\mathrm{sq}}(\Theta_1\circ y)(\sigma)`$ by [Definition A.169](../definitions/grh_covolume_sq.md). The four hypotheses and the fitness of $`\theta`$ therefore give

```math
\mathrm{height\,bound}\!\left(A,\ \iota\mapsto\frac{\mathfrak z_{\theta_\iota}}{\mathfrak z_1}\right).
```

The reciprocal-square estimate of [Lemma A.708](grh_height_le_volume_ratio_sq.md) for the same family gives the following bound, since its scale factor $`\log b_D\cdot\beta`$ is $`L`$.

```math
\mathrm{height\,bound}\!\left(B,\ \iota\mapsto\frac{\mathfrak z_1^2}{\mathfrak z_{\theta_\iota}^2}\right).
```

**Step 3. Combine the bounds.** Square the first family by Lemma 5.16 of the paper and multiply it by the second using Lemma 5.14 of the paper. The product has height bound $`2A+B`$. For each $`\iota`$, nonvanishing gives

```math
\left(\frac{\mathfrak z_{\theta_\iota}}{\mathfrak z_1}\right)^2
\frac{\mathfrak z_1^2}{\mathfrak z_{\theta_\iota}^2}=1.
```

Applying $`\iota_2`$ to the two sides gives equal $`\ell`$-adic norms. Monotonicity with the same bound (Lemma 5.12 of the paper) gives $`\mathrm{height\,bound}(2A+B,\ \iota\mapsto1)`$.

**Step 4. Nonnegativity.** Apply Lemma 5.18 of the paper to the constant family $`1`$ to obtain $`0\le 2A+B`$. Dividing by $`2`$ and rearranging gives

```math
\mathcal D h_{\rm main}\le V+2\delta+\mathcal D b+2\mathcal D L.
```

**Step 5. Absorb $`b`$.** The scale inequalities in [Definition A.373](../definitions/grh_data_2.md) give

```math
\log L_B\ge10^{12}c(P)>0,\qquad
L_X\ge100\log L_B>0,\qquad
L_B\ge10^{12}L_X>0.
```

Indeed, the formula for $`c(P)`$ in [Definition A.373](../definitions/grh_data_2.md) has a positive term $`2d+6`$ and all other terms are nonnegative. The rounding modulus $`N_1=N_0\,3^{\ell(s_D)+5}2^{s_D}`$ is positive because $`N_0\mid 2(d+1)`$ and $`2(d+1)>0`$. The ceiling in [Definition A.356](../definitions/grh_data_a.md) therefore gives $`a\ge xb`$.

The field attached to $`D`$ is $`E(P,s_D)`$ ([Definition A.351](../definitions/grh_data_e.md)). Write $`f`$ for the number of infinite places of this field. [Lemma A.368](grh_card_infinite_place_e.md) gives

```math
f=3^{\ell(s_D)+5}2^{s_D}\varphi(N_0),
```

where $`\ell(0)=0`$ and $`\ell(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge1`$. Since $`N_0>0`$, the identity unit gives $`\varphi(N_0)\ge1`$ (the totient convention in the proof of [Lemma A.371](grh_card_place_class_eq.md)). The power and size conditions in [Definition A.373](../definitions/grh_data_2.md) give $`2^{s_D}=m^{22}\ge x^{11}`$. Therefore $`f\ge x^{11}`$. It follows that

```math
L=faL_B^4\ge\exp\!\left(L_B+12L_X+4\log L_B\right).
```

The lower exponent for $`L`$ is strictly greater than the upper exponent $`L_B`$ for $`b=\exp(L_B)`$. [Lemma A.343](grh_le_of_has_log_bound.md) gives $`b\le L`$. Since $`\mathcal D\ge0`$, substitute $`\mathcal D b\le\mathcal D L`$ in Step 4 and rearrange to obtain

```math
\mathcal D(h_{\rm main}-3L)\le V+2\delta. \qquad\blacksquare
```

*Results from the literature on which this result depends:* Product formula [Neukirch, *Algebraic Number Theory*, Ch. III, Prop. (1.3), p. 185].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/LongForms.lean#L63-L71)

```lean
lemma Data.integral_forms_long : D.rowDim * (D.mainHeight - 3 * (D.logB * D.budget)) ≤
  V + 2 * δ := by
  -- one twist `θ ι` for each `ι`, with the congruence bounds; the volumes do not vanish
  obtain ⟨⟨θ, o⟩, _, -, Z⟩ := exists_isFitFamily D, D.volume_iota_eq_prod_liftVolume
  -- `(𝔷 θ / 𝔷 1)² (𝔷 1² / 𝔷 θ²) = 1`, heights add, and the height of `1` is `≥ 0`
  have formula : 0 ≤ 2 * (V + _ + _) + _ := ((((heightLe_volume_rows i hn I hV o).pow 2).mul
    (heightLe_volume_ratio_sq o)).mono le_rfl (by simp [field]; simp [(Z _).1])).nonneg
  linarith [(by gcongr; exact D.le_of_hasLogBound : D.rowDim * D.b ≤
    D.rowDim * (D.logB * D.budget))]
```
