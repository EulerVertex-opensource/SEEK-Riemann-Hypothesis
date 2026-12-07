---
type: definition
title: "Indicator of integral matrices with prescribed last column modulo $N$"
status: draft
depends_on: [grh_is_split_level_lift_fn, grh_is_split_level, grh_lift_integral_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.lastColDatum"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "132-132"
  statement_hash: "1f1a331c23b1"
  proof_hash: "fc52a81c1eae"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a CM type, let $`P`$ be a finite set of finite places of $`E`$, let $`N`$ be a prime, and assume that $`(P,N)`$ is a [split level](grh_is_split_level.md), with split-level data $`\Lambda`$. This says that $`P`$ is disjoint from its conjugate, each $`w\in P`$ has norm $`N`$ and uniformiser $`N`$, and the places dividing $`N`$ are exactly those in $`P\cup\overline P`$. Let $`n`$ and $`n'`$ be finite index sets. Let $`E_P=\prod_{w\in P}E_w`$ be the product of the completions at the places of $`P`$, and let $`\mathcal O_P`$ be its integral subring. Let $`\mathrm{red}_\Lambda\colon\mathcal O_P\to(\mathbb Z/N\mathbb Z)^P`$ be the ring map that reduces each component to its residue field, identified with $`\mathbb Z/N\mathbb Z`$.

For $`y\colon n'\to(\mathbb Z/N\mathbb Z)^P`$, we write $`\mathbf 1^{\mathrm{col}}_y`$ for the function $`\mathrm{Mat}_{n'\times(n\sqcup\{*\})}(E_P)\to\mathbb C`$ taking the following values at a matrix $`S`$.

- If every entry of $`S`$ lies in $`\mathcal O_P`$, put $`T=\mathrm{red}_\Lambda(S)`$, applied entrywise, a matrix over $`(\mathbb Z/N\mathbb Z)^P`$. Then $`\mathbf 1^{\mathrm{col}}_y(S)=1`$ if the column $`T_{\cdot,*}`$ of $`T`$ indexed by $`*`$ equals $`y`$ as a function $`n'\to(\mathbb Z/N\mathbb Z)^P`$, and $`\mathbf 1^{\mathrm{col}}_y(S)=0`$ otherwise.
- If some entry of $`S`$ is not in $`\mathcal O_P`$, then $`\mathbf 1^{\mathrm{col}}_y(S)=0`$.

Equivalently, $`\mathbf 1^{\mathrm{col}}_y=\mathrm{infl}_\Lambda(f_y)`$, where $`f_y(T)=1`$ if $`T_{\cdot,*}=y`$ and $`f_y(T)=0`$ otherwise. Here the [inflation](grh_is_split_level_lift_fn.md) $`\mathrm{infl}_\Lambda`$ is the [lift by zero outside the subring](grh_lift_integral_fn.md) $`\mathrm{infl}_\pi`$ for $`\pi=\mathrm{red}_\Lambda`$, which sends a function $`f`$ on matrices over $`(\mathbb Z/N\mathbb Z)^P`$ to $`S\mapsto f(\mathrm{red}_\Lambda(S))`$ for $`S`$ integral and to $`0`$ otherwise. It is the indicator of the set of $`S`$ that are integral and whose last column is congruent to $`y`$ modulo $`N`$. The first $`n`$ columns are only required to be integral, with no congruence condition. The values $`1`$ and $`0`$ are complex numbers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L132-L132)

```lean
/-- The indicator function, on matrices S over ∏_{w∈P} E_w, of those S that are integral with
last column congruent to y modulo N. -/
def lastColDatum y := Λ.liftFn fun T : Matrix n' (n ⊕ _) _ ↦ ite (Tᵀ (.inr ()) = y) 1 0
```
