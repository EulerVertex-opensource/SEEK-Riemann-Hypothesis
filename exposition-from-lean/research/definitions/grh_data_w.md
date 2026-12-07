---
type: definition
title: "Weight at an infinite place"
status: draft
depends_on: [grh_data_h2, grh_data_phi, grh_data_b1, grh_data_b2, grh_data_h, grh_parameters_2, grh_data_2, grh_data_e, grh_data_a, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.w"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "131-131"
  statement_hash: "2839ed819f8b"
  proof_hash: "92861b3f31d5"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) over $`P`$. For each $`j\in\mathbb N`$ and each infinite place $`\sigma\in\Phi=V_E^\infty`$ of the [attached field](grh_data_e.md) $`E`$ (see [the set of infinite places](grh_data_phi.md)), we write $`w_j(\sigma)`$ for the natural-number weight

```math
w_j(\sigma)=
\begin{cases}
b_1+jh+h_2 & \text{if }\sigma\in \mathrm{Thick},\\
b_2+jh+h_2 & \text{if }\sigma\notin \mathrm{Thick}.
\end{cases}
```

Here $`\mathrm{Thick}`$ is the finite set of thick places of $`D`$, $`h_2=r^8`$ is the [half-gap](grh_data_h2.md), and $`h=2h_2`$ is the [gap](grh_data_h.md). The base weights are $`b_1=N_1\lceil (a/x)/N_1\rceil`$ (the [thick-place base weight](grh_data_b1.md)) and $`b_2=N_1\lceil (a/x_1)/N_1\rceil`$ (the [nonthick base weight](grh_data_b2.md)), where $`a`$ is the [natural number](grh_data_a.md) $`a`$ of $`D`$, viewed as a real number in the quotients, $`x=\exp(\log x)`$, and $`x_1=\exp(\log x_1)`$. For a real input $`y`$, [rounding up](grh_round_up.md) gives $`N_1\lceil y/N_1\rceil=N_1\max\{0,\lceil y/N_1\rceil\}`$, where $`N_1`$ is the data’s cyclotomic order and the quotient is real, with value $`0`$ if $`N_1=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L131-L131)

```lean
/-- The weight w_j(σ) = w_j⁻(σ) + h₂ at the infinite place σ, with h₂ half the gap h and
w_j⁻(σ) = b₁ + jh if σ is thick, b₂ + jh if not. -/
def w (σ : D.Φ) := ite (σ ∈ D.thick) D.b₁ D.b₂ + j * D.h + D.h₂
```
