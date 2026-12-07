---
type: lemma
title: "Number of Bessel basis indices of floor at least $a+1$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_index, grh_floor_of, grh_shape_k]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "card_succ_le_floorOf"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "41-42"
  statement_hash: "5503611f1f25"
  proof_hash: "d4291eef4dd7"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`k=|\kappa|`$ for the [number of indices](../definitions/grh_shape_k.md) and $`[\varrho]=\{b\in\mathbb N:b<\varrho\}`$. The [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ is the disjoint union of a first copy of $`[\varrho]`$, the middle block $`\kappa\sqcup\{z\}`$, and a last copy of $`[\varrho]`$. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ is $`b`$ on the index labelled $`b`$ in either outer block, $`\varrho+1`$ on the $`\kappa`$ block, and $`\varrho`$ on $`z`$. For every $`a\in[\varrho]`$,

```math
\bigl|\{i\in I_{\mathrm{Bessel}}:a+1\le \mathrm{fl}(i)\}\bigr|=k+1+2\bigl(\varrho-(a+1)\bigr).
```

The subtraction is in $`\mathbb N`$ and agrees with ordinary subtraction because $`a+1\le\varrho`$.

## Proof

Fix $`a\in[\varrho]`$ and set $`m=a+1`$. Since $`a<\varrho`$, we have $`m\le\varrho`$. Every index in the middle block qualifies because its floor is either $`\varrho`$ or $`\varrho+1`$. This block therefore contributes $`k+1`$ indices.

In either outer block, the qualifying labels are exactly the natural numbers $`b`$ with $`m\le b<\varrho`$. The map $`b\mapsto b-m`$ is a bijection from these labels to $`[\varrho-m]`$. Indeed, $`m\le b`$ gives $`b=m+(b-m)`$, so $`b<\varrho`$ implies $`b-m<\varrho-m`$. Conversely, if $`t<\varrho-m`$, then $`m\le m+t<\varrho`$ because $`m+(\varrho-m)=\varrho`$. The map $`t\mapsto m+t`$ is the inverse. This also counts zero labels in each outer block when $`m=\varrho`$.

Each qualifying index belongs to exactly one block. Adding their cardinalities gives $`(\varrho-m)+(k+1)+(\varrho-m)=k+1+2(\varrho-m)`$ as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L41-L42)

```lean
/-- For a < ϱ, the number of basis indices of floor (`floorOf`) at least a + 1 is k + 1
+ 2(ϱ − (a + 1)), the rank of the orthogonal complement of the first a + 1 hyperbolic
planes. -/
lemma card_succ_le_floorOf : card {i : 𝔰.BesselIndex // a + 1 ≤ floorOf i} = 𝔰.k + 1 + 2 *
  (𝔰.ϱ - (a + 1)) := by simp [card_congr .subtypeSum, Fintype.card_subtype, filter_lt_eq_Ioi]; lia
```
