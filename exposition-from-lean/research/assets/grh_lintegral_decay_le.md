---
type: lemma
title: "Upper bound for the nonnegative integral of matrix norm decay"
status: draft
source:
  kind: note
depends_on: [grh_integral_decay_le]
uses_definitions: [grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lintegral_decay_le"
  module: "Lib.DiscreteSeries.Haar.RegularRepL2"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/RegularRepL2.lean"
  lines: "74-77"
  statement_hash: "11ed2b5fe2fd"
  proof_hash: "79e02c2fcf95"
---

## Statement

Let $`n`$ be a finite index type and let $`J\in M_n(\mathbb C)`$ satisfy $`J^*=J`$ and $`J^2=I`$. Write $`U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$, and use the $`\ell^2`$ operator norm on the underlying matrices. Let $`S`$ be a group with a measurable structure for which multiplication is measurable, and let $`\nu`$ be a right-invariant measure on $`S`$. Let $`j:S\to U(J)`$ be a group homomorphism. Equip $`S`$ with a topology for which $`\nu`$ is finite on compact sets, and assume that $`j`$ is a proper map. Assume that the measurable structure of $`S`$ is its Borel structure and that $`n`$ is nonempty. If $`c\in\mathbb N`$ satisfies $`8|n|^2< c`$, then for every $`y\in U(J)`$,

```math
\int_S \left(\frac{2}{\|j(s)y\|}\right)^c\,d\nu(s)
\le 16^c\,\nu\bigl(\{s\in S:\|j(s)-I\|\le 1\}\bigr).
```

The integral and the inequality are in $`[0,\infty]`$; the integrand is a nonnegative real number viewed in $`[0,\infty]`$.

## Proof

Fix $`y\in U(J)`$ and put $`f(s)=(2/\|j(s)y\|)^c`$ and $`B=\{s\in S:\|j(s)-I\|\le 1\}`$. Every $`j(s)y`$ is invertible and, since $`n`$ is nonempty, its matrix is nonzero. Its operator norm is therefore positive, so $`f(s)\ge 0`$ for every $`s`$.

By the [integrability and uniform bound for inverse powers of the operator norm](grh_integral_decay_le.md), the function $`f`$ is integrable with respect to $`\nu`$, and its real integral satisfies

```math
\int_S f\,d\nu\le 16^c\,\nu_{\mathbb R}(B),
```

where $`\nu_{\mathbb R}(B)`$ is $`\nu(B)`$ as a real number, taken to be $`0`$ if $`\nu(B)=\infty`$.

Integrability gives almost-everywhere strong measurability, and pointwise nonnegativity gives almost-everywhere nonnegativity. Thus the nonnegative integral of $`f`$, viewed in $`[0,\infty]`$, equals the real integral $`\int_S f\,d\nu`$ viewed in $`[0,\infty]`$. By monotonicity this is at most $`16^c\,\nu_{\mathbb R}(B)`$ viewed in $`[0,\infty]`$.

The metric on $`U(J)`$ is induced by the operator norm on $`M_n(\mathbb C)`$. Its image in matrix space is the closed set defined by $`g^*Jg=J`$: the map $`g\mapsto g^*Jg`$ is continuous, and every solution is invertible since $`(Jg^*J)g=J^2=I`$. The ambient closed unit ball about $`I`$ is compact because the matrix space is finite-dimensional. Its intersection with $`U(J)`$ is therefore compact, and its preimage $`B`$ under $`j`$ is compact by properness. Since $`\nu`$ is finite on compact sets, $`\nu(B)<\infty`$. Thus $`\nu_{\mathbb R}(B)`$ viewed in $`[0,\infty]`$ equals $`\nu(B)`$ by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Since $`16^c\ge 0`$ and $`\nu_{\mathbb R}(B)\ge 0`$, their product viewed in $`[0,\infty]`$ is $`16^c\,\nu(B)`$. This is the stated bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/RegularRepL2.lean#L74-L77)

```lean
lemma lintegral_decay_le y : ∫⁻ s, .ofReal ((2 / ‖(j s * y).1.1‖) ^ c) ∂ν ≤ .ofReal (16 ^ c) * ν
    {s | ‖(j s).1.1 - 1‖ ≤ 1} := (integral_decay_le ν hj hc y).rec (by grw [←
 ofReal_integral_eq_lintegral_ofReal · (.of_forall
  _), ·] <;> simp [measure_ball_ne_top_of_isProperMap, *, field])
```
