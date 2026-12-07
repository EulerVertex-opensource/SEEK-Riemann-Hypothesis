---
type: definition
title: "The floor unipotent subgroup"
status: draft
depends_on: [grh_shape_2, grh_middle_index, grh_bessel_index, grh_split_gram, grh_floor_of, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorUnipotent"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "74-74"
  statement_hash: "895eef29e8d9"
  proof_hash: "252ece222816"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is a distinguished index. Write $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$ for the [middle index set](grh_middle_index.md) and $`I=I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(I_{\mathrm{mid}}\sqcup\{0,\ldots,\varrho-1\})`$ for the [Bessel index set](grh_bessel_index.md). Label the indices in the first and last summands by $`e_{a+1}`$ and $`e^*_{a+1}`$, respectively, for $`0\le a<\varrho`$. Let $`T`$ be any $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$, and let $`J_T`$ be the [split Gram matrix](grh_split_gram.md) on $`I`$ with middle block $`T`$ and identity blocks pairing the first and last summands. The ambient group is $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^{*}J_Tg=J_T\}`$, where $`g^{*}`$ denotes the conjugate transpose.

The [floor](grh_floor_of.md) $`\mathrm{fl}`$ and the [level](grh_fi_level.md) $`d`$ on $`I`$ are given by

```math
\begin{array}{c|cc}
i & \mathrm{fl}(i) & d(i) \\ \hline
e_{a+1} & a & a \\
e^*_{a+1} & a & 2\varrho-a \\
z & \varrho & \varrho \\
j\in\kappa & \varrho+1 & \varrho
\end{array}
```

The subtraction in $`2\varrho-a`$ is natural-number subtraction, which agrees with ordinary subtraction for $`0\le a<\varrho`$. For every $`m\in\mathbb N`$, define $`d_m(i)=d(i)`$ when $`\mathrm{fl}(i)< m`$ and $`d_m(i)=\varrho`$ otherwise. Write $`\delta_{ij}`$ for the $`(i,j)`$ entry of the identity matrix over $`A`$. Define $`H_m`$ to be the subgroup of $`U(J_T)`$ consisting of matrices $`g`$ for which $`g_{ij}=\delta_{ij}`$ for every $`i,j\in I`$ with $`\mathrm{fl}(j)< m`$. Define $`\mathcal N_{< m}`$ to be the subgroup of $`U(J_T)`$ consisting of matrices $`g`$ for which $`g_{ij}=\delta_{ij}`$ for every $`i,j\in I`$ with $`d_m(i)\ge d_m(j)`$. The latter condition gives block upper triangular matrices with identity diagonal blocks when the blocks are ordered by increasing $`d_m`$.

For every $`l\in\mathbb N`$, we write $`\mathcal N_l`$ for the floor unipotent subgroup, the intersection inside $`U(J_T)`$

```math
\mathcal N_l=H_l\cap\mathcal N_{< l+1}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L74-L74)

```lean
/-- The group 𝒩_l = H_l ∩ 𝒩_{<l+1}, where H_l = U(V_l). -/
def floorUnipotent := T.GT l ⊓ T.unipotentBelow (l + 1)
```
