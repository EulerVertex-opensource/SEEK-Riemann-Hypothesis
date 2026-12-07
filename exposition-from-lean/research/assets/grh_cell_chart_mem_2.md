---
type: lemma
title: "The Complex Cell Chart Lies in the Floor Subgroup"
status: draft
source:
  kind: note
depends_on: [grh_floor_weyl_mem_floor_group]
uses_definitions: [grh_cell_chart_2, grh_floor_weyl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cellChart_mem"
  module: "Lib.DiscreteSeries.Bruhat.ComplexPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexPlace.lean"
  lines: "99-100"
  statement_hash: "ffb4f3dcf558"
  proof_hash: "d12d8b5534cd"
---

## Statement

For every shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, let $`G_1`$ be the complex unitary group of the Hermitian form on the basis $`e_1,\ldots,e_\varrho`$, $`(x_k)_{k\in\kappa}`$, $`z`$, and $`e_1^*,\ldots,e_\varrho^*`$. The form pairs $`e_j`$ with $`e_j^*`$ by $`1`$, has Gram matrix $`I`$ on the span of the $`x_k`$ and Gram entry $`-1`$ on $`z`$, and has all other entries zero. Assign floor $`j-1`$ to $`e_j`$ and $`e_j^*`$, floor $`\varrho`$ to $`z`$, and floor $`\varrho+1`$ to each $`x_k`$. For $`l\in\mathbb N`$, let $`H_l`$ be the subgroup of $`G_1`$ fixing every basis vector of floor strictly less than $`l`$.

For every $`l\in\mathbb N`$ and every $`c\in\mathbb C`$, the [cell chart](../definitions/grh_cell_chart_2.md) $`s^{\mathrm{cell}}_l(c)`$ belongs to $`H_l`$. To specify the chart, set $`a=c/\min(1,|c|)`$, with complex division by zero defined to be zero. If $`l=\varrho`$ and $`1\le |a|`$, the chart acts on the ordered pair $`(x_{k_0},z)`$ by the matrix

```math
\begin{pmatrix}
\overline a & t \\
-t & -a
\end{pmatrix},\qquad t=\sqrt{|a|^2-1},
```

and fixes the other basis vectors. Otherwise it is the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`l`$ $`s_l(c)`$. For $`l<\varrho`$ and $`c\ne 0`$, this Weyl element sends $`e_{l+1}`$ to $`ce_{l+1}^*`$ and $`e_{l+1}^*`$ to $`e_{l+1}/\overline c`$, and fixes the other basis vectors. It is the identity if $`l\ge\varrho`$ or $`c=0`$.

## Proof

In the branch $`l=\varrho`$, $`1\le|a|`$, the chart moves only $`x_{k_0}`$ and $`z`$, so it fixes every $`e_j`$ and $`e_j^*`$, which are exactly the basis vectors of floor below $`\varrho`$. Otherwise it is the Weyl element $`s_l(c)`$. That element is either the identity or moves only $`e_{l+1}`$ and $`e^*_{l+1}`$, which have floor $`l`$, so it fixes every basis vector of floor below $`l`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean#L99-L100)

```lean
lemma cellChart_mem : cellChart 𝔰 l c ∈ GT l :=
  dite_mem.2 (by simp +contextual [↓floorWeyl_mem_floorGroup])
```
