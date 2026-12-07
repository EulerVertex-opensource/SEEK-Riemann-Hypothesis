---
type: lemma
title: "Crystalline representations are potentially crystalline"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_crystalline, grh_is_pot_crys, grh_is_admissible_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsCrystalline.isPotCrys"
  module: "Lib.PadicHodge.Crystalline.HodgeTateFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/HodgeTateFrame.lean"
  lines: "104-104"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j \colon \Gamma \to G_p`$ with open image. Let $`R`$ be a commutative $`\mathbb{Z}_p`$-algebra and let $`T`$ be an $`R`$-module whose given $`\mathbb{Z}_p`$-action agrees with restriction of scalars along $`\mathbb{Z}_p \to R`$. Let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. If $`\rho`$ is [crystalline](../definitions/grh_is_crystalline.md), then $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md).

## Proof

Write $`\mathrm{nearOne}(\Gamma)`$ for the pullback along $`j`$ of the neighborhood filter at $`1`$ in $`G_p`$. Crystallinity gives [admissibility](../definitions/grh_is_admissible_2.md) along the top filter $`\top`$ on $`\Gamma`$, so monotonicity of admissibility in the filter and $`\mathrm{nearOne}(\Gamma) \le \top`$ give admissibility along $`\mathrm{nearOne}(\Gamma)`$, which is potential crystallinity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/HodgeTateFrame.lean#L104-L104)

```lean
lemma IsCrystalline.isPotCrys : IsCrystalline ρ → IsPotCrys ρ := (·.mono le_top)
```
