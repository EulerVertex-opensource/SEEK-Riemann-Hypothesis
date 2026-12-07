---
type: lemma
title: "Evaluation of the finite adelic character on components in a finite set of places"
status: draft
source:
  kind: note
depends_on: [grh_sub_adele_of_local_mem_iff, grh_forall_self_dual_char_mul_eq_one_iff]
uses_definitions: [grh_cm_type_2, grh_shape_2, grh_filling_2, grh_char_on_places, grh_self_dual_char, grh_integral_off, grh_eval_places]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Filling.charOnPlaces_evalPlaces"
  module: "New.Filling.GlobalSieve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalSieve.lean"
  lines: "29-31"
---

## Statement

Let $`E`$ be a [CM number field equipped with a choice of complex embedding for each infinite place](../definitions/grh_cm_type_2.md). Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md), $`S`$ a [filling](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, and $`T`$ a finite set of finite places of $`E`$. For every finite adele $`x \in \mathbb A_{E,f}`$ that is [integral off](../definitions/grh_integral_off.md) $`T`$,
```math
\psi_{S,T}\bigl(\mathrm{eval}_T(x)\bigr) = \psi_S(x),
```
where $`\psi_{S,T}`$ is the [character restricted](../definitions/grh_char_on_places.md) to $`T`$, $`\mathrm{eval}_T`$ is the [projection to the places](../definitions/grh_eval_places.md) in $`T`$, and $`\psi_S`$ is the [self-dual additive character](../definitions/grh_self_dual_char.md) of $`S`$.

## Proof

Let $`x_T`$ be the finite adele obtained by extending $`\mathrm{eval}_T(x)`$ by zero off $`T`$, so that $`\psi_{S,T}(\mathrm{eval}_T(x)) = \psi_S(x_T)`$. Since $`x`$ is integral off $`T`$, the [integrality criterion after removing the components](../assets/grh_sub_adele_of_local_mem_iff.md) at $`T`$ gives $`x - x_T \in \widehat{\mathcal O}_E`$, the ring of integral finite adeles. The character $`\psi_S`$ is trivial on $`\widehat{\mathcal O}_E`$ by the [annihilator characterization](../assets/grh_forall_self_dual_char_mul_eq_one_iff.md) at $`a = 1`$. Thus $`\psi_S(x)/\psi_S(x_T) = \psi_S(x - x_T) = 1`$, hence $`\psi_S(x_T) = \psi_S(x)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalSieve.lean#L29-L31)

```lean
lemma charOnPlaces_evalPlaces {x} (h : x ∈ integralOff T) : S.charOnPlaces T (evalPlaces T x) =
  S.selfDualChar x := .symm (eq_of_div_eq_one (S.selfDualChar.map_sub_eq_div .. ▸
  S.selfDualChar_eq_one_of_mem _ ((sub_adeleOfLocal_mem_iff T).2 h)))
```
