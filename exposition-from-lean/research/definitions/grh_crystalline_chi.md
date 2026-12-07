---
type: definition
title: "The $p$-adic cyclotomic character pulled back along a homomorphism into $G_p$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_over_gp, grh_cyc_char, grh_the_prime]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "χ"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "68-68"
---

## Statement

Let $`p`$ be a [prime](../definitions/grh_the_prime.md) and let $`\Gamma`$ be a group equipped with an [open-image homomorphism](../definitions/grh_over_gp.md) $`j \colon \Gamma \to G_p = \mathrm{Gal}(\overline{\mathbb{Q}}_p / \mathbb{Q}_p)`$.

The $`p`$-adic cyclotomic character $`\chi \colon \Gamma \to \mathbb{Z}_p^\times`$ of $`\Gamma`$ is defined as the composition

```math
\chi = \chi_{G_p} \circ j,
```

where $`\chi_{G_p} \colon G_p \to \mathbb{Z}_p^\times`$ is the $`p`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) of $`G_p`$ acting on $`\overline{\mathbb{Q}}_p`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L68-L68)

```lean
abbrev χ := cyclotomicGp.comp 𝒥.toGp
```
