---
type: definition
title: "The tautological splitting of the sum of hyperbolic planes and a pointed Hermitian space"
status: draft
depends_on: [grh_hyp_sum, grh_weil_data, grh_space_2, grh_splitting]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "removePlanes"
  module: "Lib.Weil.MixedModel.AdaptedSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdaptedSplitting.lean"
  lines: "93-94"
  statement_hash: "2f965dfe7637"
  proof_hash: "87c3cfb884a9"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ and $`p`$ be finite index sets, let $`\sigma\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,\sigma)`$. Thus $`V`$ has a Gram matrix $`J_V`$ over $`E`$ indexed by $`n`$ and a point $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x_V^{\mathrm H}(J_V)_{\mathbb A_E}x_V`$ is $`\mathrm{diag}(\sigma)`$ at every infinite place and the identity at the finite places. Here $`(J_V)_{\mathbb A_E}`$ uses the entrywise adelic embedding determined by the chosen embeddings, and $`\mathrm H`$ denotes conjugate transpose.

Set $`W=\mathbb H_p\oplus V`$, the [orthogonal sum](grh_hyp_sum.md) of the hyperbolic space indexed by $`p\sqcup p`$ and $`V`$. Its index set is $`m=(p\sqcup p)\sqcup n`$, with signs $`+1`$, $`-1`$, and $`\sigma`$ on the three blocks. In this order its Gram matrix is

```math
J_W=\begin{pmatrix}0&I_p&0\\ I_p&0&0\\ 0&0&J_V\end{pmatrix}.
```

We write $`s^{\mathrm{taut}}_{p,V}`$ for the tautological splitting, the element of $`\mathrm{Spl}_p(W,V)`$ (the [splittings](grh_splitting.md) of $`W`$ over $`V`$ indexed by $`p`$) whose matrices are

```math
k=\begin{pmatrix}0\\ I_p\\ 0\end{pmatrix},\qquad
l=\begin{pmatrix}I_p\\ 0\\ 0\end{pmatrix},\qquad
i=\begin{pmatrix}0\\ 0\\ I_n\end{pmatrix}.
```

The matrices $`k,l`$ have row index set $`m`$ and column index set $`p`$, while $`i`$ has row index set $`m`$ and column index set $`n`$. All entries are in $`E`$, and each zero block has the dimensions determined by its row and column index sets. The required Gram identities are

```math
\begin{aligned}
k^{\mathrm H}J_Wk&=0, & l^{\mathrm H}J_Wl&=0, & l^{\mathrm H}J_Wk&=I_p,\\
i^{\mathrm H}J_Wi&=J_V, & i^{\mathrm H}J_Wk&=0, & i^{\mathrm H}J_Wl&=0.
\end{aligned}
```

These identities follow because $`J_Wk=l`$, $`J_Wl=k`$, and $`J_Wi=iJ_V`$, and the three coordinate inclusions have disjoint row blocks with identity matrices on their own blocks. The required cardinality identity is $`|m|=|n|+2|p|`$, from the disjoint-union indexing. Both index sets may be empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdaptedSplitting.lean#L93-L94)

```lean
/-- The tautological splitting over V of the sum of p hyperbolic planes and V. -/
noncomputable def removePlanes : (hypSum p V).Splitting V p := by
  use (fromRows 0 1).fromRows 0, (fromRows 1 0).fromRows 0, fromRows 0 1 <;> simp +arith [hypSum]
```
