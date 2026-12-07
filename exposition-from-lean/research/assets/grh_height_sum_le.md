---
type: lemma
title: "The height of a direct sum is at most the product of the heights"
status: draft
source:
  kind: note
depends_on: [grh_first_minimum_pos, grh_inf_le_first_minimum_sum]
uses_definitions: [grh_space_sum, grh_space_height, grh_space_2, grh_first_minimum, grh_space_move]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.height_sum_le"
  module: "Lib.Weil.DualPair.ModularDataDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ModularDataDecay.lean"
  lines: "49-50"
  statement_hash: "235d8f3668ba"
  proof_hash: "81cc8df6c83b"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$ be sign functions. For an index set $`I`$ with signs $`t`$, a [pointed space](../definitions/grh_space_2.md) for $`(E,I,t)`$ consists of a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite adeles. Its adelic unitary group $`G(E,t)`$ is the product of the unitary groups of $`\mathrm{diag}(t)`$ at the infinite places and the unitary group of the identity over the finite adeles.

For a pointed space $`V`$, write $`\lambda_V`$ for the [first minimum capped at one](../definitions/grh_first_minimum.md), the infimum of the set consisting of $`1`$ and the Euclidean lengths of the archimedean coordinates of $`x^{-1}y`$ for nonzero $`y\in E^I`$ such that $`x^{-1}y`$ is integral at every finite place. In particular, if there are no such nonzero vectors, $`\lambda_V=1`$. The [height](../definitions/grh_space_height.md) $`\mathrm{ht}_V(u)`$ is $`1/\lambda_{V\cdot u}`$, where the [moved space](../definitions/grh_space_move.md) $`V\cdot u`$ replaces the point $`x`$ by $`xu`$ and keeps $`J`$.

For every pointed space $`S`$ for $`(E,n,s)`$, $`T`$ for $`(E,n',s')`$, $`g\in G(E,s)`$, and $`h\in G(E,s')`$, one has
```math
\mathrm{ht}_{S\oplus T}(g\oplus h)\le \mathrm{ht}_S(g)\mathrm{ht}_T(h).
```
Here the [direct sum](../definitions/grh_space_sum.md) $`S\oplus T`$ takes the block diagonal sums of the matrices and points, with signs $`s`$ and $`s'`$ on the respective summands of $`n\sqcup n'`$, and $`g\oplus h`$ is the block diagonal image of $`(g,h)`$ in the group for those signs.

## Proof

Put $`a=\lambda_{S\cdot g}`$ and $`b=\lambda_{T\cdot h}`$, so $`0< a,b\le1`$. The capped first minimum of the moved direct sum is at least $`\min(a,b)`$, by the [lower bound for the capped first minimum of a moved direct sum](./grh_inf_le_first_minimum_sum.md), and $`\min(a,b)\ge ab`$. Taking reciprocals gives $`\mathrm{ht}_{S\oplus T}(g\oplus h)\le 1/(ab)=\mathrm{ht}_S(g)\mathrm{ht}_T(h)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ModularDataDecay.lean#L49-L50)

```lean
lemma Space.height_sum_le g h : (S.sum T).height (.sum (g, h)) ≤ S.height g * T.height h := by
  simp [height, field, firstMinimum_pos, inf_le_firstMinimum_sum.trans']
```
