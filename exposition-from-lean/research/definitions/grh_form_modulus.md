---
type: definition
title: "Integrated modulus of the level form at a position"
status: draft
depends_on: [grh_form_integrand, grh_stack_measure, grh_place_2, grh_split_gram, grh_level_2, grh_floor_measure, grh_heisenberg_measure, grh_weyl_elem, grh_upper_pairing, grh_translate_pairing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.formModulus"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "69-69"
  statement_hash: "8ba2e2cc9e89"
  proof_hash: "7ebd9ff51fec"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md). Fix a finite index set $`\iota`$, a natural number $`m`$, a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$ with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$, and an index $`j\in\mathbb N`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$, and assume its [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=\{g\in\mathrm{GL}(A):g^*J_Tg=J_T\}`$, with matrices indexed by $`\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\}`$ and $`g^*`$ denoting conjugate transpose. Fix a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$, sequences $`p,q:\mathbb N\to A^\times`$, a finite index set $`I`$, a map $`W:G\to\mathbb C^I`$ into the complex Euclidean space indexed by $`I`$, a position $`x\in G`$, and a function $`\omega:G\to\mathbb C`$.

Write $`\theta_a`$ for the [floor measures](grh_floor_measure.md) of $`F`$ and $`\eta_a`$ for the [Heisenberg measures](grh_heisenberg_measure.md) on $`G`$. The outer measure is the [stack measure](grh_stack_measure.md) $`\mathsf m_j=\mathsf m_{0,j}`$, where

```math
\mathsf m_{a,0}=\delta_{1_G},\qquad \mathsf m_{a,n+1}=\mathsf m_{a+1,n}*(\eta_a*\theta_a).
```

Here $`*`$ between measures denotes convolution in the displayed order. Let $`w_p=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$ be the [Weyl elements](grh_weyl_elem.md) of length $`j`$, and $`d=w_q^{-1}w_p`$. For $`b\in G`$, use the averaged pairing

```math
K_b(y,z)=\bigl(\mathrm{av}_{\ge j+1}\langle W,W\rangle_b\bigr)(y,z),\qquad y,z\in G,
```

the [average over the upper floors](grh_upper_pairing.md) from $`j+1`$ on of the [inner-product kernel for the left translate](grh_translate_pairing.md) by $`b`$. We write $`\mathsf F_j(x;\omega)`$ for the extended nonnegative real number

```math
\mathsf F_j(x;\omega)=\int_G \left|\int_G\!\left[\int_G \omega(\sigma\tau^{-1})\, K_{1_G}(\sigma g,\sigma gx)\,\overline{K_d(\tau w_p^{-1}g,\tau w_p^{-1}gx)}\,d\theta_j(\tau)\right]d\theta_j(\sigma)\right|\,d\mathsf m_j(g).
```

The expression inside the absolute value is the [form integrand](grh_form_integrand.md) $`\mathcal Q^\circ_j(x,\omega;g)`$. The two inner integrals are iterated complex Bochner integrals, each with value zero when its integrand is nonintegrable. The absolute value is taken after both inner integrations and is viewed in $`[0,+\infty]`$ for the outer lower Lebesgue integral. The outer value may be $`+\infty`$. The formula applies to every natural-number index $`j`$, with $`\mathsf m_0=\delta_{1_G}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L69-L69)

```lean
/-- The number 𝖥_j(x; ω): at the position x, the integral against 𝗆_j of the modulus of the
double integral `Level.formIntegrand` that defines the form 𝓘_j(p, q; ω). -/
def Level.formModulus ω := ∫⁻ g, ‖F.formIntegrand j p q W x ω g‖ₑ ∂F.stackMeasure 0 j
```
