---
type: lemma
title: "Leibniz rule for skewing by a cuspidal Hall function"
status: draft
source:
  kind: note
depends_on: [grh_block_average_mul, grh_rank_inner_mul_of_is_cuspidal]
uses_definitions: [grh_hall_skew, grh_fin_mean, grh_hall, grh_block_average, grh_hall_is_cuspidal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.skew_mul"
  module: "Lib.LocalGL.Green.CuspidalFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalFunction.lean"
  lines: "41-43"
  statement_hash: "0d86dc051e4c"
  proof_hash: "ad7d75babcaf"
---

## Statement

Let $`k`$ be a finite field, and let $`\mathrm{Hall}(k)`$ be the [complex-valued functions](../definitions/grh_hall.md) on similarity classes of square matrices over $`k`$ of all sizes, including size zero. Write $`[g]`$ for the similarity class of an endomorphism $`g`$ of a finite-dimensional $`k`$-vector space $`V`$. Addition is pointwise, and the Hall product is

```math
(P*Q)([g])=\sum_{U\le V,\ gU\subseteq U} P([g|_U])\,Q([\bar g_{V/U}]),
```

where $`g|_U`$ is the restriction of $`g`$ to $`U`$ and $`\bar g_{V/U}`$ is the induced endomorphism on $`V/U`$. For $`a\in\mathrm{End}_k(V)`$ and $`b\in\mathrm{End}_k(W)`$, let the [block average](../definitions/grh_block_average.md) $`\mathrm{Av}P([a],[b])`$ be the mean of $`P([T_x])`$ over $`x\in\mathrm{Hom}_k(W,V)`$, where $`T_x(w,v)=(bw,xw+av)`$ on $`W\oplus V`$. Write $`c^{\perp}_dP`$ for the rank-$`d`$ [skew](../definitions/grh_hall_skew.md) of $`P`$ by $`c`$, given by

```math
(c^{\perp}_dP)([a])=\frac{1}{|\mathrm{GL}_d(k)|}\sum_{b\in\mathrm{GL}_d(k)}\overline{c([b])}\,\mathrm{Av}P([a],[b]).
```

Let $`F,H,c\in\mathrm{Hall}(k)`$ and $`d\in\mathbb N`$. Assume $`c`$ is [cuspidal](../definitions/grh_hall_is_cuspidal.md), meaning $`\mathrm{Av}c([a],[b])=0`$ whenever both diagonal blocks have positive dimension. If $`d\ne0`$, then

```math
c^{\perp}_d(F*H)=(c^{\perp}_dF)*H+F*(c^{\perp}_dH).
```

## Proof

For Hall functions $`p`$ and $`X`$, write $`\langle p,X\rangle_m`$ for the rank-$`m`$ pairing, the mean of $`\overline{p([b])}X([b])`$ over $`b\in\mathrm{GL}_m(k)`$. Write $`\mathbf 1`$ for the constant-one function, the function taking value $`1`$ in every size, and $`z`$ for the unique size-zero class. The group $`\mathrm{GL}_0(k)`$ consists of the unique automorphism of the zero vector space, so $`\langle \mathbf 1,X\rangle_0=X(z)`$. Also $`\mathrm{Av}P([a],z)=P([a])`$, since there is exactly one linear map from the zero space to the space of $`a`$, and the resulting block endomorphism has class $`[a]`$.

Fix $`g\in\mathrm{End}_k(V)`$. For each $`g`$-stable subspace $`U\le V`$, define Hall functions $`F_U`$ and $`H_U`$ by $`F_U(\beta)=\mathrm{Av}F([g|_U],\beta)`$ and $`H_U(\beta)=\mathrm{Av}H([\bar g_{V/U}],\beta)`$. The [Mackey formula for block averaging of a Hall product](grh_block_average_mul.md) gives

```math
\mathrm{Av}(F*H)([g],[b])=\sum_{U\le V,\ gU\subseteq U}(F_U*H_U)([b]).
```

Multiply by $`\overline{c([b])}`$ and take the mean over $`b\in\mathrm{GL}_d(k)`$. The stable subspaces form a finite set because $`V`$ is finite-dimensional over the finite field $`k`$. Distributing the weight over the sum and interchanging the two finite sums, since the finite mean commutes with finite sums, gives

```math
(c^{\perp}_d(F*H))([g])=\sum_{U\le V,\ gU\subseteq U} \langle c,F_U*H_U\rangle_d.
```

Under the given cuspidality and $`d\ne0`$ hypotheses, [pairing a Hall product with a cuspidal function](grh_rank_inner_mul_of_is_cuspidal.md) gives, for each $`U`$,

```math
\langle c,F_U*H_U\rangle_d=\langle c,F_U\rangle_d\langle \mathbf 1,H_U\rangle_0+\langle \mathbf 1,F_U\rangle_0\langle c,H_U\rangle_d.
```

By the skew definition, the two degree-$`d`$ means are $`(c^{\perp}_dF)([g|_U])`$ and $`(c^{\perp}_dH)([\bar g_{V/U}])`$. By the size-zero calculation, the two degree-zero means for $`F_U`$ and $`H_U`$ are $`F([g|_U])`$ and $`H([\bar g_{V/U}])`$, respectively. Substitution and the expression of the Hall product as a sum over invariant subspaces identify the sum of the first terms with $`((c^{\perp}_dF)*H)([g])`$ and the sum of the second terms with $`(F*(c^{\perp}_dH))([g])`$. This holds for every similarity class, so extensionality of complex-valued functions on similarity classes gives the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalFunction.lean#L41-L43)

```lean
lemma Hall.skew_mul : skew d c (F * H) = skew d c F * H + F * skew d c H := by
  ext; simp [mul_simClassOf]
  simp [blockAverage_mul, finMean_sum, @id (finMean _ = _) (rankInner_mul_of_isCuspidal hc hd)]
```
