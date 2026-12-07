---
type: definition
title: "Index set of a grid node"
status: draft
depends_on: [grh_block_index, grh_row_index, grh_data_t, grh_parameters_2, grh_data_2, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.GridIndex"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "18-19"
  statement_hash: "f93d727c28e5"
  proof_hash: "74d653e078f9"
uses_definitions: []
---

## Statement

Fix [admissible parameters](grh_parameters_2.md) $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, a Boolean flag $`z`$, and natural numbers $`i,j`$. Let $`\varepsilon=0`$ if $`z`$ is false and $`\varepsilon=1`$ if $`z`$ is true, and let $`t=5r`$ be the [parameter](grh_data_t.md) $`t`$ of $`D`$, where $`r`$ is its row rank. We write $`I_z(i,j)`$ for the index set of the grid node $`(z,i,j)`$: the set obtained by three successive block extensions of the [row index set](grh_row_index.md) $`I_Y`$, the basis index set of $`Y_0`$, that is, the [Bessel basis index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ of the shape of $`D`$ ($`\varrho`$ indices $`e_k`$, the basis indices of $`X_0`$, the index of the middle vector, and $`\varrho`$ indices $`e^*_k`$). The middle-vector index belongs to $`I_Y`$ for both values of the flag. The first block extension adjoins a separate point exactly when $`z`$ is true. Precisely,

```math
I_z(i,j)=\Bigl(\bigl(I_Y\sqcup\{*\}^{\sqcup\varepsilon}\bigr)\sqcup\mathrm{Fin}(t+\varepsilon)^{\sqcup i}\Bigr)\sqcup\mathrm{Fin}(t-\varepsilon)^{\sqcup j},
```

with natural-number subtraction in $`t-\varepsilon`$. Here $`\{*\}`$ is a one-point set, $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, and $`S\sqcup T^{\sqcup n}`$ is [the set](grh_block_index.md) $`S`$ with $`n`$ copies of $`T`$ adjoined: $`S\sqcup T^{\sqcup 0}=S`$ and $`S\sqcup T^{\sqcup(n+1)}=(S\sqcup T^{\sqcup n})\sqcup T`$. Hence $`I_z(i,j)`$ is $`I_Y`$, then $`\varepsilon`$ copies of a point, then $`i`$ copies of $`\mathrm{Fin}(t+\varepsilon)`$, then $`j`$ copies of $`\mathrm{Fin}(t-\varepsilon)`$, joined by nested disjoint unions. It is a finite set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L18-L19)

```lean
/-- The index set of the node (i, j): of V_{i,j}, rank r + (i+j)t, for z false; of Z_{j,i}, rank
r + 1 + i(t+1) + j(t−1), for z true. -/
protected def GridIndex j := BlockIndex (BlockIndex (BlockIndex D.RowIndex Unit z.toNat)
  (Fin (D.t + z.toNat)) i) (Fin (D.t - z.toNat)) j deriving Fintype
```
