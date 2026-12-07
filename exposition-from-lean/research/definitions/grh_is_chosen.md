---
type: definition
title: "Chosen finite places of the cyclotomic extension"
status: draft
depends_on: [grh_data_e, grh_pi_g_bar, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsChosen"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "41-41"
  statement_hash: "5110f626e2dc"
  proof_hash: "09f1d946e582"
uses_definitions: [grh_fin_place]
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Let $`K`$ be the quadratic field of $`P`$ and $`E`$ the [CM field](grh_data_e.md) of $`D`$, the extension of $`K`$ obtained by adjoining a primitive root of unity of order $`N_1`$. Let $`\pi_G\in\mathcal O_K`$ be the level element of $`D`$, and let $`\iota\colon\mathcal O_K\to\mathcal O_E`$ be the canonical map induced by the $`K`$-algebra structure of $`E`$. Write $`\overline{\alpha}`$ for complex conjugation in $`E`$, so that $`\overline{\pi_G}=\overline{\iota(\pi_G)}`$ is the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$.

Let $`w`$ be a finite place of $`E`$, and let $`\mathfrak p_w`$ be its underlying nonzero prime ideal of $`\mathcal O_E`$. We say that $`w`$ is chosen if

```math
\overline{\iota(\pi_G)}\in\mathfrak p_w.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L41-L41)

```lean
/-- The finite place w of E is chosen: it divides the complex conjugate of the element piG ∈ 𝓞_K of
norm g₀g₁. -/
def IsChosen (w : FinPlace D.E) := D.piGBar ∈ w.1
```
