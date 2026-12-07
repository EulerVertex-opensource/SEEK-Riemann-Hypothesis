---
type: definition
title: "The complex-valued floor form"
status: draft
depends_on: [grh_head_density, grh_form_integrand, grh_group_measure, grh_stack_measure, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_elem, grh_floor_measure, grh_heisenberg_measure, grh_upper_pairing, grh_translate_pairing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorForm"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "64-65"
  statement_hash: "70fc76b38130"
  proof_hash: "e4c3d8863711"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, and $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`j\in\mathbb N`$, and take a matrix $`T`$ over $`A`$ indexed by $`\kappa\sqcup\{*\}`$, with Hermitian and invertible [split Gram matrix](grh_split_gram.md)

```math
J_T=\begin{pmatrix}0&0&1_{\varrho}\\0&T&0\\1_{\varrho}&0&0\end{pmatrix},
```

where $`1_{\varrho}`$ is the identity matrix of size $`\varrho`$. Let $`G=U(J_T)`$ be the group of invertible matrices on the split basis satisfying $`g^*J_Tg=J_T`$, with $`g^*`$ denoting conjugate transpose, and take a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$. Take sequences $`p,q\colon\mathbb N\to A^\times`$, a finite index set $`I`$, and $`W\colon G\to\mathbb C^I`$, where $`\mathbb C^I`$ carries its Euclidean inner product. The floor form assigns a complex number to each function $`\omega\colon G\to\mathbb C`$.

Set $`w_p=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$, the [Weyl elements](grh_weyl_elem.md) of length $`j`$, and $`d=w_q^{-1}w_p`$. On each existing hyperbolic pair with zero-based index $`a< j`$, $`w_p`$ sends $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`\overline{p(a)}^{-1}e_a`$. It fixes the remaining basis vectors. The rule for $`w_q`$ uses $`q`$ in place of $`p`$.

Write $`k=|\kappa|`$ and let $`\mathrm{mod}_A\colon A\to[0,+\infty]`$ be the multiplicative modulus of $`P`$. Define the extended nonnegative real number, the [head density](grh_head_density.md),

```math
\kappa_j=\prod_{0\le a< j}\left(\mathrm{mod}_A\bigl(p(a)q(a)\bigr)^{1/2}\right)^{k+1+2\max\{\varrho-(a+1),0\}}.
```

Here the unit product is viewed in $`A`$, the inner exponent is real, the outer exponent is natural, and the empty product is $`1`$.

Write $`\theta_l`$ for the [floor measures](grh_floor_measure.md) of $`F`$ and $`\eta_l`$ for the [Heisenberg measures](grh_heisenberg_measure.md), both measures on $`G`$. For $`l,i\in\mathbb N`$, define the [stack measures](grh_stack_measure.md) by $`\mathsf m_{l,0}=\delta_{1_G}`$ and $`\mathsf m_{l,i+1}=\mathsf m_{l+1,i}*(\eta_l*\theta_l)`$, where $`*`$ denotes measure convolution. Put $`\mathsf m_j=\mathsf m_{0,j}`$ and let $`\mathsf M=\mathsf m_{0,\varrho+2}`$ be the [group measure](grh_group_measure.md). For $`b\in\{1_G,d\}`$, let $`K_b=\mathrm{av}_{\ge j+1}\langle W,W\rangle_b`$ be the two-variable kernel obtained by [averaging over the upper floors](grh_upper_pairing.md) from $`j+1`$ on the [inner-product kernel for the left translate](grh_translate_pairing.md) by $`b`$. We write $`\mathcal Q_j(\omega)`$ for the floor form:

```math
\mathcal Q_j(\omega)
=\kappa_j
\int_{G\times G}
\left[\int_G\left[\int_G
\omega(\sigma\tau^{-1})\,
K_{1_G}(\sigma g,\sigma gx)\,
\overline{K_d(\tau w_p^{-1}g,\tau w_p^{-1}gx)}
\,d\theta_j(\tau)\right]d\theta_j(\sigma)\right]
\,d(\mathsf M\otimes\mathsf m_j)(x,g).
```

The conjugated kernel arguments use $`(\sigma w_p\tau^{-1})^{-1}(\sigma g)=\tau w_p^{-1}g`$. In front of the integral, $`\kappa_j`$ is replaced by the underlying real number, with the convention that $`+\infty`$ becomes $`0`$, and this real number is viewed as a complex scalar. Each integral is a total Bochner integral, with value $`0`$ when its integrand is nonintegrable with respect to its measure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L64-L65)

```lean
/-- The form 𝓘_j(p, q; ω): κ_j times the integral against 𝖬 × 𝗆_j of the double integral
`Level.formIntegrand` for the kernels ⟨Wy, Wy'⟩, ⟨Wy, W(w_q⁻¹w_p y')⟩ and w_p. -/
def Level.floorForm ω := (F.headDensity j p q).toReal * ∫ z,
  F.formIntegrand j p q W z.1 ω z.2 ∂F.groupMeasure.prod (F.stackMeasure 0 j)
```
