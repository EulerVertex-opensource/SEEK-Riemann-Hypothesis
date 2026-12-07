---
type: definition
title: "Hecke coefficient at a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af, grh_fin_place, grh_uniformizer_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "heckeCoeff"
  module: "Lib.ClassField.HeckeL.EulerProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/EulerProduct.lean"
  lines: "120-120"
---

## Statement

Let $`K`$ be a number field and write $`\mathbb{A}_{K,f}`$ for its [finite adele ring](../definitions/grh_af.md). Let $`\psi \colon (\mathbb{A}_{K,f})^\times \to \mathbb{C}^\times`$ be a homomorphism from the finite idèles of $`K`$, and let $`S`$ be a set of [finite places](../definitions/grh_fin_place.md) of $`K`$. For a finite place $`v`$ and $`x \in K_v^\times`$, where $`K_v`$ is the completion of $`K`$ at $`v`$, let $`\mathrm{locIdele}_v(x)`$ be the finite idèle with component $`x`$ at $`v`$ and $`1`$ at every other finite place. The Hecke coefficient function $`\psi^S`$ of $`\psi`$ away from $`S`$ sends $`v \notin S`$ to the underlying complex number of $`\psi(\mathrm{locIdele}_v(\varpi_v))`$, where $`\varpi_v`$ is the [chosen uniformizer](../definitions/grh_uniformizer_2.md) at $`v`$, and sends $`v \in S`$ to $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/EulerProduct.lean#L120-L120)

```lean
def heckeCoeff S := indicator Sᶜ fun v ↦ (ψ (locIdele v (uniformizer v))).1
```
