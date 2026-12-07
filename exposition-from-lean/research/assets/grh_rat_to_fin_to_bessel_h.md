---
type: lemma
title: "Compatibility of the Bessel embedding with passage to finite adeles"
status: draft
source:
  kind: note
depends_on: [grh_std_space_emb_fin]
uses_definitions: [grh_rat_to_fin, grh_to_bessel_h, grh_incl_h_fin, grh_adelic_to_fin, grh_to_lat_basis, grh_lat_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.ratToFin_toBesselH"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "52-53"
  statement_hash: "dc7525c6fe3e"
  proof_hash: "76b3ede429cc"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$. Let $`N`$ be the natural number of $`S`$ and let $`U_\kappa(E)`$ be the group of invertible $`\kappa\times\kappa`$ matrices $`\gamma`$ over $`E`$ satisfying $`\gamma^*\gamma=I_\kappa`$, where $`*`$ denotes conjugate transpose. For every $`\gamma\in U_\kappa(E)`$, the following equality holds in the finite adelic unitary group $`G^{\mathrm{lat}}_f`$ in the lattice basis determined by $`S`$.

```math
\bigl(\iota_{\mathfrak s,N}(\gamma)\bigr)_f
= \gamma_f .
```

Here the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$ acts by $`\gamma`$ on the identity-form summand indexed by $`\kappa`$ and fixes the line with Gram entry $`-N`$ and both sets of hyperbolic basis vectors. On the left, the [rational-to-finite map](../definitions/grh_rat_to_fin.md) $`(\cdot)_f`$ takes the finite adelic image and expresses it in the lattice basis. On the right, $`\gamma_f`$ is the finite adelic image of $`\gamma`$ on the identity-form summand, viewed in $`G^{\mathrm{lat}}_f`$ through the [finite adelic inclusion](../definitions/grh_incl_h_fin.md), which applies the block-diagonal embedding over the finite adeles and then expresses its value in the same lattice basis.

## Proof

Put $`A=\mathbb A_{E,f}`$ and let $`\iota:E\to A`$ be the canonical ring map, also written $`\iota`$ when applied entrywise to matrices. In the standard coordinates, ordered by the first hyperbolic block, the $`\kappa`$-block, the distinguished line, and the second hyperbolic block, the matrix of the block-diagonal embedding over either coefficient ring is

```math
D(g)=\mathrm{diag}(I_{\varrho},g,1,I_{\varrho}).
```

By the definitions of the rational-to-finite map, of the diagonal map into the adelic group, and of the [finite-part map](../definitions/grh_adelic_to_fin.md), the left side is obtained by mapping $`D(\gamma)`$ entrywise into the full adeles, projecting to the finite component, and applying the [change to the lattice basis](../definitions/grh_to_lat_basis.md). The finite component of the diagonal adelic image of each $`a\in E`$ is $`\iota(a)`$. Thus the matrix before the change of basis is $`\iota(D(\gamma))`$.

On the right, the [description of the finite-adelic embedding for the standard space as entrywise base change](grh_std_space_emb_fin.md) gives $`\iota(\gamma)`$ as the underlying matrix of $`\gamma_f`$. By the definition of the finite adelic inclusion, the matrix before the same change of basis is therefore $`D(\iota(\gamma))`$. These two matrices agree entrywise. On the $`\kappa`$-block they both have entries $`\iota(\gamma_{ij})`$, and on all other blocks they agree because $`\iota(0)=0`$ and $`\iota(1)=1`$.

If $`B^{\mathrm{lat}}`$ is the [lattice basis matrix](../definitions/grh_lat_basis.md) of $`S`$, the definition of the change to the lattice basis identifies the common change of basis with $`M\mapsto (B^{\mathrm{lat}})^{-1}MB^{\mathrm{lat}}`$. Applying it to the equal matrices gives equal matrices in lattice coordinates. An element of $`G^{\mathrm{lat}}_f`$ is determined by its underlying matrix, since the inverse of an invertible matrix is unique and membership in the unitary subgroup is a property. This proves the equality in $`G^{\mathrm{lat}}_f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L52-L53)

```lean
lemma ratToFin_toBesselH γ : S.ratToFin (toBesselH _ _ γ) =
  S.inclHFin (stdEmbFin γ) := by ext; simp [stdSpace_embFin γ]
```
