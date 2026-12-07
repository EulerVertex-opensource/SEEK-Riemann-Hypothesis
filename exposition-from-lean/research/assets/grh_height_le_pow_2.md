---
type: lemma
title: "Height bound for a natural power"
status: draft
source:
  kind: note
depends_on: [grh_height_le_prod]
uses_definitions: [grh_height_le, grh_prime_padic_iso]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HeightLe.pow"
  module: "New.Heights.Heights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/Heights.lean"
  lines: "59-60"
  statement_hash: "f8e39fd6cfca"
  proof_hash: "d65b533b0b4e"
---

## Statement

Let $`\mathcal I`$ be the [set of pairs](../definitions/grh_prime_padic_iso.md) $`(\ell,\iota)`$ where $`\ell`$ is a natural prime and $`\iota:\mathbb C\cong\overline{\mathbb Q}_\ell`$ is a field isomorphism. For $`c\in\mathbb R`$ and $`y:\mathcal I\to\mathbb C`$, say that $`y`$ has [height at most](../definitions/grh_height_le.md) $`c`$ if there exist $`H\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$, and $`e:\mathbb N\to\mathbb R`$ such that
```math
|\sigma(H)|\le \exp(\alpha)\qquad\text{for every field automorphism }\sigma:\mathbb C\cong\mathbb C,
```
```math
\|\iota(Hy(\ell,\iota))\|\le \exp(e(\ell))\qquad\text{for every }(\ell,\iota)\in \mathcal I,
```
and, for all sufficiently large $`M\in\mathbb N`$,
```math
\alpha+\sum_{\substack{\ell< M\\\ell\text{ prime}}}e(\ell)\le c.
```
Here the norm in the second inequality is the norm on $`\overline{\mathbb Q}_\ell`$.

For every $`c\in\mathbb R`$ and $`y:\mathcal I\to\mathbb C`$, if $`y`$ has height at most $`c`$, then for every $`n\in\mathbb N`$,
```math
y^n\ \text{has height at most}\ nc,
```
where $`n`$ is viewed as a real number in $`nc`$ and $`y^n`$ denotes the pointwise power $`(y^n)(\ell,\iota)=y(\ell,\iota)^n`$. This includes $`n=0`$, for which $`y^0`$ is the constant family $`1`$.

## Proof

Fix $`c`$ and $`y`$ such that $`y`$ has height at most $`c`$, and fix $`n\in\mathbb N`$. Let $`s=\{k\in\mathbb N:k< n\}`$. For every $`k\in s`$, assign the same bound $`c`$ and the same family $`y`$; the required height hypothesis is precisely the assumption on $`y`$.

Since [height bounds add under finite pointwise products](grh_height_le_prod.md),
```math
\prod_{k\in s}y\ \text{has height at most}\ \sum_{k\in s}c.
```
The set $`s`$ has exactly $`n`$ elements, so its sum of the constant $`c`$ equals $`nc`$. Multiplication of families is pointwise; hence at every $`(\ell,\iota)\in \mathcal I`$,
```math
\left(\prod_{k\in s}y\right)(\ell,\iota)
=\prod_{k\in s}y(\ell,\iota)
=y(\ell,\iota)^n.
```
Thus the product family is $`y^n`$, and substitution yields the claimed height bound. When $`n=0`$, the sum is the empty sum $`0`$ and the product is the constant family $`1`$; the product bound applies to this empty index set as well, so the same argument covers that case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/Heights.lean#L59-L60)

```lean
lemma HeightLe.pow (h : HeightLe c y) (n : ℕ) : HeightLe (n * c) (y ^ n) := by
  simpa using prod (s := Iio n) fun _ _ ↦ h
```
