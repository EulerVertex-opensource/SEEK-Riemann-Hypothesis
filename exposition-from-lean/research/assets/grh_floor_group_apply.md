---
type: lemma
title: "Identity entries in the low-floor columns and hyperbolic rows"
status: draft
source:
  kind: note
depends_on: [grh_mem_floor_group]
uses_definitions: [grh_floor_of, grh_opposite_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorGroup_apply"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "88-91"
  statement_hash: "2db94918374d"
  proof_hash: "92d4aab2e01a"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}`$ be a shape consisting of $`\varrho\in\mathbb N`$, a finite set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ and let $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$ be the Bessel index set. The [floor function](../definitions/grh_floor_of.md) $`\mathrm{fl}:I\to\mathbb N`$ takes the value $`a`$ on index $`a`$ in either outer block, $`\varrho+1`$ on the indices in $`\kappa`$, and $`\varrho`$ at $`z`$.

Let $`T`$ be any $`M\times M`$ matrix over $`A`$. In the indicated order of the three blocks, set

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix},
\qquad U(J_T)=\{g\in\mathrm{GL}_{I}(A):g^{\mathrm H}J_Tg=J_T\},
```

where $`g^{\mathrm H}`$ is the conjugate transpose. For $`l\in\mathbb N`$, let $`H_l`$ be the subgroup of $`U(J_T)`$ consisting of the matrices whose column at each $`j`$ with $`\mathrm{fl}(j)< l`$ equals column $`j`$ of the identity. If $`g\in H_l`$, then for every $`i,j\in I`$ such that $`(\mathrm{fl}(i)< l\ \land\ \mathrm{fl}(i)<\varrho)\ \lor\ \mathrm{fl}(j)< l`$, one has $`g_{ij}=\delta_{ij}`$, where $`\delta_{ij}`$ is the identity matrix entry in $`A`$.

## Proof

If $`\mathrm{fl}(j)< l`$, this is the defining column condition of $`H_l`$. If $`\mathrm{fl}(i)< l`$ and $`\mathrm{fl}(i)<\varrho`$, let $`p=i^{\mathrm{op}}`$ be the opposite index, which has the same floor. Column $`p`$ of $`g`$ is an identity column and row $`p`$ of $`J_T`$ is the coordinate row at $`i`$, so the $`(p,j)`$ entry of $`g^{\mathrm H}J_Tg=J_T`$ reads $`g_{ij}=\delta_{ij}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L88-L91)

```lean
lemma floorGroup_apply (h : g ∈ GT l) i j (e : floorOf i < l ∧ floorOf i < 𝔰.ϱ ∨ floorOf j < l) :
  g.1 i j = (1 : Matrix ..)
  i j := e.elim (by simpa [mem_floorGroup.1 h, oppositeIndex_spec, ·,
  apply_ite] using congrFun₂ g.2 (oppositeIndex i) j) (h i j)
```
