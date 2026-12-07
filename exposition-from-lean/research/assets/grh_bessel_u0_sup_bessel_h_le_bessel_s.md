---
type: lemma
title: "The Bessel subgroup contains the join of the frame-fixing unipotent subgroup and the floor subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_unitri_group_of_mem_bessel_u, grh_mem_unitri_group_of_mem_floor_group]
uses_definitions: [grh_split_gram, grh_bessel_u, grh_fi_level, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselU0_sup_besselH_le_besselS"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "40-41"
  statement_hash: "770d65ad6248"
  proof_hash: "eadde1bbccfa"
---

## Statement

Let $`R`$ be a commutative ring with involution, let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be any square matrix over $`R`$ indexed by $`\kappa\sqcup\{z\}`$. Put $`n=\rho+1`$, let $`J_T`$ be the [split Gram matrix with middle block](../definitions/grh_split_gram.md) $`T`$, and let $`G=U(J_T)`$ be the subgroup of invertible matrices satisfying $`g^*J_Tg=J_T`$. The split Gram matrix has middle block $`T`$ and pairs the two outer blocks of size $`\rho`$ by identity matrices.

Inside $`G`$, let $`\mathsf U^0`$ be the subgroup of elements of $`\mathsf U`$ fixing each vector of the frame $`(e_1,\ldots,e_\rho,z)`$. Here $`\mathsf U`$ is the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), the subgroup of block upper triangular elements with identity diagonal blocks for the [level function](../definitions/grh_fi_level.md). Let $`\mathsf H=H_n\le G`$ be the floor subgroup at level $`n`$ and $`\mathsf S=Q_n\le G`$ the unitriangular subgroup at level $`n`$, described in matrix entries as follows. In matrix entries, $`\mathsf H`$ requires $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{fl}(j)< n`$, and $`\mathsf S`$ requires $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ and $`\max(\mathrm{fl}(j),\mathrm{lev}(j))< n`$, where $`\mathrm{fl}`$ and $`\mathrm{lev}`$ are the [floor](../definitions/grh_floor_of.md) and [level](../definitions/grh_fi_level.md) functions on the split basis indices. Then

```math
\mathsf U^0\vee \mathsf H\subseteq \mathsf S,
```

where the join is taken in the subgroup lattice of $`G`$.

## Proof

Elements of $`\mathsf U`$, hence of $`\mathsf U^0`$, satisfy the entry conditions of $`\mathsf S`$, since $`g_{ij}=\delta_{ij}`$ already whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$. Elements of $`\mathsf H`$ satisfy them because $`\max(\mathrm{fl}(j),\mathrm{lev}(j))< n`$ implies $`\mathrm{fl}(j)< n`$. As $`\mathsf S`$ is a subgroup containing $`\mathsf U^0`$ and $`\mathsf H`$, it contains their join.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L40-L41)

```lean
lemma besselU0_sup_besselH_le_besselS : T.besselU0 ⊔ besselH ≤ besselS :=
  sup_le (fun _ ↦ (mem_unitriGroup_of_mem_besselU ·.1)) fun _ ↦ mem_unitriGroup_of_mem_floorGroup
```
