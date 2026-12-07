---
type: lemma
title: "Modulus bound for the floor form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_form, grh_head_density, grh_form_modulus, grh_group_measure, grh_place_2, grh_split_gram, grh_level_2, grh_stack_measure, grh_form_integrand, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.enorm_floorForm_le"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "178-181"
  statement_hash: "afbf01ad325d"
  proof_hash: "aa341745b5ab"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$, with multiplicative modulus $`\mathrm{mod}_A`$. Let $`\iota`$ be a finite index type, let $`m\in\mathbb N`$, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$, write $`k=|\kappa|`$, and let $`j\in\mathbb N`$. Let $`T\in\mathrm{Mat}_{\kappa\sqcup\{z\}}(A)`$, a matrix over $`A`$ indexed on both sides by $`\kappa\sqcup\{z\}`$. Assume that its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, and write $`G=U(J_T)`$ for its unitary group. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`p,q:\mathbb N\to A^\times`$, let $`I`$ be a finite index type, and let $`W:G\to\mathbb C^I`$ take values in complex Euclidean space. Then for every function $`\omega:G\to\mathbb C`$, the [floor form](../definitions/grh_floor_form.md) $`\mathcal Q_j(\omega)`$ of $`F`$ satisfies

```math
\bigl|\mathcal Q_j(\omega)\bigr|
\le \kappa_j\int_G^-\mathsf F_j(x;\omega)\,d\mathsf M(x).
```

The inequality is in $`[0,\infty]`$, with complex absolute values viewed in that space. More explicitly, let $`\mathsf M`$ be the [group measure](../definitions/grh_group_measure.md) of $`F`$, let $`\mathsf m_j=\mathsf m_{0,j}`$ be its [stack measure](../definitions/grh_stack_measure.md), write $`B(x,g)=\mathcal Q^\circ_j(x,\omega;g)`$ for the [form integrand](../definitions/grh_form_integrand.md), and let $`\kappa_j`$ be the [head density](../definitions/grh_head_density.md)

```math
\kappa_j
=\prod_{0\le a< j}\left(\mathrm{mod}_A(p_aq_a)^{1/2}\right)^{k+1+2\max(\varrho-(a+1),0)}.
```

The empty product is $`1`$. The floor form is the real number underlying $`\kappa_j`$ times the complex Bochner integral of $`B`$ against $`\mathsf M\otimes\mathsf m_j`$. The [form modulus](../definitions/grh_form_modulus.md) at $`x`$ is $`\mathsf F_j(x;\omega)=\int_G^- |B(x,g)|\,d\mathsf m_j(g)`$. Here the real number underlying $`\kappa_j`$ is the usual real value for finite $`\kappa_j`$ and is $`0`$ for $`\kappa_j=\infty`$. A nonintegrable Bochner integrand has integral $`0`$, and $`\int^-`$ denotes the nonnegative lower Lebesgue integral, defined for arbitrary extended-nonnegative functions.

## Proof

Let $`r`$ be the real number underlying $`\kappa_j`$. Since $`r\ge 0`$, its complex absolute value is $`r`$. Multiplicativity of the absolute value and the bound of the absolute value of a Bochner integral by the lower integral of the absolute value give

```math
\bigl|\mathcal Q_j(\omega)\bigr|
\le r\int_{G\times G}^- |B(x,g)|\,d(\mathsf M\otimes \mathsf m_j)(x,g).
```

In the integrable case the integral bound is the triangle inequality for the Bochner integral. In the nonintegrable case the Bochner integral is zero by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and the lower integral is nonnegative. Apply the product-to-iterated inequality for lower integrals to $`(x,g)\mapsto |B(x,g)|`$. For an s-finite right factor $`\mathsf m_j`$, each measurable simple minorant has a measurable section integral bounded pointwise by the corresponding inner lower integral of $`|B|`$. The section formula for the minorant followed by the supremum over minorants gives the inequality for arbitrary $`B`$. If $`\mathsf m_j`$ is not s-finite, the total product measure $`\mathsf M\otimes\mathsf m_j`$ is zero by convention, so the comparison follows from nonnegativity of the iterated lower integral. In either case,

```math
\int_{G\times G}^- |B(x,g)|\,d(\mathsf M\otimes \mathsf m_j)(x,g)
\le \int_G^-\left(\int_G^- |B(x,g)|\,d\mathsf m_j(g)\right)d\mathsf M(x).
```

The inner integral is precisely $`\mathsf F_j(x;\omega)`$. Finally, $`r\le\kappa_j`$ in $`[0,\infty]`$. By item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), this is equality when $`\kappa_j`$ is finite, and when $`\kappa_j=\infty`$ the left side is zero. Multiplication is monotone in each argument in $`[0,\infty]`$, so the last two bounds yield the claimed inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L178-L181)

```lean
/-- The form is bounded by its modulus version: |𝓘_j(p, q; ω)| ≤ κ_j ∫ 𝖥_j(x; ω) d𝖬(x). -/
lemma Level.enorm_floorForm_le ω : ‖F.floorForm j p q W ω‖ₑ ≤ F.headDensity j p q * ∫⁻ x,
  F.formModulus j p q W x ω ∂F.groupMeasure := by
  grw [floorForm, enorm_mul, enorm_integral_le_lintegral_enorm, lintegral_prod_le, ← ofReal_norm]
  simp [formModulus]; grw [ofReal_toReal_le]
```
