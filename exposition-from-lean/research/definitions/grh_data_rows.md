---
type: definition
title: "The space of rows"
status: draft
depends_on: [grh_good_forms, grh_space_y, grh_principal_forms, grh_principal_rep, grh_row_index, grh_good_tuple_families, grh_data_e0, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.rows"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "118-118"
  statement_hash: "c49c55a0b6ac"
  proof_hash: "8e8322b898e1"
uses_definitions: []
---

## Statement

For parameters $`P`$ and admissible data $`D`$ for $`P`$, the space of rows is the complex linear subspace obtained by applying $`e_0`$ through the principal-level representation to the principal-level forms on the [chosen framed Hermitian space](grh_space_y.md) $`Y_0`$.

Write $`M=\mathcal F_D(Y_0)`$ for the [principal-level forms](grh_principal_forms.md) on $`Y_0`$ and $`\rho=\rho_{D,Y_0}:\mathsf G\to\mathrm{GL}_{\mathbb C}(M)`$ for the [residue-group representation](grh_principal_rep.md), and denote its extension to the complex group algebra by $`\widetilde\rho`$. We write $`\mathcal R_D`$ for the space of rows, defined by
```math
\mathcal R_D
:=\mathcal F_D^{\mathrm{good}}(Y_0)
=\mathrm{im}\bigl(\widetilde\rho(e_0):M\to M\bigr)
=\{\widetilde\rho(e_0)(f):f\in M\},
```
the [good forms](grh_good_forms.md) on $`Y_0`$. Here $`Y_0`$ is the witness fixed by the definition of the chosen framed space at index $`0`$, using item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md) and the [existence of a Hermitian space](../assets/grh_exists_space_y.md) for $`Y_0`$ with a prescribed finite adelic frame. The element $`e_0\in\mathbb C[\mathsf G]`$ is the [group-algebra element attached](grh_data_e0.md) to $`D`$, for the same residue group $`\mathsf G`$ that acts on $`M`$. The image is taken as a complex linear subspace of $`M`$; the definition introduces no additional hypotheses or choices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L118-L118)

```lean
abbrev rows := D.goodForms (D.spaceY 0)
```
