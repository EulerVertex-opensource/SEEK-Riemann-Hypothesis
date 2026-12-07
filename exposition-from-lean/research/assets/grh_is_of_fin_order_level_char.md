---
type: lemma
title: "Finite order of values of the level character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_level_places, grh_place_at, grh_level_of_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.isOfFinOrder_level_char"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "138-139"
  statement_hash: "ced2b477e77a"
  proof_hash: "f768e366e5c0"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set. Let $`\mathsf P`$ be a [level-places datum](../definitions/grh_level_places.md) for $`E`$. Write $`I=I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ for its finite index set, the disjoint union of the chosen and twist index sets, and $`w_i`$ for the corresponding [finite places](../definitions/grh_place_at.md), with residue fields $`k_{w_i}`$. Let $`H`$ be a subgroup of $`\prod_{i\in I}\mathrm{GL}_n(k_{w_i})`$ and let $`\chi\colon H\to\mathbb C`$ be a monoid homomorphism, where $`\mathbb C`$ is viewed under multiplication.

Let $`K`$ be the [level subgroup](../definitions/grh_level_of_2.md) attached to $`\mathbf w=(w_i)`$ and $`H`$: the subgroup of the standard integral subgroup $`K_f(E,n)`$ of the finite adelic unitary group consisting of elements whose family of reductions at the $`w_i`$ belongs to $`H`$. Write $`\mathrm{red}_{\mathbf w}|_K\colon K\to H`$ for the reduction homomorphism. For every $`x\in K`$, the value $`\chi(\mathrm{red}_{\mathbf w}|_K(x))`$ has finite multiplicative order, meaning that there is a positive integer $`m`$ with $`(\chi(\mathrm{red}_{\mathbf w}|_K(x)))^m=1`$.

## Proof

The residue fields $`k_{w_i}`$ are finite and $`I`$ and $`n`$ are finite, so $`H`$ is a finite group. Hence $`h=\mathrm{red}_{\mathbf w}|_K(x)`$ satisfies $`h^m=1_H`$ for some $`m\ge1`$ (for instance $`m=|H|`$), and $`\chi(h)^m=\chi(h^m)=\chi(1_H)=1`$ because $`\chi`$ is a monoid homomorphism.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L138-L139)

```lean
lemma isOfFinOrder_level_char k : IsOfFinOrder (χ.comp (levelOf.reduction ..) k) :=
  χ.isOfFinOrder (isMulTorsion_of_finite _)
```
