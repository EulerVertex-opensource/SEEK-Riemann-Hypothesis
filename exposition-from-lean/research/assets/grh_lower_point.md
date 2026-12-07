---
type: lemma
title: "Clamping a pair’s point to the interval from one to its current point"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_pair, grh_data_t]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.Pair.lowerPoint"
  module: "New.Exchange.TriangleLevelExponent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleLevelExponent.lean"
  lines: "160-161"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$, let $`\Phi`$ be the set of infinite places of its field $`E`$, and let $`t`$ be the [parameter](../definitions/grh_data_t.md) $`t`$ of $`D`$. Let $`p=(\nu,c,\psi,z)`$ be an [automorphic character and index pair](../definitions/grh_data_pair.md) of $`D`$, and let $`j\in\mathbb N`$. Put

```math
z'=\max\bigl\{1,\min\{j,z\}\bigr\}\in\mathbb N.
```

Then $`1\le z'\le t`$ and $`z'\le c(v)`$ for every $`v\in\Phi`$, so that $`(\nu,c,\psi,z')`$ is again an [automorphic character and index pair](../definitions/grh_data_pair.md) of $`D`$; the remaining required conditions involve only $`\nu`$, $`c`$ and $`\psi`$ and are those of $`p`$. We write $`p_{\le j}`$ for this pair: it has the same character, weight function and residue characters as $`p`$, and its point is $`z'`$.

## Proof

Since $`1\le z`$ is a required condition of [the pair](../definitions/grh_data_pair.md) $`p`$, we have $`\min\{j,z\}\le z`$, hence

```math
1\le z'\le\max\{1,z\}=z .
```

The required conditions $`z\le t`$ and $`z\le c(v)`$ for $`v\in\Phi`$ of $`p`$ therefore give $`z'\le t`$ and $`z'\le c(v)`$. The remaining conditions concern only $`\nu`$, $`c`$ and $`\psi`$, which are unchanged.

## Formalization

```lean
/-- The pair with the same character as p whose point is z clamped to the interval from 1 to the
point of p. -/
def Pair.lowerPoint z :=
  {p with z := 1 ⊔ z ⊓ p.z, z_mem := by grind [Pair], le_c := by grind [Pair, le_c]}
```
