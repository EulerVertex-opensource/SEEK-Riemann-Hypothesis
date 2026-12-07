---
type: lemma
title: "Descent of unitary level membership to the Bessel H-factor"
status: draft
source:
  kind: note
depends_on: [grh_bessel_h_apply_eq_or, grh_bessel_s_le_normalizer_bessel_u, grh_mem_unitri_group_of_mem_floor_group]
uses_definitions: [grh_split_gram, grh_bessel_u, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "mem_unitaryLevel_of_besselU_mul"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "68-73"
  statement_hash: "a6ca44a852e2"
  proof_hash: "691b740303af"
---

## Statement

Let $`R`$ be a commutative ring with involution, let $`\mathfrak{s}`$ be a shape, and let $`T`$ be a form of shape $`\mathfrak s`$ over $`R`$, that is, a square matrix over $`R`$ indexed by the middle index set. Let $`Q\subseteq R`$ be a subring and $`g\in R^\times`$. Write $`G=U(J_T)`$ for the unitary group of the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, $`\mathsf U`$ for its [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), and $`\mathsf H=H_{n}`$ with $`n=\varrho+1`$ for its Bessel middle subgroup, the subgroup fixing each basis vector whose [floor](../definitions/grh_floor_of.md) is less than $`n`$. Matrices representing elements of $`G`$ are indexed by the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$.

For $`k\in G`$, we have $`k\in\Gamma_{J_T}(g)`$, the principal congruence subgroup of $`U(J_T)`$ modulo $`g`$ with respect to $`Q`$, when the entries of both $`k`$ and $`k^{-1}`$ belong to $`Q`$ and every entry of $`g^{-1}(k-I)`$ belongs to $`Q`$. Here scalar multiplication uses the image of the unit $`g^{-1}`$ in $`R`$.

For every $`u,h\in G`$, if $`u\in \mathsf U`$ and $`h\in \mathsf H`$, then
```math
uh\in \Gamma_{J_T}(g)\quad\Longrightarrow\quad h\in \Gamma_{J_T}(g).
```

## Proof

Put $`x=uh`$. By the entrywise alternative for left multiplication by $`\mathsf U`$, each entry of $`h`$ equals the corresponding entry of $`x`$ or of the identity, so the entries of $`h`$ and of $`g^{-1}(h-I)`$ lie in $`Q`$. Since $`h^{-1}\in\mathsf H\subseteq\mathsf S`$ and the [Bessel subgroup](grh_bessel_s_le_normalizer_bessel_u.md) $`\mathsf S`$ normalizes $`\mathsf U`$, also $`v=h^{-1}u^{-1}h\in\mathsf U`$, and $`vh^{-1}=x^{-1}`$, so the same alternative shows that the entries of $`h^{-1}`$ lie in $`Q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L68-L73)

```lean
lemma mem_unitaryLevel_of_besselU_mul (hu : u ∈ besselU) (hh : h ∈ besselH) :
  u * h ∈ unitaryLevel Q g _ → h ∈ unitaryLevel Q g _ := by
  obtain ⟨⟩ := besselH_apply_eq_or hu hh, besselH_apply_eq_or ((besselS_le_normalizer_besselU
    (mem_unitriGroup_of_mem_floorGroup (inv_mem hh)) _).1 (inv_mem hu)) (inv_mem hh)
  simp_all [unitaryLevel, mem_intGL, IsIntMatrix, -Sum.forall]
  grind [one_mem, zero_mem, smul_zero, sub_self]
```
