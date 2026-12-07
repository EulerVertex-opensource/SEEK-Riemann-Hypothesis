---
type: definition
title: "The finite-place family on the disjoint union of chosen and twist indices"
status: draft
depends_on: [grh_level_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.placeAt"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "62-62"
  statement_hash: "b3d00b3db0c0"
  proof_hash: "99303ad61bd9"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, and let $`\mathsf P`$ be a [level-places datum](grh_level_places.md) on $`E`$. Write $`\Sigma_f`$ for the set of finite places of $`E`$, the nonzero prime ideals of the ring of integers $`\mathcal O_E`$, and write $`\overline{\mathfrak p}`$ for the complex conjugate of a finite place $`\mathfrak p`$.

The data of $`\mathsf P`$ consist of two finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ and two maps $`c\colon I_{\mathrm{ch}}\to\Sigma_f`$ and $`t\colon I_{\mathrm{tw}}\to\Sigma_f`$, the chosen places $`w^{\mathrm{ch}}_i=c(i)`$ and the twist places $`w^{\mathrm{tw}}_j=t(j)`$. It is required that the places are apart: the combined map $`c\sqcup t`$ on the disjoint union is injective and satisfies $`\overline{(c\sqcup t)(u)}\ne (c\sqcup t)(v)`$ for every $`u,v\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$, including when $`u=v`$. Either index set may be empty.

We write $`w_u`$, for $`u\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$, for this combined family, the map $`I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}\to\Sigma_f`$ given by

```math
w_i=c(i)\quad(i\in I_{\mathrm{ch}}),\qquad
w_j=t(j)\quad(j\in I_{\mathrm{tw}}),
```

where $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ are viewed as the two parts of the disjoint union.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L62-L62)

```lean
/-- All places of P: those of `chosenPlace` and of `twistPlace`, indexed by the disjoint union. -/
abbrev placeAt := P.chosenPlace ⊕ᵥ P.twistPlace
```
