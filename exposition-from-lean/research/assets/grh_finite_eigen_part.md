---
type: lemma
title: "Finiteness of simultaneous Hecke eigensystems meeting a subspace"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_eigen_part, grh_data_e, grh_fin_place, grh_hecke_operator, grh_principal_forms, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.finite_eigenPart"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "187-188"
  statement_hash: "d4c8d10cabb1"
  proof_hash: "12d4e2f1cb70"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Write $`E_D`$ for the [CM field attached](../definitions/grh_data_e.md) to $`D`$ and $`I_{Y_0}`$ for its [row index set](../definitions/grh_row_index.md). Fix a sign vector $`s`$ on $`I_{Y_0}`$ and an [adelic Gram point](../definitions/grh_space_2.md) $`V`$ for the standard form over $`E_D`$ with index set $`I_{Y_0}`$ and signs $`s`$. Assume that the complex vector space $`M=\mathcal F_D(V)`$ of [principal forms](../definitions/grh_principal_forms.md) on $`V`$ is finite-dimensional.

Put $`X=\Sigma_f(E_D)\times\mathbb N`$, where $`\Sigma_f(E_D)`$ is the [set of finite places](../definitions/grh_fin_place.md) of $`E_D`$. For $`x=(u,i)\in X`$, let $`T_x=(T_{u,i})_{s,V}\in\mathrm{End}_{\mathbb C}(M)`$ be the component indexed by $`s`$ and $`V`$ of the [Hecke family](../definitions/grh_hecke_operator.md) $`T_{u,i}`$. For every function $`p:X\to\mathbb C`$, write $`E_p`$ for the [simultaneous Hecke eigenspace](../definitions/grh_eigen_part.md) with prescribed scalars $`p(x)`$, so that
```math
E_p=\bigcap_{x\in X}\ker(T_x-p(x)I_M).
```
Then, for every complex linear subspace $`N\subseteq M`$, the set
```math
\{p:X\to\mathbb C\mid N\cap E_p\ne\{0\}\}
```
is finite.

## Proof

For each fixed $`x\in X`$, the eigenspaces of $`T_x`$ form an independent family of subspaces by the linear independence of eigenspaces for distinct eigenvalues. Taking all intersections obtained by choosing one eigenspace from each family shows that the simultaneous eigenspaces $`(E_p)_{p:X\to\mathbb C}`$ form an independent family. Since $`N\cap E_p\subseteq E_p`$ for every $`p`$, the intersections with $`N`$ also form an independent family.

Explicitly, the independence assertion means that a finite relation among vectors belonging to distinct simultaneous eigenspaces can only be trivial. Suppose a nontrivial such relation exists and choose one with the smallest number $`k`$ of nonzero summands. Write it as
```math
v_1+\cdots+v_k=0,\qquad 0\ne v_i\in E_{p_i},
```
where the functions $`p_i`$ are pairwise distinct. Necessarily $`k\ge2`$. Choose $`x\in X`$ such that $`p_1(x)\ne p_k(x)`$. Applying the linear operator $`T_x-p_k(x)I_M`$ gives
```math
\sum_{i=1}^{k-1}(p_i(x)-p_k(x))v_i=0.
```
The first summand is nonzero, and every nonzero summand still belongs to its corresponding $`E_{p_i}`$. After omitting zero summands, this is a nontrivial relation with fewer than $`k`$ nonzero summands, a contradiction. This argument also applies to vectors in $`N\cap E_p`$.

Finally, let $`d=\dim_{\mathbb C}M`$. If the displayed set contained $`d+1`$ distinct functions $`p_1,\ldots,p_{d+1}`$, choose a nonzero vector $`u_i\in N\cap E_{p_i}`$ for each $`i`$. In a linear relation among these vectors, the nonzero terms belong to distinct simultaneous eigenspaces. The independence just proved forces every coefficient in the relation to vanish, so the $`u_i`$ are linearly independent. This contradicts the dimension of $`M`$. Thus the set has at most $`d`$ elements and is finite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L187-L188)

```lean
lemma Data.finite_eigenPart N : {p | N ⊓ D.eigenPart V p ≠ ⊥}.Finite := finite_ne_bot_of_iSupIndep
    (.mono (.iInf _ fun _ ↦ End.eigenspaces_iSupIndep _) inf_le_right)
```
