---
type: lemma
title: "Lifting a residue-class point mass gives a coset indicator"
status: draft
source:
  kind: note
depends_on: [grh_generator_spec]
uses_definitions: [grh_modulus_lift_fn, grh_modulus_generator, grh_modulus_2, grh_modulus_places, grh_modulus_reduction, grh_coset_indicator_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Modulus.liftFn_single"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "121-125"
  statement_hash: "23a8ebe59924"
  proof_hash: "af8ad35c8833"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index type, and let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md): a nonzero ideal, also written $`\mathfrak m\subseteq\mathcal O_E`$, such that, for every finite place $`w`$, $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\not\subseteq\overline w`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place, $`R=\mathcal O_E/\mathfrak m`$, and $`S=\mathrm{places}(\mathfrak m)=\{w:\mathfrak m\subseteq w\}`$ for the set of places dividing $`\mathfrak m`$. Let $`e_S\in\mathbb A_{E,f}`$ be the idempotent adele, with component $`1`$ on $`S`$ and $`0`$ elsewhere. Let $`\mathrm{red}_{\mathfrak m}:\widehat{\mathcal O}_E\to R`$ and $`t_{\mathfrak m}\in\mathbb A_{E,f}^\times`$ be the chosen reduction homomorphism and [generator](../definitions/grh_modulus_generator.md) of $`\mathfrak m`$.

For a function $`\Psi:R^n\to\mathbb C`$, its [inflation](../definitions/grh_modulus_lift_fn.md) is
```math
\mathrm{infl}_{\mathfrak m}(\Psi)(x)=
\begin{cases}
\Psi\bigl((\mathrm{red}_{\mathfrak m}(e_Sx_i))_{i\in n}\bigr),& e_Sx_i\in\widehat{\mathcal O}_E\text{ for every }i\in n,\\
0,&\text{otherwise}.
\end{cases}
```
For every $`x_0:n\to\widehat{\mathcal O}_E`$, let $`\delta_{\mathrm{red}_{\mathfrak m}\circ x_0}:R^n\to\mathbb C`$ equal $`1`$ at $`\mathrm{red}_{\mathfrak m}\circ x_0`$ and $`0`$ elsewhere. Let $`\Lambda_S=\{y:n\to\mathbb A_{E,f}\mid e_Sy_i\in\widehat{\mathcal O}_E\text{ for every }i\in n\}`$. Then, as functions on $`n\to\mathbb A_{E,f}`$, with $`\mathbf 1_{x_0+t_{\mathfrak m}\Lambda_S}`$ the coset indicator,
```math
\mathrm{infl}_{\mathfrak m}\bigl(\delta_{\mathrm{red}_{\mathfrak m}\circ x_0}\bigr)
=\mathbf 1_{x_0+t_{\mathfrak m}\Lambda_S}.
```
Explicitly, for every $`x:n\to \mathbb A_{E,f}`$, their common value is $`1`$ precisely when
```math
 e_St_{\mathfrak m}^{-1}(x_i-x_{0,i})\in\widehat{\mathcal O}_E
 \quad\text{for every }i\in n,
```
and is $`0`$ otherwise. Here $`x_0`$ is viewed coordinatewise in $`\mathbb A_{E,f}`$, and $`t_{\mathfrak m}^{-1}`$ denotes the inverse of the unit $`t_{\mathfrak m}`$.

## Proof

For an integral finite adele $`b`$, the difference $`d=b-e_Sb`$ is integral and vanishes on $`S`$. By the [generator specification](grh_generator_spec.md), $`t_{\mathfrak m}`$ equals $`1`$ off $`S`$, so $`t_{\mathfrak m}^{-1}d=d`$ is integral. The kernel criterion therefore gives $`\mathrm{red}_{\mathfrak m}(d)=0`$, and additivity yields $`\mathrm{red}_{\mathfrak m}(e_Sb)=\mathrm{red}_{\mathfrak m}(b)`$. Applying this identity to each integral coordinate $`b=x_{0,i}`$ and using the integrality of $`e_Sx_{0,i}`$, the left side is $`1`$ exactly when each $`z_i=e_S(x_i-x_{0,i})`$ is integral with $`\mathrm{red}_{\mathfrak m}(z_i)=0`$. By the kernel criterion $`\mathrm{red}_{\mathfrak m}(z)=0\iff t_{\mathfrak m}^{-1}z\in\widehat{\mathcal O}_E`$, and since $`t_{\mathfrak m}`$ is integral, this is equivalent to $`e_St_{\mathfrak m}^{-1}(x_i-x_{0,i})\in\widehat{\mathcal O}_E`$ for every $`i`$, which is the condition for the coset indicator.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L121-L125)

```lean
lemma liftFn_single (x₀ : n → _) : 𝔪.liftFn (Pi.single (𝔪.reduction ∘ x₀) 1) =
  cosetIndicator 𝔪.places 𝔪.generator (x₀ ·) := by
  simpa [funext_iff, ← 𝔪.reduction_idem_mul (x₀ _), ← sub_mem_ker_iff, -map_sub,
    -map_mul, mul_left_comm (idem _), mul_sub] using fun _ ↦
    (⟨·, (mul_mem 𝔪.generator_spec.1).mt <| by simpa [sub_eq_neg_add] using ·⟩)
```
