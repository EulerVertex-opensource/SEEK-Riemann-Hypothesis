---
type: lemma
title: "Bessel subgroup S equals U·H"
status: draft
source:
  kind: note
depends_on: [grh_exists_floor_group_mul_unipotent_below, grh_mem_unitri_group_of_mem_bessel_u, grh_conj_mem_unipotent_below, grh_unipotent_below_le_bessel_u, grh_mem_unitri_group_of_mem_floor_group]
uses_definitions: [grh_trace_one_2, grh_split_gram, grh_bessel_u, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_besselS"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "184-187"
  statement_hash: "543d504667fe"
  proof_hash: "5a7c8ae5a76e"
---

## Statement

Let $`A`$ be a commutative ring with involution carrying a [trace-one element](../definitions/grh_trace_one_2.md), let $`\mathfrak s`$ be a shape, put $`n=\varrho+1`$, and let $`T`$ be a form on the middle space $`V_\varrho=X_0\oplus\langle z\rangle`$. Let $`G=U(J_T)`$ be the unitary group of the whole space, where $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md). Assume that $`J_T`$ is a Hermitian unit, that is, Hermitian and invertible. For $`s\in G`$, one has $`s\in\mathsf S`$ if and only if there exist $`u\in\mathsf U`$ and $`h\in\mathsf H`$ with $`s=uh`$. Here the Bessel subgroup is the [subgroup unitriangular on the frame](grh_mem_unitri_group.md) $`\mathsf S=Q_n`$, the Bessel middle subgroup is the [floor stabilizer](grh_mem_floor_group.md) $`\mathsf H=H_n`$, and $`\mathsf U`$ is the [block unitriangular subgroup](../definitions/grh_bessel_u.md) of $`G`$ for the [level](../definitions/grh_fi_level.md) $`\mathrm{lev}`$, that is, the intersection with $`G`$ of the group of matrices that are block unitriangular for $`\mathrm{lev}`$.

## Proof

If $`s\in Q_n`$, the [factorization into a floor subgroup and a unipotent subgroup](./grh_exists_floor_group_mul_unipotent_below.md) gives $`s=\gamma\nu`$ with $`\gamma\in H_n`$ and $`\nu\in\mathcal N_{< n}`$. With $`\gamma\in H_n`$ and $`\nu\in\mathcal N_{< n}`$ at the same floor $`n`$, the [floor-stabilizer conjugation lemma](grh_conj_mem_unipotent_below.md) gives $`u=\gamma\nu\gamma^{-1}\in\mathcal N_{< n}`$. The [inclusion of the unipotent subgroup below a floor](grh_unipotent_below_le_bessel_u.md) at floor $`n`$ then gives $`u\in\mathsf U`$, and $`u\gamma=\gamma\nu=s`$. Conversely, for $`u\in\mathsf U`$ and $`h\in\mathsf H=H_n`$, the [Bessel unipotent inclusion](grh_mem_unitri_group_of_mem_bessel_u.md) and the [floor stabilizer inclusion](grh_mem_unitri_group_of_mem_floor_group.md), both at floor $`n`$, give $`u,h\in Q_n`$. Since $`Q_n`$ is a subgroup, $`uh\in Q_n`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L184-L187)

```lean
/-- 𝖲 = 𝖴𝖧: when the Gram matrix of the whole space is hermitian and invertible, s lies in the
Bessel subgroup 𝖲 if and only if s = uh with u in 𝖴 and h in 𝖧, the subgroup fixing all e_j,
e*_j and z. -/
lemma mem_besselS : s ∈ besselS ↔ ∃ u ∈ besselU, ∃ h ∈ besselH, s = u * h :=
  ⟨(exists_floorGroup_mul_unipotentBelow · |>.elim
  fun h ⟨a, _, b, e⟩ ↦ ⟨_, unipotentBelow_le_besselU (conj_mem_unipotentBelow a b),
  h, by simp [*]⟩), by grind [mul_mem, mem_unitriGroup_of_mem_besselU]⟩
```
