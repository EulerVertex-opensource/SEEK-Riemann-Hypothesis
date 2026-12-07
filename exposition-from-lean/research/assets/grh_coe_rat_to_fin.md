---
type: lemma
title: "Finite adelic realization in the lattice basis"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_to_fin, grh_lat_basis, grh_filling_2, grh_bessel_index, grh_adelic_to_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.coe_ratToFin"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "326-326"
  statement_hash: "afd6fcf48280"
  proof_hash: "4871e6b164c7"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\mathfrak s`$ be a shape, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$. Write $`I_{\mathrm{Bessel}}`$ for the [Bessel index set](../definitions/grh_bessel_index.md) of $`\mathfrak s`$, let $`\iota:E\to\mathbb A_{E,f}`$ be the canonical map to the finite adeles, and let $`B^{\mathrm{lat}}\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb A_{E,f})`$ be the [lattice basis matrix](../definitions/grh_lat_basis.md) of $`S`$. For every $`\gamma\in G_S(E)`$, the underlying invertible matrix of the [finite adelic image in lattice coordinates](../definitions/grh_rat_to_fin.md) $`\gamma_f\in G^{\mathrm{lat}}_f`$ satisfies

```math
\gamma_f=(B^{\mathrm{lat}})^{-1}\iota_*(\gamma)B^{\mathrm{lat}}
\quad\text{in }\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb A_{E,f}),
```

where $`\iota_*`$ applies $`\iota`$ entrywise to the underlying matrix of $`\gamma`$.

## Proof

By definition, $`\gamma\mapsto\gamma_f`$ is the composite of the diagonal homomorphism into the adelic group and the [finite-part map in the lattice basis](../definitions/grh_adelic_to_fin.md). The first map applies the diagonal adelic map to each matrix entry. The second first projects to the finite factor of the adele ring and then changes to the lattice basis. The finite component of the diagonal map is $`\iota`$, so after projection the matrix in standard coordinates is $`M=\iota_*(\gamma)`$. This is the map on invertible matrices induced by $`\iota`$. Applying $`\iota`$ to the inverse matrix gives the inverse of $`M`$, since a ring homomorphism preserves matrix multiplication and the identity.

The columns of $`B^{\mathrm{lat}}`$ are the lattice basis vectors in standard coordinates. Thus a vector with lattice coordinates $`u`$ has standard coordinates $`B^{\mathrm{lat}}u`$. Acting by $`M`$ gives standard coordinates $`MB^{\mathrm{lat}}u`$, which correspond to lattice coordinates $`(B^{\mathrm{lat}})^{-1}MB^{\mathrm{lat}}u`$. The matrix of the action in the lattice basis is therefore $`(B^{\mathrm{lat}})^{-1}MB^{\mathrm{lat}}`$. Forgetting subgroup membership gives the asserted equality in the ambient general linear group; it holds by definition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L326-L326)

```lean
lemma coe_ratToFin : S.ratToFin γ = S.latBasis⁻¹ * .map (algebraMap E _) γ * S.latBasis := rfl
```
