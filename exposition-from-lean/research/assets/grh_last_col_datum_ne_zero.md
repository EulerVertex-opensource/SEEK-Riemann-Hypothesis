---
type: lemma
title: "Nonvanishing of the last-column indicator on the split-level mirabolic subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_mirabolic, grh_last_col_datum, grh_is_split_level, grh_is_split_level_reduction, grh_is_split_level_lift_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.lastColDatum_ne_zero"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "170-171"
  statement_hash: "210fb6c13d5c"
  proof_hash: "635d0371602f"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`n`$ be a finite index set, let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Assume that $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md), with split-level data $`\Lambda`$. Thus for every $`w\in P`$, the conjugate place $`\bar w`$ lies outside $`P`$, the residue field at $`w`$ has cardinality $`N`$, and $`v_w(N)=\exp(-1)`$ in multiplicative valuation notation. For every finite place $`w`$ of $`E`$, the prime ideal corresponding to $`w`$ contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Put $`I=n\sqcup\{*\}`$, $`E_P=\prod_{w\in P}E_w`$, $`\mathcal O_P=\prod_{w\in P}\mathcal O_{E_w}`$, and $`R=\prod_{w\in P}\mathbb Z/N\mathbb Z`$. Let $`\mathrm{red}_\Lambda\colon\mathcal O_P\to R`$ be the [componentwise residue reduction](../definitions/grh_is_split_level_reduction.md) using the residue-field identifications with $`\mathbb Z/N\mathbb Z`$, and let $`e_*\in R^I`$ have entry $`1_R`$ at $`*`$ and $`0_R`$ elsewhere. For $`M\in\mathrm{Mat}_{I\times I}(E_P)`$, let $`\mathbf 1^{\mathrm{col}}_{e_*}(M)\in\mathbb C`$ be the [indicator](../definitions/grh_last_col_datum.md) that is $`1`$ if all entries of $`M`$ lie in $`\mathcal O_P`$ and its last column reduces to $`e_*`$, and $`0`$ otherwise.

For every $`g\in\mathrm{GL}_I(E_P)`$, if $`g`$ belongs to the split-level [mirabolic subgroup](../definitions/grh_mirabolic.md) $`K_1(N)`$, then $`\mathbf 1^{\mathrm{col}}_{e_*}(g)\ne 0`$, where the indicator is evaluated on the underlying matrix of $`g`$. Here $`K_1(N)`$ is the image in $`\mathrm{GL}_I(E_P)`$ of the matrices in $`\mathrm{GL}_I(\mathcal O_P)`$ whose entrywise reductions fix $`e_*`$.

## Proof

Suppose $`g\in K_1(N)`$. By the definition of $`K_1(N)`$ as an image and an inverse image, there is an $`h\in\mathrm{GL}_I(\mathcal O_P)`$ whose image under the inclusion $`\mathrm{GL}_I(\mathcal O_P)\subseteq\mathrm{GL}_I(E_P)`$ is $`g`$ and whose entrywise reduction $`\mathrm{red}_\Lambda(h)`$ fixes $`e_*`$. The inclusion applies $`\mathcal O_P\hookrightarrow E_P`$ entrywise, so every entry of the underlying matrix of $`g`$ lies in $`\mathcal O_P`$. Its entrywise reduction is the underlying matrix $`\bar h`$ of $`\mathrm{red}_\Lambda(h)`$.

The stabilizer condition gives $`\bar h e_*=e_*`$. For each $`i\in I`$, matrix–vector multiplication gives

```math
(\bar h e_*)_i=\sum_{j\in I}\bar h_{ij}(e_*)_j=\bar h_{i*},
```

because the factors $`(e_*)_j`$ are zero for $`j\ne *`$ and $`(e_*)_*=1_R`$. Thus the last column of the reduction of $`g`$ is $`e_*`$. Both conditions in the definition of $`\mathbf 1^{\mathrm{col}}_{e_*}`$ now hold. By the defining formula of the [split-level lift](../definitions/grh_is_split_level_lift_fn.md) $`\mathrm{infl}_\Lambda`$, of which $`\mathbf 1^{\mathrm{col}}_{e_*}`$ is a value, its value on the underlying matrix of $`g`$ is $`1\in\mathbb C`$, which is nonzero. The calculation also holds when $`n`$ or $`P`$ is empty. In particular, nonvanishing is asserted for the complex indicator value.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L170-L171)

```lean
lemma lastColDatum_ne_zero {g} : g ∈ Λ.mirabolic (n := n) → lastColDatum lastBasisVector g.1 ≠ 0 :=
  (·.rec (by aesop))
```
