---
type: lemma
title: "the Schwartz--Bruhat lemma for modulus lifts"
status: draft
source:
  kind: note
depends_on: [grh_reduction_surjective, grh_lift_fn_single, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_modulus_2, grh_modulus_places, grh_modulus_lift_fn, grh_is_schwartz_bruhat_2, grh_cm_type_2, grh_box_indicator, grh_modulus_reduction, grh_modulus_generator]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Modulus.isSchwartzBruhat_liftFn"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "146-150"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, let $`\mathfrak{m}`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, and let $`\Psi : (\mathcal{O}_E / \mathfrak{m})^n \to \mathbb{C}`$ be any function. Then the [modulus lift](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}(\Psi) : \mathbb{A}_f(E)^n \to \mathbb{C}`$ is [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above the [places dividing](../definitions/grh_modulus_places.md) $`\mathfrak{m}`$.

## Proof

We verify the three Schwartz–Bruhat conditions.

1. *Dependence on the places dividing the modulus.* Let $`S`$ be the set of finite places dividing $`\mathfrak m`$, and let $`e_S`$ be the adele equal to one on $`S`$ and zero elsewhere. Write $`P_Sx=(e_Sx_i)_i`$ and denote [reduction modulo](../definitions/grh_modulus_reduction.md) $`\mathfrak m`$ by $`\mathrm{red}_{\mathfrak m}`$. Since $`e_S(e_Sx_i)=e_Sx_i`$, replacing $`x`$ by $`P_Sx`$ preserves both the integrality test $`e_Sx_i\in\widehat{\mathcal O}_E`$ for every $`i`$ and, when the test holds, the reduced coordinates $`\mathrm{red}_{\mathfrak m}(e_Sx_i)`$. Thus the lift takes the same value at $`P_Sx`$ and $`x`$.
2. *Local constancy.* For each residue vector $`y`$, [surjectivity of reduction](../assets/grh_reduction_surjective.md) gives an integral vector $`z`$ reducing to $`y`$ coordinatewise. Let $`t_{\mathfrak m}`$ be the [chosen idele of the modulus](../definitions/grh_modulus_generator.md). By [the lift of a point indicator](../assets/grh_lift_fn_single.md), the lift of $`\mathbf 1_{\{y\}}`$ is the indicator of $`z+H`$, where $`H`$ is the inverse image of $`\widehat{\mathcal O}_E^n`$ under $`x\mapsto(e_St_{\mathfrak m}^{-1}x_i)_i`$. This additive map is continuous by continuity of multiplication by a fixed adele in each coordinate. The integral adeles form an open subring in the restricted product topology, and $`n`$ is finite, so $`\widehat{\mathcal O}_E^n`$ is open. Hence $`H`$ is an open subgroup. Its cosets are open, and the complement of $`z+H`$ is the union of the other cosets. Its indicator is therefore locally constant, as in [part 5 of the finite-place Schwartz–Bruhat lemma](grh_weil_model_complete_schwartz_bruhat.md). Since the set of residue vectors is finite, $`\Psi`$ is the sum of the point indicators with coefficients $`\Psi(y)`$. Linearity of the lift now gives a finite sum of locally constant functions.
3. *Compact support after projection.* If $`\mathrm{infl}_{\mathfrak m}(\Psi)(x)\ne 0`$, the integrality test in the definition gives $`P_Sx\in\widehat{\mathcal O}_E^n`$. Thus we may take $`C=\widehat{\mathcal O}_E^n`$, the same compact set used for the [box indicator](../definitions/grh_box_indicator.md) above $`S`$ in [part 2 of the finite-place Schwartz–Bruhat lemma](grh_weil_model_complete_schwartz_bruhat.md). Indeed, $`\widehat{\mathcal O}_E=\prod_{w\ \mathrm{finite}}\mathcal O_w`$ carries the product topology, so compactness of the local integer rings gives compactness of $`\widehat{\mathcal O}_E`$ and hence of $`C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L146-L150)

```lean
instance isSchwartzBruhat_liftFn : IsSchwartzBruhat 𝔪.places (𝔪.liftFn Ψ) := ⟨by simp [← mul_assoc,
  idem_mul_self, mem_Ô], pi_eq_sum_univ' Ψ ▸ (map_sum ..).substr (sum_induction _ _ .add (.const 0)
  (by simpa [𝔪.reduction_surjective.comp_left.forall, liftFn_single] using! fun _ ↦
  (IsSchwartzBruhat.locally_constant 𝔪.places).comp (_ * ·))),
  isSchwartzBruhat_boxIndicator (S := 𝔪.places).3.imp (by aesop)⟩
```
