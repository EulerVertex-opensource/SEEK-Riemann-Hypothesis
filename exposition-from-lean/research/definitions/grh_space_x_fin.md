---
type: definition
title: "Finite adelic component of the point of a Hermitian space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_a, grh_af, grh_cm_type_2, grh_space_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Space.xFin"
  module: "Lib.Adelic.Adeles.RationalPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/RationalPoints.lean"
  lines: "185-185"
---

## Statement

Let $`E`$ be a [CM number field with a CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, and let $`V`$ be a [Hermitian space](../definitions/grh_space_2.md) $`(J, x)`$ of signature $`s`$. The finite adelic component $`V.x_{\mathrm{fin}} \in \mathrm{GL}_n(\mathbb{A}_{E,f})`$ is the image of $`V.x \in \mathrm{GL}_n(\mathbb{A}_E)`$ under the projection from the [adele ring](../definitions/grh_a.md) $`\mathbb{A}_E`$ onto the [finite adeles](../definitions/grh_af.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L185-L185)

```lean
@[local simp] noncomputable def Space.xFin := V.x.map (.snd ..)
```
