---
type: lemma
title: "Almost-everywhere membership in the floor unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_heisenberg_elem_mem_floor_unipotent, grh_measurable_set_floor_group]
uses_definitions: [grh_heisenberg_measure, grh_floor_unipotent, grh_place_2, grh_split_gram, grh_heisenberg_elem, grh_floor_of, grh_is_herm_unit]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ae_mem_floorUnipotent"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "351-354"
  statement_hash: "4a32a3290842"
  proof_hash: "f84e0212c0dc"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak s`$ be a shape with $`\rho`$ hyperbolic pairs, and let $`l\in\mathbb N`$. Equip $`A`$ with a topology, a measure-space structure and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$, a matrix over $`A`$ indexed by the middle basis indices, and assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`U(J_T)`$ for the group of invertible matrices $`g`$ with $`g^*J_Tg=J_T`$, where $`g^*`$ denotes conjugate transpose.

Let $`\mathcal N_l=H_l\cap\mathcal N_{< l+1}`$ be the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md), and let $`\eta_l`$ be the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) on $`U(J_T)`$. For $`l<\rho`$, this is the pushforward of $`\mathrm{vol}\otimes\mathrm{vol}_{A^-}`$, with $`\mathrm{vol}`$ the coordinate product volume and $`\mathrm{vol}_{A^-}`$ the Haar measure on skew elements supplied by $`P`$, under the map $`\nu_l`$ given by the [Heisenberg element](../definitions/grh_heisenberg_elem.md) at floor $`l`$. The map has domain $`A^{I_l}\times A^-`$, where $`I_l`$ consists of the Bessel basis indices $`i`$ with $`l+1\le\mathrm{fl}(i)`$, for the [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$, and $`A^-=\{\beta\in A:\beta^*=-\beta\}`$. For $`l\ge\rho`$, $`\eta_l`$ is the Dirac measure at the group identity. Then $`x\in\mathcal N_l`$ for $`\eta_l`$-almost every $`x\in U(J_T)`$.

## Proof

For $`l\ge\rho`$, $`\eta_l`$ is the Dirac mass at $`1\in\mathcal N_l`$. For $`l<\rho`$, every Heisenberg element $`\nu_l(v,\beta)`$ lies in $`\mathcal N_l`$, which is measurable because it is cut out by closed entry conditions inside the measurable floor subgroup; so the pushforward $`\eta_l`$ gives the complement of $`\mathcal N_l`$ measure zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L351-L354)

```lean
lemma ae_mem_floorUnipotent [H : IsHermUnit T.splitGram] : ∀ᵐ x : T.G ∂heisenbergMeasure l,
  x ∈ floorUnipotent l := by fun_cases heisenbergMeasure; exacts [(ae_map_iff (by fun_prop)
  (measurableSet_floorGroup.inter (isClosed_of_entries_eq_one
  mem_unipotentBelow).measurableSet)).2 (.of_forall (heisenbergElem_mem_floorUnipotent _)), by simp]
```
