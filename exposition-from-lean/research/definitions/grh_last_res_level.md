---
type: definition
title: "The final residue-level subgroup"
status: draft
depends_on: [grh_data_y, grh_data_level_places, grh_block_number, grh_data_tame_char, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.lastResLevel"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "98-99"
  statement_hash: "55a39de96caf"
  proof_hash: "068a7cd51df3"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data over $`P`$, and let $`\vartheta`$ be a [tame character](grh_data_tame_char.md) of $`D`$ with modulus set $`Q`$. Write $`E`$ for the CM field of $`D`$, $`m`$ for the number of theta lifts, $`t=5r`$, and $`g_0,g_1`$ for the two level primes. Let $`I_{\mathrm{ch}}`$ consist of pairs $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place of $`E`$ whose prime ideal contains both $`g_i`$ and the complex conjugate $`\overline{\pi_G}`$ of the level element $`\pi_G`$, viewed in the ring of integers of $`E`$. Index the factors by $`I=I_{\mathrm{ch}}\sqcup Q`$; these are the [level places](grh_data_level_places.md) $`\mathsf P_\vartheta`$. For a left index $`x=(i,w)`$ or a right index $`x=w\in Q`$, write $`w_x=w`$ and let $`k_{w_x}`$ be the residue field of the ring of integers of the completion $`E_{w_x}`$.

The matrix index set $`I_m`$, the [basis index set](grh_data_y.md) of $`Y_m`$, consists of the initial block $`I_Y`$ of [row indices](grh_row_index.md) followed by $`m`$ disjoint copies of $`\{0,\ldots,t-1\}`$. The [block number](grh_block_number.md) $`\mathrm{blk}_m`$ takes value $`0`$ on $`I_Y`$ and value $`\ell`$ on copy $`\ell`$, for $`1\leq\ell\leq m`$. Write $`\mathrm{GL}_{I_m}(k)`$ for the group of invertible matrices over $`k`$ with rows and columns indexed by $`I_m`$.

We write $`L_\vartheta`$ for the following subgroup of $`\prod_{x\in I}\mathrm{GL}_{I_m}(k_{w_x})`$:

```math
L_\vartheta=\prod_{x\in I}H_x,\qquad
H_x=\begin{cases}
\{1\}, & x\text{ lies in }I_{\mathrm{ch}},\\
\{A\in\mathrm{GL}_{I_m}(k_{w_x}) : A_{uv}=0\text{ for all }u,v\in I_m\text{ with }\mathrm{blk}_m(u)>\mathrm{blk}_m(v)\}, & x\text{ lies in }Q.
\end{cases}
```

Here $`1`$ is the identity matrix. It is block upper triangular, so intersecting the block upper triangular subgroup with the trivial subgroup on a left factor gives $`\{1\}`$. On a right factor, the intersection is with the whole general linear group and gives the block upper triangular subgroup.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L98-L99)

```lean
/-- The subgroup of ∏ GL(Y_m mod w), over the chosen places, of elements that are 1 at the
places above g and block upper triangular at Q. -/
def Data.lastResLevel : Subgroup (∀ x, GL (D.Y D.m) (ResField ((D.levelPlaces ϑ).placeAt x))) :=
  .pi .univ fun x ↦ parabolic (blockNumber _) ⊓ bif x.isLeft then ⊥ else ⊤
```
