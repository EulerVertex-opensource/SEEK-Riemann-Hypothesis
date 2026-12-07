---
type: definition
title: "Product of general linear groups at the twist places"
status: draft
depends_on: [grh_cm_type_2, grh_level_places, grh_place_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.TwistGL"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "15-16"
  statement_hash: "06047907376f"
  proof_hash: "47a7f2d4c676"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place of $`E`$. Let $`S`$ be a [level-places datum](grh_level_places.md) for $`E`$. It consists of finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$, together with the chosen places $`w^{\mathrm{ch}}_i`$ ($`i\in I_{\mathrm{ch}}`$) and the twist places $`w^{\mathrm{tw}}_j`$ ($`j\in I_{\mathrm{tw}}`$), which are finite places of $`E`$. Their [combined family](grh_place_at.md) $`w_u`$, $`u\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$, is injective, and the conjugate of any place in its image is distinct from every place in its image, including itself.

For a finite place $`w`$, let $`k_w=\mathcal O_{E_w}/\mathfrak m_w`$ be the residue field of the ring of integers of the completion $`E_w`$, where $`\mathfrak m_w`$ is its maximal ideal. For any finite index set $`n`$, write $`\mathrm{GL}_n(k_w)`$ for the group of invertible matrices over $`k_w`$ with rows and columns indexed by $`n`$. We write

```math
\mathcal G^{\mathrm{tw}}_{S,n}=\prod_{j\in I_{\mathrm{tw}}}\mathrm{GL}_n\!\left(k_{w_j}\right),
```

where $`j\in I_{\mathrm{tw}}`$ is viewed in the second part of the disjoint union, so $`w_j=w^{\mathrm{tw}}_j`$. An element assigns one invertible matrix to each twist index, and multiplication is componentwise. If the twist index set is empty, the product has one element.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L15-L16)

```lean
/-- The product of the groups GL_n(k_w) over the chosen places w in the family Q, k_w the
residue field at w. -/
abbrev LevelPlaces.TwistGL {E} [Field E] [CMType E] (S : LevelPlaces E) n [Fintype n] :=
  ∀ i, GL n (ResField (S.placeAt (.inr i)))
```
