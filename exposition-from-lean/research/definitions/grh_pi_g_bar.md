---
type: definition
title: "Complex conjugate of the image of $\\pi_G$ in $\\mathcal O_E$"
status: draft
depends_on: [grh_data_e, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.piGBar"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "37-37"
  statement_hash: "9799d95ccaac"
  proof_hash: "a251d5bd5c86"
uses_definitions: []
---

## Statement

For any [admissible parameters](grh_parameters_2.md) $`P`$ and any [admissible data](grh_data_2.md) $`D`$ for $`P`$, let $`K=\mathbb Q(i\sqrt{d})`$ be the quadratic field of $`P`$, let $`s`$ be the tower exponent of $`D`$, and let $`E`$ be the [CM field](grh_data_e.md) of $`D`$, the cyclotomic extension of $`K`$ of order $`N_1`$. Let $`\pi_G\in\mathcal O_K`$ be the level element of $`D`$. Let $`\iota\colon\mathcal O_K\to\mathcal O_E`$ be the ring map induced by the $`K`$-algebra structure on $`E`$, and let $`c_E`$ be complex conjugation on the CM field $`E`$, restricted to $`\mathcal O_E`$. We write $`\overline{\pi_G}`$ for the element

```math
\overline{\pi_G}=c_E\bigl(\iota(\pi_G)\bigr)\in\mathcal O_E.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L37-L37)

```lean
/-- The complex conjugate of the element piG ∈ 𝓞_K of norm g₀g₁, as an integer of E; the chosen
places are its prime divisors. -/
abbrev piGBar := star (algebraMap _ (𝓞 D.E) D.piG)
```
