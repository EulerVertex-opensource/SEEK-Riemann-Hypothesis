---
type: definition
title: "Doubled row parameter under the chosen basis numbering"
status: draft
depends_on: [grh_row_parameter, grh_basis_number, grh_parameters_2, grh_data_2, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.paramW"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "285-285"
  statement_hash: "082d3d80058b"
  proof_hash: "bffca74d3aae"
uses_definitions: []
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$, the doubled row parameter assigns to each infinite place $`\tau\in\Phi`$ of the CM field of $`D`$ and each [row index](grh_row_index.md) $`i\in I_Y`$ twice the integer row parameter at the chosen number of $`i`$.

Let $`\beta:I_Y\simeq\mathrm{Fin}(r)`$ be the [chosen numbering of the basis indices](grh_basis_number.md), a bijection chosen using the equality $`|I_Y|=r`$ given by the [cardinality of the row index set](../assets/grh_card_row_index.md), where $`r`$ is the row rank of $`D`$. Let $`l^{\mathrm{row}}_\tau(n)\in\mathbb Z`$, for $`\tau\in\Phi`$ and $`n\in\mathbb N`$, be the [row parameter](grh_row_parameter.md). We write $`l_W`$ for the function
```math
l_W:\Phi\times I_Y\to\mathbb Z,
\qquad
l_W(\tau,i)=2\,l^{\mathrm{row}}_\tau\bigl(\beta(i)\bigr).
```
Here $`\mathrm{Fin}(r)=\{0,\ldots,r-1\}`$, and $`\beta(i)`$ is viewed as a natural number when passed to the row parameter. The numbering is the chosen bijection, with no additional order-preservation requirement.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L285-L285)

```lean
def paramW τ i := 2 * D.rowParameter τ (D.basisNumber i)
```
