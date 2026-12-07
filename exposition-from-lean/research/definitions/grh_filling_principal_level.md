---
type: definition
title: "Principal congruence subgroup $K(g)$ of a filling"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_shape_2, grh_filling_2, grh_filling_g_fin, grh_lat_stabilizer, grh_filling_reduction, grh_g_res]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Filling.principalLevel"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "120-120"
---

## Statement

Let $`E`$ be a field with a [CM type](../definitions/grh_cm_type_2.md), $`\mathfrak{s}`$ a [shape](../definitions/grh_shape_2.md), and $`S`$ a [filling](../definitions/grh_filling_2.md) of $`(E, \mathfrak{s})`$. Let $`G^{\mathrm{lat}}_f`$ be the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md), let $`\Lambda \le G^{\mathrm{lat}}_f`$ be its [integral-lattice stabilizer](../definitions/grh_lat_stabilizer.md), and let $`\mathrm{red}_S \colon \Lambda \to \mathsf{G}_S`$ be the [reduction homomorphism](../definitions/grh_filling_reduction.md) into the [product of residue-field general linear groups](../definitions/grh_g_res.md).

The principal congruence subgroup $`K(g)`$ of $`S`$ is the image of $`\ker(\mathrm{red}_S)`$ under the subgroup inclusion $`\Lambda \hookrightarrow G^{\mathrm{lat}}_f`$, viewed as a subgroup of $`G^{\mathrm{lat}}_f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L120-L120)

```lean
def principalLevel := S.reduction.ker.map S.latStabilizer.subtype
```
