---
type: definition
title: "Signed order on the basis of the untwisted auxiliary pair"
status: draft
depends_on: [grh_signs_w, grh_basis_number, grh_lift_index, grh_pos_rank, grh_row_index, grh_aux_pair, grh_data_2, grh_data_k, grh_formalization_conventions]
uses_definitions: [grh_signs_w, grh_aux_pair]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.orderW"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "42-43"
  statement_hash: "ef0afc942a0d"
  proof_hash: "9a4b5307dc1f"
---

## Statement

For parameters $`P`$, an [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and a [lift index](grh_lift_index.md) $`j\in J_{\mathrm{lift}}`$, define the integer-valued order on [row indices](grh_row_index.md) $`c\in I_Y`$ by reversing and shifting the auxiliary order when the sign is $`1`$.

```math
\mathrm{ord}^{W}_{D,j}(c)=
\begin{cases}
-1-o_j(c),&\varepsilon_j(c)=1,\\
o_j(c),&\varepsilon_j(c)\ne 1,
\end{cases}
```

Here $`o_j(c)`$ denotes the order $`\mathrm{ord}_{O,\mathrm{src}}(c)`$ of the source index $`c`$, interpreted in $`\mathbb Z`$, where $`O`$ is the [auxiliary pair](grh_aux_pair.md) of $`D`$ at the trivial tame character and index $`j`$. The trivial tame character has weight zero and empty tame support, and the lift index $`j`$ is a natural number. The sign comparison is in $`\mathbb Z^\times`$. The [sign](grh_signs_w.md) is

```math
\varepsilon_j(c)=
\begin{cases}
-1,&\max\{k+j-1,0\}\le \beta(c),\\
1,&\text{otherwise}.
\end{cases}
```

Here $`k`$ is the [initial column rank](grh_data_k.md) of $`D`$, and $`\beta(c)`$ is the [chosen basis number](grh_basis_number.md) of $`c`$. The maximum in the sign threshold represents natural-number subtraction by item 7 of the [total-function conventions](grh_formalization_conventions.md). Writing $`r`$ for the row rank of $`D`$, the auxiliary pair gives $`o_j(c)=\beta(c)`$ when $`\varepsilon_j(c)=1`$ and $`o_j(c)=r-1-\beta(c)`$ when $`\varepsilon_j(c)=-1`$, with these values written in $`\mathbb Z`$. The same item applies to the two natural-number subtractions in the auxiliary pair's negative branch. Since $`\beta(c)< r`$, we have $`1\le r`$ and $`\beta(c)\le r-1`$, so both differences agree with their integer values. The subtraction in the definition of $`\mathrm{ord}^{W}`$ is integer subtraction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L42-L43)

```lean
noncomputable def orderW c :=
  ite (D.signsW j c = 1) (-1 - (untwistedAuxPair j).ord c : ℤ) ((untwistedAuxPair j).ord c)
```
