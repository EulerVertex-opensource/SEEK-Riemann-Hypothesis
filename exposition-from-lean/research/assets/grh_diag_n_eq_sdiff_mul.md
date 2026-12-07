---
type: lemma
title: "Factorization of the split-level diagonal matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_split_level_diag_n, grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.diagN_eq_sdiff_mul"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "460-461"
  statement_hash: "875413d366d6"
  proof_hash: "05a2f1749712"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Assume that $`P`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$: for every $`w\in P`$, its conjugate $`\bar w`$ lies outside $`P`$, its residue field has cardinality $`N`$, and the multiplicative valuation of $`N`$ in the completion $`E_w`$ is $`\mathrm{exp}(-1)`$ in the valuation's value group. For every finite place $`w`$ of $`E`$, the image of $`N`$ in $`\mathcal O_E`$ belongs to the prime ideal corresponding to $`w`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Write $`\{\ast\}`$ for a singleton disjoint from $`n`$. For any finite set $`T`$ of finite places of $`E`$, let $`\mathrm{diag}(1_n,N_T)`$ be the [diagonal matrix](../definitions/grh_is_split_level_diag_n.md) in $`\mathrm{GL}_{n\sqcup\{\ast\}}(\prod_{w\in P}E_w)`$ whose component at each $`w\in P`$ has diagonal entries $`1`$ on $`n`$ and entry $`N`$ at $`\ast`$ if $`w\in T`$, or $`1`$ at $`\ast`$ otherwise. Then for every finite set $`S`$ of finite places of $`E`$,

```math
\mathrm{diag}(1_n,N_P)=\mathrm{diag}(1_n,N_{P\setminus S})\,\mathrm{diag}(1_n,N_S).
```

## Proof

Since $`N`$ is prime, it is nonzero. Each $`E_w`$ contains a copy of the number field $`E`$, so the image of $`N`$ is nonzero in $`E_w`$ and hence is a unit. Write $`R=\prod_{w\in P}E_w`$. By definition, the family of diagonal units defining $`\mathrm{diag}(1_n,N_T)`$ has value $`1`$ at every index in $`n`$ and has value $`u_T\in R^\times`$ at $`\ast`$, where $`u_T`$ has coordinates $`N`$ at $`w\in P\cap T`$ and $`1`$ at the other places of $`P`$. Here the family of local units is identified with a unit of $`R`$, with multiplication given coordinatewise.

Fix $`w\in P`$. If $`w\in S`$, then $`w\notin P\setminus S`$, so the $`w`$-coordinate of $`u_{P\setminus S}u_S`$ is $`1\cdot N`$. If $`w\notin S`$, then $`w\in P\setminus S`$, so that coordinate is $`N\cdot 1`$. In both cases it equals the $`w`$-coordinate of $`u_P`$. Thus $`u_{P\setminus S}u_S=u_P`$ by coordinatewise equality, which also applies to the empty product when $`P`$ is empty. At every index in $`n`$ the diagonal units multiply as $`1\cdot 1=1`$. The defining family for $`\mathrm{diag}(1_n,N_P)`$ is therefore the pointwise product of the families for $`\mathrm{diag}(1_n,N_{P\setminus S})`$ and $`\mathrm{diag}(1_n,N_S)`$. Applying the diagonal homomorphism $`u\mapsto\mathrm{diag}(u)`$, which is multiplicative, gives the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L460-L461)

```lean
/-- For any finite set S of places, the element diag(1, …, 1, N) at all places of P is the
product of its part at P ∖ S and its part at P ∩ S. -/
lemma diagN_eq_sdiff_mul S : h.diagN n P =
  diagN n (P \ S) * diagN n S := by simp_all [diagN, ← map_mul, Pi.mul_def]
```
