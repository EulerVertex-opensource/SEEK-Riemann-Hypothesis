---
type: lemma
title: "Height bounds add under finite pointwise products"
status: draft
source:
  kind: note
depends_on: [grh_height_le_mul, grh_of_le]
uses_definitions: [grh_height_le, grh_prime_padic_iso]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HeightLe.prod"
  module: "New.Heights.Heights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/Heights.lean"
  lines: "54-55"
  statement_hash: "1f91b5b70afa"
  proof_hash: "37819c5adce7"
---

## Statement

Let $`J`$ be any set, let $`s\subseteq J`$ be a finite set, and let $`c:J\to\mathbb R`$ and $`y:J\to(\mathcal I\to\mathbb C)`$, where
```math
\mathcal I=\{(\ell,\iota):\ell\text{ is a natural-number prime},\ \iota:\mathbb C\simeq\overline{\mathbb Q}_{\ell}\text{ is a field isomorphism}\}
```
is the [set of prime-indexed isomorphisms](../definitions/grh_prime_padic_iso.md). For $`b\in\mathbb R`$ and $`z:\mathcal I\to\mathbb C`$, say that $`z`$ has [height at most](../definitions/grh_height_le.md) $`b`$ if there exist $`H\in\mathbb C`$, $`\alpha\in\mathbb R`$, and $`e:\mathbb N\to\mathbb R`$ such that $`H\ne0`$,
```math
|\sigma(H)|\le \exp(\alpha)\quad\text{for every field automorphism }\sigma:\mathbb C\simeq\mathbb C,
```
```math
\|\iota(H z(\ell,\iota))\|_{\ell}\le\exp(e(\ell))\quad\text{for every }(\ell,\iota)\in \mathcal I,
```
and, for all sufficiently large $`M\in\mathbb N`$,
```math
\alpha+\sum_{\substack{\ell< M\\\ell\text{ prime}}}e(\ell)\le b.
```
Here $`\|\cdot\|_{\ell}`$ is the norm on the fixed algebraic closure $`\overline{\mathbb Q}_\ell`$.

If $`y(i)`$ has height at most $`c(i)`$ for every $`i\in s`$, then
```math
u\mapsto\prod_{i\in s}y(i)(u)\ \text{has height at most}\ \sum_{i\in s}c(i).
```
The product is pointwise; an empty sum is $`0`$ and an empty product is the constant family $`1`$.

## Proof

First, the constant family $`1`$ has height at most $`0`$: choose $`H=1`$, $`\alpha=0`$, and $`e(\ell)=0`$ for every natural number $`\ell`$. Every field isomorphism preserves $`1`$, whose norm is $`1=\exp(0)`$, and every required finite sum is zero. This is also the case $`e=0`$ of the [height bound from primewise norm estimates](grh_of_le.md).

We recall why the height bound is [subadditive under pointwise multiplication](grh_height_le_mul.md). Suppose $`(H,\alpha,e)`$ witnesses that $`z`$ has height at most $`b`$ and $`(K,\beta,f)`$ witnesses that $`w`$ has height at most $`d`$. Use $`(HK,\alpha+\beta,e+f)`$ for the pointwise product $`zw`$. The auxiliary number $`HK`$ is nonzero. Multiplicativity of field isomorphisms and norms, together with the addition formula for the exponential, gives
```math
|\sigma(HK)|=|\sigma(H)|\,|\sigma(K)|\le\exp(\alpha+\beta)
```
and, for $`u=(\ell,\iota)\in \mathcal I`$,
```math
\|\iota(HKz(u)w(u))\|_{\ell}
=\|\iota(Hz(u))\|_{\ell}\,\|\iota(Kw(u))\|_{\ell}
\le\exp(e(\ell)+f(\ell)).
```
These inequalities may be multiplied because norms and exponentials are nonnegative. Beyond both thresholds for the original eventual inequalities, finite-sum additivity yields
```math
\alpha+\beta+\sum_{\substack{\ell< M\\\ell\text{ prime}}}(e(\ell)+f(\ell))
=\left(\alpha+\sum_{\substack{\ell< M\\\ell\text{ prime}}}e(\ell)\right)
+\left(\beta+\sum_{\substack{\ell< M\\\ell\text{ prime}}}f(\ell)\right)
\le b+d.
```
Thus $`zw`$ has height at most $`b+d`$.

Now induct on the finite set $`s`$. The empty case is the constant-family calculation above. For the induction step, write $`s=\{a\}\cup t`$ with $`a\notin t`$. The hypothesis says that $`y(a)`$ has height at most $`c(a)`$, and its restriction to $`t`$, together with the induction hypothesis, gives
```math
\prod_{i\in t}y(i)\ \text{has height at most}\ \sum_{i\in t}c(i).
```
Subadditivity under multiplication gives the bound $`c(a)+\sum_{i\in t}c(i)`$ for the family $`y(a)\prod_{i\in t}y(i)`$. Since $`a\notin t`$, these are exactly the sum and pointwise product over $`s`$. This proves the assertion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/Heights.lean#L54-L55)

```lean
lemma HeightLe.prod {ι s} {c y : ι → _} (h : ∀ i ∈ s, HeightLe (c i) (y i)) : HeightLe (∑ i ∈ s,
  c i) (∏ i ∈ s, y i) := by induction s using cons_induction <;> simp_all [mul, @of_le _ _ 0]
```
