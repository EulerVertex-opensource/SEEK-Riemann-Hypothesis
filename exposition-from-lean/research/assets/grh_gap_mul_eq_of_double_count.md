---
type: lemma
title: "Comparison of two sample totals by double counting"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_sample_total]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsSampleTotal.mul_eq_of_double_count"
  module: "Lib.General.LinearAlgebra.SmoothMatrices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/SmoothMatrices.lean"
  lines: "74-84"
---

## Statement

Let $`P,Q,A,B`$ be sets, let $`M(x,z)\subseteq A`$ for $`x,z\in P`$ and $`N(y,y')\subseteq B`$ for $`y,y'\in Q`$, let $`F\colon P\to\mathbb C`$ and $`F'\colon Q\to\mathbb C`$, and let $`a,b,c,d\in\mathbb C`$. Assume that $`a`$ is a [sample total](../definitions/grh_is_sample_total.md) of $`F`$ for $`M`$ with constant $`c`$, and that $`b`$ is a sample total of $`F'`$ for $`N`$ with constant $`d`$. Let $`m\colon P\to Q`$ and $`S\subseteq P`$ satisfy:

1. $`x\in S`$ whenever $`F(x)\ne0`$;
2. $`F'(y)=F(x)`$ whenever $`x\in S`$, $`y\in Q`$ and $`N(y,m(x))\ne\varnothing`$;
3. for every $`y\in Q`$ with $`F'(y)\ne0`$ there are $`z\in P`$ and a map $`J\colon A\to B`$ such that, for every $`x\in P`$, $`J`$ maps $`M(x,z)`$ bijectively onto $`\{g\in N(y,m(x)) : x\in S\}`$.

Then $`bc=da`$.

## Proof

By the definition of a [sample total](../definitions/grh_is_sample_total.md), there are finitely supported weights $`w`$ on $`P`$ and $`w'`$ on $`Q`$ with $`a=\sum_xw(x)F(x)`$ and $`b=\sum_yw'(y)F'(y)`$. Call $`z\in P`$ admissible if $`M(x,z)=\varnothing`$ whenever $`F(x)=0`$, and similarly for $`y'\in Q`$ and $`N`$. Then $`\sum_xw(x)\#M(x,z)=c`$ for admissible $`z`$, and $`\sum_yw'(y)\#N(y,y')=d`$ for admissible $`y'`$.

First, if $`F(x)\ne0`$, then $`m(x)`$ is admissible. Indeed, $`x\in S`$ by condition 1, so every $`y`$ with $`N(y,m(x))\ne\varnothing`$ has $`F'(y)=F(x)\ne0`$ by condition 2. Hence

```math
da=\sum_{x}\sum_{y}w(x)w'(y)\,F(x)\,\#N(y,m(x)).
```

Next let $`F'(y)\ne0`$, and take $`z`$ and $`J`$ as in condition 3. If $`F(x)=0`$, the set $`\{g\in N(y,m(x)):x\in S\}`$ is empty: either $`x\notin S`$, or $`x\in S`$ and then $`N(y,m(x))=\varnothing`$, because condition 2 would otherwise give $`F'(y)=F(x)=0`$. Since $`J`$ maps $`M(x,z)`$ bijectively onto this set, $`M(x,z)=\varnothing`$, so $`z`$ is admissible. A bijection preserves the cardinality, with the convention that infinite sets count $`0`$, so $`c=\sum_xw(x)\,[x\in S]\,\#N(y,m(x))`$, where $`[x\in S]`$ is $`1`$ or $`0`$. Terms with $`F'(y)=0`$ vanish, so

```math
bc=\sum_{x}\sum_{y}w(x)w'(y)\,F'(y)\,[x\in S]\,\#N(y,m(x)).
```

The two double sums agree term by term. If $`N(y,m(x))=\varnothing`$, both terms vanish. Otherwise, if $`x\in S`$ then $`F'(y)=F(x)`$ by condition 2, and if $`x\notin S`$ then $`F(x)=0`$ by condition 1. Hence $`bc=da`$.

## Formalization

```lean
lemma IsSampleTotal.mul_eq_of_double_count {P Q A B c d a b M N F} F' (H :
  @IsSampleTotal P A M F c a) (H' : @IsSampleTotal Q B N F' d b)
  (m : _ → _) (S : Set _) (o : ∀ x, F x ≠ 0 → x ∈ S) (v : ∀ x ∈ S, ∀ y, ∀ g ∈ N y (m x), F' y = F x)
  (s : ∀ y, F' y ≠ 0 → ∃ z J, ∀ x, BijOn J (M x z) {g ∈ N y (m x) | x ∈ S}) : b * c = d * a :=
```
