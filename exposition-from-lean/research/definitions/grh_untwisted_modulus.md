---
type: definition
title: "Untwisted modulus from the chosen prime ideals"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_data_u1d52a, grh_data_level_places, grh_data_chosen, grh_level_modulus]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.untwistedModulus"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "24-24"
  statement_hash: "a97af119605a"
  proof_hash: "6e7750ab929d"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) and $`D`$ an [admissible data record](grh_data_2.md) for $`P`$. Write $`E`$ for the associated CM number field, the field of $`P`$ at the exponent $`s`$ of $`D`$, and $`\mathcal O_E`$ for its ring of integers. Let $`S=\mathsf P_{\mathbf 1}`$ be the [level places](grh_data_level_places.md) of $`D`$ for the trivial tame character $`\mathbf 1`$ with empty twist set. Let $`I_{\mathrm{ch}}`$ be the finite index set of the chosen places $`w^{\mathrm{ch}}_i`$ of $`S`$, which form the family of [chosen places](grh_data_chosen.md) of $`D`$ above $`g(0)`$ and $`g(1)`$. For each $`i\in I_{\mathrm{ch}}`$, write $`\mathfrak p_i`$ for the nonzero prime ideal of $`\mathcal O_E`$ corresponding to $`w^{\mathrm{ch}}_i`$.

For each $`c\in\mathbb N`$, we write $`\mathfrak m_{\mathrm{unt}}(c)`$ for the untwisted modulus, the [level modulus](grh_level_modulus.md) $`\mathfrak m_S(c,\text{false})`$. The flag value false makes the twist factor the unit ideal, so the ideal of this modulus is

```math
\mathfrak m_{\mathrm{unt}}(c)=\left(\prod_{i\in I_{\mathrm{ch}}}\mathfrak p_i\right)^c.
```

In particular, $`\mathfrak m_{\mathrm{unt}}(0)=\mathcal O_E`$. As a modulus, it satisfies $`\mathfrak m_{\mathrm{unt}}(c)\ne(0)`$, and for every finite place $`w`$ of $`E`$, if $`\mathfrak m_{\mathrm{unt}}(c)\subseteq\mathfrak p_w`$, then $`\mathfrak m_{\mathrm{unt}}(c)\nsubseteq\mathfrak p_{\bar w}`$, where $`\mathfrak p_w`$ is the prime ideal corresponding to $`w`$ and $`\bar w`$ is its complex-conjugate place.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L24-L24)

```lean
/-- The modulus ϖ^c, the c-th power of the product ϖ = `piGBar` of the chosen places. -/
abbrev untwistedModulus {P : Parameters} (D : Data P) := (D.𝔪 .one · false)
```
