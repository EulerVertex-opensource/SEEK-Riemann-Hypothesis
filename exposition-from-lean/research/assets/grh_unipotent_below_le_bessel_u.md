---
type: lemma
title: "The unipotent subgroup below a floor lies in the Bessel unipotent subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_fi_level, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unipotentBelow_le_besselU"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "124-124"
  statement_hash: "8dae62b28c2d"
  proof_hash: "65466fc40e58"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{\ast\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup(M\sqcup\{0,\ldots,\varrho-1\})`$. Let $`T`$ be any $`M\times M`$ matrix over $`A`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md), with middle block $`T`$, identity blocks pairing the two outer summands, and all other blocks zero. Put $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ denotes conjugate transpose.

Let $`\mathrm{lev}`$ be the [level function](../definitions/grh_fi_level.md) on $`I`$. It equals $`a`$ on the first summand, $`\varrho`$ on the middle summand, and $`2\varrho-a`$ on the last summand. For $`l\in\mathbb N`$, the level function $`L_l`$ for $`\mathcal N_{< l}`$ equals $`\varrho`$ throughout the middle summand. On either outer summand it equals $`\mathrm{lev}(a)`$ if $`a< l`$ and $`\varrho`$ otherwise. For a level function $`K`$, the corresponding subgroup consists of the matrices $`g\in U(J_T)`$ with $`g_{ij}=\delta_{ij}`$ whenever $`K(i)\ge K(j)`$, where $`\delta_{ij}`$ is the corresponding entry of the identity matrix. Then for every $`l\in\mathbb N`$,

```math
\mathcal N_{< l}\le\mathsf U
```

as subgroups of $`U(J_T)`$, with the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ defined by the levels $`\mathrm{lev}`$.

## Proof

With $`m=\min(l,\varrho)`$, we have $`L_l=F\circ\mathrm{lev}`$, where $`F`$ sends the interval $`[m,2\varrho-m]`$ to $`\varrho`$ and fixes all other values. Since $`F`$ is nondecreasing, $`\mathrm{lev}(i)\ge\mathrm{lev}(j)`$ implies $`L_l(i)\ge L_l(j)`$. So every identity entry required for $`\mathsf U`$ is among those required for $`\mathcal N_{< l}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L124-L124)

```lean
lemma unipotentBelow_le_besselU : unipotentBelow l ≤ T.besselU := by grind
```
