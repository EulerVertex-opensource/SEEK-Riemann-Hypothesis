---
type: lemma
title: "Equal orbit points of inverses imply membership in the unitriangular intersection"
status: draft
source:
  kind: note
depends_on: [grh_orbit_point_eq_iff, grh_mem_unitri_group, grh_bessel_frame_cast_succ, grh_mem_floor_group]
uses_definitions: [grh_orbit_point, grh_split_gram, grh_floor_of, grh_fi_level, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inv_mul_mem_of_orbitPoint_eq"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "114-116"
  statement_hash: "4512b0c11503"
  proof_hash: "4565bd76f59a"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set and $`k_0\in\kappa`$, and let $`T`$ be a square matrix over $`A`$ indexed by $`M=\kappa\sqcup\{z\}`$. Put $`n=\varrho+1`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$. Let $`U(J_T)`$ be the group of invertible $`I\times I`$ matrices $`g`$ satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose and the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ has middle block $`T`$, identity blocks pairing the two copies of $`\{0,\ldots,\varrho-1\}`$, and zero blocks elsewhere.

For a basis index $`j\in I`$, its [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}(j)`$ is $`a`$ on either outer copy at index $`a`$, $`\varrho`$ at $`z`$, and $`n`$ on $`\kappa`$. Its [level](../definitions/grh_fi_level.md) $`\mathrm{lev}(j)`$ is $`a`$ on the first copy at index $`a`$, $`\varrho`$ on $`M`$, and $`2\varrho-a`$ on the last copy at index $`a`$. For $`\ell\in\mathbb N`$, write $`H_\ell`$ for the subgroup of $`U(J_T)`$ whose matrices satisfy $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{fl}(j)<\ell`$. Write $`Q_\ell`$ for the subgroup whose matrices satisfy $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ and either $`\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}<\ell`$ or $`n<\ell`$.

For $`\sigma,\tau\in U(J_T)`$ and $`b\in\{0,\ldots,\varrho\}`$, let $`f_b\in A^I`$ be the coordinate vector at the [Bessel frame](../definitions/grh_bessel_frame.md) index $`f_{\mathfrak s}(b)`$, the $`(b+1)`$st entry of the frame $`(e_1,\ldots,e_\varrho,z)`$, and consider the [moved frame vector](../definitions/grh_orbit_point.md) $`g^{-1}f_b`$ for $`g\in U(J_T)`$. If $`\sigma\in H_b`$, $`\tau\in H_b`$, and $`(\sigma^{-1})^{-1}f_b=(\tau^{-1})^{-1}f_b`$, then $`\sigma^{-1}\tau\in Q_{b+1}\cap H_b`$.

## Proof

Put $`u=\sigma^{-1}\tau`$. Since $`\sigma,\tau\in H_b`$ and $`H_b`$ is a subgroup, $`u\in H_b`$. The orbit-point hypothesis gives $`\sigma f_b=\tau f_b`$. Applying the [inverse orbit-point equivalence](grh_orbit_point_eq_iff.md) with $`g=\sigma^{-1}`$ and $`e=\tau f_b`$ gives $`u f_b=f_b`$.

Apply the [entrywise criterion for the unitriangular subgroup](grh_mem_unitri_group.md) to $`u\in U(J_T)`$ at $`b+1`$. Since $`b+1\le n`$, the columns to check are those with $`\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}< b+1`$. Each last-block index has level at least $`n`$, and each index in $`\kappa`$ has floor $`n`$. The remaining indices are the [first](grh_bessel_frame_cast_succ.md) $`\varrho`$ frame indices and the final frame index $`z`$. At each frame index $`f_{\mathfrak s}(a)`$ both floor and level equal $`a`$, so the columns to check are exactly those with $`a\le b`$. For $`a< b`$, the [entrywise criterion for the floor subgroup](grh_mem_floor_group.md) gives the identity column because $`u\in H_b`$ and the column has floor $`a< b`$. For $`a=b`$, the equality $`u f_b=f_b`$ gives the identity column. Thus $`u_{ij}=\delta_{ij}`$ in every required column for all rows with $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, proving $`u\in Q_{b+1}\cap H_b`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L114-L116)

```lean
lemma inv_mul_mem_of_orbitPoint_eq (h : σ ∈ GT b) (k : τ ∈ GT b) (e : orbitPoint b σ⁻¹ =
  orbitPoint b τ⁻¹) : σ⁻¹ * τ ∈ unitriGroup (b + 1) ⊓ GT
  b := by simpa [mem_unitriGroup_succ_iff, mul_mem, ↓orbitPoint_eq_iff, orbitPoint, *] using! e
```
