---
type: definition
title: "Product of general linear groups at the chosen finite places"
status: draft
depends_on: [grh_row_index, grh_data_chosen, grh_parameters_2, grh_data_2, grh_data_e, grh_pi_g_bar, grh_data_u3f1, grh_data_x]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.G"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "302-302"
  statement_hash: "c2c935bf8f27"
  proof_hash: "46004729f94f"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Write $`E`$ for the [CM field](grh_data_e.md) of $`D`$, $`g_i`$ for the $`i`$-th level prime of $`D`$ ($`i\in\{0,1\}`$), and $`\overline{\pi_G}`$ for the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$. The chosen places in the $`i`$-th family are the nonzero prime ideals $`w`$ of $`\mathcal O_E`$ containing both $`\overline{\pi_G}`$ and the image of $`g_i`$ in $`\mathcal O_E`$. For such a place $`w`$, let $`k_w=\mathcal O_{E_w}/\mathfrak m_w`$ be its residue field, where $`E_w`$ is the completion at $`w`$ and $`\mathfrak m_w`$ is the maximal ideal of its ring of integers.

Let $`I_Y`$ be the set of [row indices](grh_row_index.md). It is the disjoint union of the $`\varrho`$ indices for the vectors $`e_j`$, where $`\varrho`$ is the [truncated half-count of lifts](grh_data_u3f1.md), the [basis index set](grh_data_x.md) of $`X_0`$, a singleton for $`z`$, and the $`\varrho`$ indices for the vectors $`e_j^*`$. We write $`\mathsf G`$ for the group

```math
\mathsf G=\prod_{\substack{(i,w)\, :\, i\in\{0,1\},\ w\text{ a finite place of }E\\ \overline{\pi_G}\in w,\ g_i\in w}}\mathrm{GL}_{I_Y}\bigl(k_w\bigr).
```

An element assigns to each pair $`(i,w)`$ an invertible matrix over $`k_w`$ with both rows and columns indexed by $`I_Y`$. Multiplication, identity, and inversion are componentwise. The empty product is the trivial group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L302-L302)

```lean
/-- The finite group 𝖦 = ∏ GL_r(𝔽_w), over the chosen places w above g₀ and g₁. -/
abbrev G := ∀ x, GL D.RowIndex (ResField (D.chosen x))
```
