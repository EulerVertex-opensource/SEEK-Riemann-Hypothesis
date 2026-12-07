---
type: definition
title: "Extension of a $p$-adic embedding to finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_padic_field, grh_fin_place, grh_loc_field, grh_af, grh_eval_at]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "adeleExtension"
  module: "Lib.ClassField.Places.UnramifiedCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/UnramifiedCharacters.lean"
  lines: "79-79"
---

## Statement

Let $`E`$ be a number field, $`p`$ a prime, $`F`$ a characteristic-zero ultrametric normed field equipped with a [normed](../definitions/grh_padic_field.md) $`\mathbb{Q}_p`$-algebra structure, and $`\sigma : E \to F`$ a ring homomorphism. Let $`v = \mathrm{placeOfEmb}(\sigma)`$ be the [finite place](../definitions/grh_fin_place.md) of $`E`$ above $`p`$ induced by $`\sigma`$, with prime ideal $`\{x \in \mathcal{O}_E : \|\sigma(x)\| < 1\}`$. Let $`\varphi : E_v \to F`$ be a chosen continuous ring homomorphism extending $`\sigma`$ to the [completion](../definitions/grh_loc_field.md) $`E_v`$.

The *adelic extension* $`\mathrm{adeleExtension}(\sigma) : \mathbb{A}_{E,f} \to F`$ is the ring homomorphism from the [finite adele ring](../definitions/grh_af.md) given by $`x \mapsto \varphi(x_v)`$, where $`x_v`$ is the [evaluation](../definitions/grh_eval_at.md) of $`x`$ at $`v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/UnramifiedCharacters.lean#L79-L79)

```lean
noncomputable def adeleExtension := (exists_placeOfEmb_extension σ).choose.comp (evalAt _)
```
