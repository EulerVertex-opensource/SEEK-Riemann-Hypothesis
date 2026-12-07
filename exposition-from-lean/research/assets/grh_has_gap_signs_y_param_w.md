---
type: lemma
title: "The doubled row parameter has the weight gap for the signs of the space of rows"
status: draft
source:
  kind: note
depends_on: [grh_has_gap_grid_param]
uses_definitions: [grh_parameters_2, grh_data_2, grh_signs_y, grh_row_index, grh_param_w, grh_to_hc_param, grh_hc_param_has_gap, grh_data_h, grh_grid_index, grh_grid_block_equiv, grh_grid_signs, grh_grid_param, grh_basis_number, grh_row_parameter]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.hasGap_signsY_paramW"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "145-146"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with [row index set](../definitions/grh_row_index.md) $`R`$ and [gap](../definitions/grh_data_h.md) $`h`$. Let $`\epsilon_{Y_0}:R\to\mathbb Z^\times`$ be the [signs](../definitions/grh_signs_y.md) of $`Y_0`$ and $`l_W`$ the [doubled row parameter](../definitions/grh_param_w.md). Then for every infinite place $`v`$ of the field of $`D`$, the [Harish-Chandra parameter](../definitions/grh_to_hc_param.md) $`l_W(v,\cdot):R\to\mathbb Z`$ for the signs $`\epsilon_{Y_0}`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$.

## Proof

Fix an infinite place $`v`$. Apply the [Harish–Chandra gap theorem at a grid node](grh_has_gap_grid_param.md) with flag $`z=\mathrm{false}`$, offset $`o=0`$, and indices $`i=j=0`$. The required alternative $`o=0`$ or $`i=0`$ holds.

At these values no blocks are adjoined in the [grid index set](../definitions/grh_grid_index.md), so $`I_{\mathrm{false}}(0,0)=R`$. If $`\beta:R\to\mathrm{Fin}(r)`$ is the [chosen basis numbering](../definitions/grh_basis_number.md), the [grid block numbering](../definitions/grh_grid_block_equiv.md) sends $`x\in R`$ to the base label $`\beta(x)`$: each of its two zero-block extensions is the left injection of the preceding numbering. Put $`k=\max\{r+1-m,0\}`$, where $`r,m`$ are the entries of $`D`$. By the [grid-sign formula](../definitions/grh_grid_signs.md), the sign at $`x`$ is

```math
(-1)^{a+\min(a,0)}=(-1)^a,
\qquad a=\max\{\beta(x)+1-k,0\}.
```

This is exactly $`\epsilon_{Y_0}(x)`$ in the [definition of the signs](../definitions/grh_signs_y.md) on $`Y_j`$ at $`j=0`$.

The [grid parameter](../definitions/grh_grid_param.md) at this node has no added-block entries and no parity correction, since $`z`$ is false and $`i+j=0`$ is even. Its value at $`x`$ is therefore

```math
l^{0}_{\mathrm{false},0,0}(v)(x)
=2l^{\mathrm{row}}_v(\beta(x))=l_W(v,x),
```

by the [definition of the doubled row parameter](../definitions/grh_param_w.md). Thus both the signs and the parameter in the grid theorem agree with those in the target statement, on the same index set $`R`$. Its conclusions say that $`l_W(v,\cdot)`$ is injective, $`l_W(v,x)+|R|-1`$ is even, and entries with different $`\epsilon_{Y_0}`$-signs differ by at least $`2h`$. These are precisely the three clauses of [having gap](../definitions/grh_hc_param_has_gap.md) $`h`$.

## Formalization

```lean
instance hasGap_signsY_paramW : (@toHCParam D.RowIndex (D.signsY 0) (D.paramW v)).HasGap D.h :=
  D.hasGap_gridParam v false 0 0
```
