---
type: definition
title: "Inverse diagonal matrix at the split level"
status: draft
depends_on: [grh_is_split_level_diag_n, grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.diagNInv"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "87-87"
  statement_hash: "d280b11a97bf"
  proof_hash: "57c4a4486712"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`P`$ be a finite set of finite places of $`E`$, let $`N\in\mathbb N`$ be prime, and let $`n`$ be a finite index set. Assume that $`(P,N)`$ is a [split level](grh_is_split_level.md), with split-level data $`\Lambda`$. This means that for every $`w\in P`$, its conjugate $`\bar w`$ lies outside $`P`$, its residue field has cardinality $`N`$, and the local multiplicative valuation satisfies $`v_w(N)=\exp(-1)`$. It also means that for every finite place $`w`$, the prime ideal corresponding to $`w`$ contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

For each $`w\in P`$, write $`E_w`$ for the completion of $`E`$ at $`w`$, and put $`R=\prod_{w\in P}E_w`$. We write $`u_0=\mathrm{diag}(1_n,N_P)^{-1}`$ for the inverse in $`\mathrm{GL}_{n\sqcup\{*\}}(R)`$ of the [diagonal matrix](grh_is_split_level_diag_n.md) $`\mathrm{diag}(1_n,N_P)`$ with $`N`$ at the places of $`P`$, where $`*`$ is the extra index. Its component $`u_{0,w}`$ at every $`w\in P`$ has entries

```math
(u_{0,w})_{ij}=\begin{cases}
1 & i=j\in n,\\
(N\cdot 1_{E_w})^{-1} & i=j=*,\\
0 & i\ne j,
\end{cases}
\qquad i,j\in n\sqcup\{*\}.
```

The inverse of $`N\cdot 1_{E_w}`$ exists since $`E_w`$ has characteristic zero and $`N`$ is prime. The set of selected places in $`\mathrm{diag}(1_n,N_S)`$ is specialized to $`S=P`$, so the formula applies at every factor. When $`P`$ is empty, the empty product ring has one element and the general linear group has a unique element.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L87-L87)

```lean
/-- The invertible matrix u₀ of rank n + 1 over ∏_{w∈P} E_w that is diag(1, …, 1, N⁻¹) at every
place of P. -/
abbrev diagNInv := (Λ.diagN n P)⁻¹
```
