---
type: lemma
title: "The tuple projection fixes every vector in its range"
status: draft
source:
  kind: note
depends_on: [grh_tuple_idem_orthogonal]
uses_definitions: [grh_tuple_proj, grh_data_2, grh_aux_pair_2, grh_form_v, grh_form_action, grh_group_alg_action, grh_tuple_idem]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsApt.tupleProj_eq_self_of_mem_range"
  module: "New.Selmer.AptTuples"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTuples.lean"
  lines: "70-71"
  statement_hash: "e551c4a53169"
  proof_hash: "16f25a102620"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over a parameter record $`P`$, let $`r`$ and $`n`$ be finite sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for the CM field $`E`$ of $`D`$ on $`r`$ and $`n`$. For each $`i`$ in the index set $`I_{\mathrm{ch}}`$ of chosen places of $`O`$, choose a polynomial
```math
c_i\in k_{w^{\mathrm{ch}}_i}[X],
```
where $`k_{w^{\mathrm{ch}}_i}`$ is the residue field at the chosen place $`w^{\mathrm{ch}}_i`$. Let $`\mathcal F_V`$ be the [complex vector space of algebraic forms at auxiliary level](../definitions/grh_form_v.md), on which the group algebra action $`\rho_O`$ acts, and define the complex-linear endomorphism
```math
T=e_c^O=\rho_O(e_{c}),
```
the [endomorphism associated with the tuple of labels](../definitions/grh_tuple_proj.md), where $`e_c`$ is the tuple idempotent. For every $`y\in \mathcal F_V`$, if $`y\in\mathrm{range}(T)`$, then $`T(y)=y`$.

## Proof

Put $`e=e_c`$. Apply the first assertion of [Orthogonality of tensor products of label idempotents](grh_tuple_idem_orthogonal.md) with the finite chosen-place index set $`I_{\mathrm{ch}}`$, the finite residue fields $`k_{w^{\mathrm{ch}}_i}`$, and matrices with rows and columns indexed by $`r`$. It gives $`e^2=e`$ for every polynomial tuple $`c`$, including the empty tuple when there are no chosen places.

The map $`A=\rho_O`$ on the group algebra is the algebra homomorphism induced by the [chosen-place action](../definitions/grh_form_action.md) $`\rho_O`$ on $`\mathcal F_V`$. It therefore preserves multiplication. Multiplication in the algebra of linear endomorphisms is composition, so
```math
T\circ T=A(e)A(e)=A(e^2)=A(e)=T.
```
Now suppose $`y\in\mathrm{range}(T)`$. By the definition of range, there exists $`x\in \mathcal F_V`$ with $`T(x)=y`$. Consequently,
```math
T(y)=T(T(x))=(T\circ T)(x)=T(x)=y.
```
This is precisely the statement that an idempotent operator fixes its range, obtained after transporting idempotence through the algebra homomorphism.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTuples.lean#L70-L71)

```lean
lemma tupleProj_eq_self_of_mem_range : y ∈ (tupleProj O c).range → tupleProj O c y = y :=
  ((isCentralProj_tupleIdem _).1.map _).mem_range_iff.1
```
