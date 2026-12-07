---
type: definition
title: "Residue characters at finite places"
status: draft
depends_on: [grh_is_chosen, grh_parameters_2, grh_data_2, grh_data_e, grh_parameters_m_omega]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.ω"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "76-76"
  statement_hash: "51190ccd1f82"
  proof_hash: "978c6743f6a3"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Let $`s`$ be the tower exponent of $`D`$, $`E`$ the [CM field](grh_data_e.md) of $`D`$, and $`M=M_\omega=(N_0d)^{s+6}`$ the [residue-character order parameter](grh_parameters_m_omega.md). For each finite place $`w`$ of $`E`$, write $`\mathfrak p_w`$ for its nonzero prime ideal in $`\mathcal O_E`$ and $`k_w`$ for the residue field of the ring of integers of the completion $`E_w`$.

The place $`w`$ is [chosen](grh_is_chosen.md) if $`\mathfrak p_w`$ contains the complex conjugate of the image of $`\pi_G\in\mathcal O_K`$ under the canonical map to $`\mathcal O_E`$. Suppose $`w`$ is chosen. By the [chosen-place criterion](../assets/grh_is_chosen_iff.md), the image of $`g_i`$ belongs to $`\mathfrak p_w`$ for some $`i\in\{0,1\}`$. The [absolute norm formula](../assets/grh_q_eq_g.md) therefore gives $`q_w=g_i`$. The residue map identifies $`\mathcal O_E/\mathfrak p_w`$ with $`k_w`$, so $`\#k_w=q_w`$. By [admissibility](grh_data_2.md), $`M^2\mid g_i-1`$, the order of the cyclic group $`k_w^\times`$. Sending a generator to a primitive complex $`M^2`$-th root of unity thus defines a character on $`k_w^\times`$. Its order is exactly $`M^2`$, since the image of the generator has order $`M^2`$. Extend the character by zero at $`0`$. At each chosen $`w`$, let $`T_w`$ be a fixed choice of such a residue-field character of order $`M^2`$.

We write $`\omega_w`$ for the complex-valued multiplicative character of $`k_w`$ defined by

```math
\omega_w=\begin{cases}
T_w^{M}, & \text{if }w\text{ is chosen},\\
1, & \text{otherwise},
\end{cases}
```

and $`\omega=(\omega_w)_w`$ for the family. The power and the identity $`1`$ are those of the monoid of complex-valued multiplicative characters of $`k_w`$; in particular $`1`$ is the trivial character, extended by zero at $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L76-L76)

```lean
/-- The family of residue characters ω_w: at a chosen place the M-th power of a fixed character
of order M², M = `Parameters.Mω`, and trivial elsewhere. -/
def ω w := if h : D.IsChosen w then (D.exists_residue_char_of_order h).choose ^ P.Mω D.s else 1
```
