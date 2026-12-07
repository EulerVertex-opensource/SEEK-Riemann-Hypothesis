---
type: definition
title: "The cusp constant of a CM field"
status: draft
depends_on: []
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cuspConst"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "62-63"
  statement_hash: "2a3bb9f0db01"
  proof_hash: "4c5f0f656719"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place of $`E`$. Let $`n`$ be a finite index set, possibly empty, and let $`N\in\mathbb N`$. Write $`f=\#V_E^\infty`$ for the number of infinite places of $`E`$, $`m=\#n`$, and $`\mathrm{rd}(E)`$ for the root discriminant of $`E`$. We write $`C_{\mathrm{cusp}}(E,n,N)`$, or $`C_{\mathrm{cusp}}(N)`$ when $`E`$ and $`n`$ are fixed, for the real number

```math
C_{\mathrm{cusp}}(E,n,N)=8(fm)\mathrm{rd}(E)+\bigl(48m^6f^2N+1\bigr).
```

The natural numbers $`f`$, $`m`$, and $`N`$ are viewed as real numbers in the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L62-L63)

```lean
/-- The real number 8fn·rd(E) + 12n⁶[E:ℚ]²N + 1, with f the number of infinite places of E,
rd(E) its root discriminant and n the rank. -/
noncomputable def _root_.cuspConst := 8 * (numInfPlaces E * card n) * rootDiscr E +
    (48 * card n ^ 6 * numInfPlaces E ^ 2 * N + 1)
```
