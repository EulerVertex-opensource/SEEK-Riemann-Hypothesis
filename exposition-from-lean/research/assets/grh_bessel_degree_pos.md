---
type: lemma
title: "Positivity of the Bessel degree of a filling"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_degree, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_bessel_system]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselDegree_pos"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "273-273"
  statement_hash: "532b6f4891e2"
  proof_hash: "0421b5d4e0b0"
---

## Statement

Let $`E`$ be a field with a [CM type](../definitions/grh_cm_type_2.md), let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md), and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Then the [Bessel degree](../definitions/grh_bessel_degree.md) $`\deg S`$ is strictly positive:

```math
0 < \deg S.
```

Here $`\deg S=\prod_{v}\deg(S_v)`$, where $`S_v`$ is the local Bessel system of $`S`$ at $`v`$. The product runs over all infinite places $`v`$ of $`E`$, and each $`\deg(S_v)`$ is a real number.

## Proof

Write $`d_v := \deg(S_v)\in\mathbb{R}`$ for each infinite place $`v`$. By definition, $`\deg S=\prod_{v} d_v`$. The infinite places of $`E`$ form a finite set, so this is a finite product over all such $`v`$.

For each $`v`$, the local Bessel system $`S_v`$ is a [Bessel system](../definitions/grh_bessel_system.md), and its degree is positive, so $`0< d_v`$.

A finite product of strictly positive reals is strictly positive: if $`0< f(i)`$ for all $`i`$ in a finite set $`s`$, then $`0<\prod_{i\in s}f(i)`$. This holds in an ordered semiring with no zero divisors. It can also be proved by induction on $`s`$. The empty product is $`1>0`$. If $`0< P`$ and $`0< d`$, then $`0< P\cdot d`$.

Taking $`s`$ to be the set of all infinite places and $`f=d_\bullet`$, the hypothesis is $`\forall v,\ 0< d_v`$. The conclusion is $`0<\prod_v d_v=\deg S`$. $`\blacksquare`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L273-L273)

```lean
lemma besselDegree_pos : 0 < S.besselDegree := prod_pos fun _ _ ↦ (besselSys ..).deg_pos
```
