---
type: lemma
title: "Removing a left floor-group factor from a near element"
status: draft
source:
  kind: note
depends_on: [grh_is_near_mul_iff, grh_mem_unitri_group_of_mem_floor_group]
uses_definitions: [grh_is_near, grh_place_2, grh_split_gram, grh_level_2, grh_fi_level, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.IsNear.of_floorGroup_mul"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "31-33"
  statement_hash: "1f50ce67fc20"
  proof_hash: "012315189687"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) for these data. Let $`\iota`$ be a finite index set, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`m,i,j\in\mathbb N`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and suppose that its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ for the group of invertible matrices preserving $`J_T`$, and let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), with box $`B_{\mathrm{box}}\subseteq G`$. For each $`\ell\in\mathbb N`$, write $`H_\ell`$ for the floor subgroup of $`G`$ fixing the basis below floor $`\ell`$ and $`Q_\ell`$ for the subgroup unitriangular on the first $`\ell`$ frame vectors. An element $`u\in G`$ is near at $`\ell`$ if there exists $`\xi\in Q_\ell`$ with $`\xi u\in B_{\mathrm{box}}`$.

For $`g,x\in G`$, suppose that $`xg`$ is near at $`i`$, that $`x\in H_j`$, and that $`j\le i`$. Then $`g`$ is near at $`j`$.

## Proof

First, $`Q_i\subseteq Q_j`$. By definition, an element of $`G`$ lies in $`Q_\ell`$ exactly when its $`(r,c)`$ entry equals the identity entry $`\delta_{rc}`$ for every pair of basis indices satisfying

```math
\mathrm{lev}(c)\le\mathrm{lev}(r)
\quad\text{and}\quad
\bigl(\max\{\mathrm{fl}(c),\mathrm{lev}(c)\}<\ell
\ \text{or}\ \varrho+1<\ell\bigr),
```

where $`\mathrm{lev}`$ is the [level of a basis index](../definitions/grh_fi_level.md) and $`\mathrm{fl}`$ is the [floor of a basis index](../definitions/grh_floor_of.md). If this condition holds at $`\ell=j`$, the weak inequality is unchanged, and whichever strict inequality holds at $`j`$ also holds at $`i`$ because $`j\le i`$. Thus every entry prescribed at $`j`$ is prescribed at $`i`$, which proves the inclusion.

Since $`xg`$ is near at $`i`$, choose $`\xi\in Q_i`$ with $`\xi(xg)\in B_{\mathrm{box}}`$. The inclusion gives $`\xi\in Q_j`$, and [the inclusion of the floor group in the unitriangular group](grh_mem_unitri_group_of_mem_floor_group.md) gives $`x\in Q_j`$ from $`x\in H_j`$. By subgroup closure, $`\xi x\in Q_j`$. Associativity gives $`(\xi x)g=\xi(xg)\in B_{\mathrm{box}}`$, so $`\xi x`$ witnesses that $`g`$ is near at $`j`$. This witness calculation is the forward implication of [the invariance of nearness under the unitriangular subgroup](grh_is_near_mul_iff.md) at $`j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L31-L33)

```lean
lemma Level.IsNear.of_floorGroup_mul (h : F.IsNear i (x * g)) (hx : x ∈ GT j) (ha : j ≤
  i := by first | rfl | lia) :
  F.IsNear j g := (isNear_mul_iff (mem_unitriGroup_of_mem_floorGroup hx)).1 (by grind [IsNear])
```
