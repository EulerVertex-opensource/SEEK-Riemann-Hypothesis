---
type: lemma
title: "Equality of the floor-defined and Bessel unipotent subgroups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_bessel_u, grh_fi_level, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unipotentBelow_eq_besselU"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "122-122"
  statement_hash: "bc6a36edea2d"
  proof_hash: "55c9af478937"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$, and put $`M=\kappa\sqcup\{\ast\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`A`$. On the index set $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$, let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity blocks pairing the two outer summands. Write $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ is the conjugate transpose.

For a level map $`L:I\to\mathbb N`$, the associated block upper unitriangular subgroup of $`U(J_T)`$ consists of the matrices $`g\in U(J_T)`$ satisfying $`g_{ij}=\delta_{ij}`$ whenever $`L(i)\ge L(j)`$. The [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ uses the [level](../definitions/grh_fi_level.md) $`\mathrm{lev}`$, which takes the value $`a`$ at index $`a`$ in the first summand, $`\varrho`$ on $`M`$, and $`2\varrho-a`$ at index $`a`$ in the last summand. The subgroup $`\mathcal N_{< l}`$ uses the map $`\lambda_l`$ that takes the value $`\mathrm{lev}(i)`$ if $`\mathrm{fl}(i)< l`$ and $`\varrho`$ otherwise, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md). For every $`l\in\mathbb N`$ with $`\varrho\le l`$, one has $`\mathcal N_{< l}=\mathsf U`$ as subgroups of $`U(J_T)`$.

## Proof

If $`\varrho\le l`$, every outer index has floor $`a<\varrho\le l`$, so $`\lambda_l=\mathrm{lev}`$ there, and on $`M`$ both maps equal $`\varrho`$. Hence $`\lambda_l=\mathrm{lev}`$, and the two subgroups coincide.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L122-L122)

```lean
/-- For l ≥ ϱ, the block unitriangular group 𝒩_{<l} (`unipotentBelow`) equals the Bessel
unipotent group 𝖴. -/
lemma unipotentBelow_eq_besselU (h : 𝔰.ϱ ≤ l) : unipotentBelow l = T.besselU := by ext; grind
```
