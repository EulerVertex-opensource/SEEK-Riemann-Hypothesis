---
type: definition
title: "The distinguished Frobenius element"
status: draft
depends_on: [grh_frob_group]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.FrobGroup.φ"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "78-78"
  statement_hash: "53aea4c8db24"
  proof_hash: "098564980eae"
---

## Statement

Let $`p`$ be a prime natural number. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. The [Frobenius group](grh_frob_group.md) is $`\varphi^{\mathbb Z}\times\Gamma`$, where the first factor is the additive group of integers written multiplicatively. We write $`\varphi`$ for its distinguished element

```math
\varphi=(\varphi^{1},1_\Gamma).
```

The first coordinate is the element corresponding to the integer $`1`$, and the second coordinate is the identity of $`\Gamma`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L78-L78)

```lean
/-- The element (1, identity) of the group ℤ × Γ (`Lift.FrobGroup`), the one that acts as the
Frobenius φ. -/
def FrobGroup.φ : FrobGroup Γ := (.ofAdd 1, 1)
```
