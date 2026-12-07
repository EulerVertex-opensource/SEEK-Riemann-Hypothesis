---
type: lemma
title: "Factorization into the next floor subgroup and the floor unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_exists_heisenberg_elem_mem_floor_group, grh_heisenberg_elem_mem_floor_unipotent]
uses_definitions: [grh_split_gram, grh_floor_unipotent]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_floorGroup_mul_floorUnipotent"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "169-172"
  statement_hash: "46f9d43c6a5d"
  proof_hash: "7a61f8e1dfba"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$ and a chosen element $`\tau\in A`$ satisfying $`\tau+\bar\tau=1`$. Let $`\mathfrak s`$ be a shape, consisting of a natural number $`\rho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ and let $`T`$ be an $`M\times M`$ matrix over $`A`$. On the full basis index set $`B=\{0,\dots,\rho-1\}\sqcup M\sqcup\{0,\dots,\rho-1\}`$, denote the basis vectors in the two outer blocks by $`e_{a+1}`$ and $`e^*_{a+1}`$ for $`0\le a<\rho`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md), the block matrix with middle block $`T`$, identity blocks pairing the two outer blocks, and zero elsewhere. Assume $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)=\{u\in\mathrm{GL}_B(A):u^*J_Tu=J_T\}`$, where $`u^*`$ is the conjugate transpose.

Write $`f(j)`$ for the floor and $`d(j)`$ for the level of an index $`j\in B`$. The floor is $`a`$ on both $`e_{a+1}`$ and $`e^*_{a+1}`$, $`\rho`$ on $`z`$, and $`\rho+1`$ on the indices in $`\kappa`$. The level is $`a`$ on $`e_{a+1}`$, $`\rho`$ on the middle block, and $`2\rho-a`$ on $`e^*_{a+1}`$. For $`m\in\mathbb N`$, write $`H_m`$ for the subgroup of $`G`$ fixing each basis vector of floor less than $`m`$. Write $`Q_m`$ for the subgroup of matrices $`u\in G`$ with $`u_{ij}=\delta_{ij}`$ whenever $`d(j)\le d(i)`$ and either $`\max\{f(j),d(j)\}< m`$ or $`\rho+1< m`$. Write $`\mathcal N_m=H_m\cap\mathcal N_{< m+1}`$ for the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md). Here $`\mathcal N_{< r}`$ is the subgroup of $`G`$ that is block upper triangular with identity diagonal blocks for the blocks indexed by increasing values of $`j\mapsto d(j)`$ if $`f(j)< r`$ and $`j\mapsto\rho`$ otherwise.

For every $`l\in\mathbb N`$ and every $`s\in G`$, if $`s\in Q_{l+1}\cap H_l`$, then there exists $`g\in H_{l+1}`$ and, for that $`g`$, there exists $`\nu\in\mathcal N_l`$ such that $`s=g\nu`$.

## Proof

If $`l<\rho`$, the [Heisenberg correction to the next floor subgroup](./grh_exists_heisenberg_elem_mem_floor_group.md) applied to $`s^{-1}`$ gives a Heisenberg element $`w\in\mathcal N_l`$ with $`sw\in H_{l+1}`$, and we take $`g=sw`$, $`\nu=w^{-1}`$. If $`\rho\le l`$, every column of floor $`l`$ lies in the middle block, has level $`\rho`$, and is therefore an identity column in all rows of level at least $`\rho`$ by $`s\in Q_{l+1}`$; in the rows $`e_{a+1}`$ it is an identity column as well, because $`s`$ fixes $`e^*_{a+1}`$ (floor $`a< l`$) and preserves the pairing of $`e_{a+1}`$ with $`e^*_{a+1}`$. Hence $`s\in H_{l+1}`$ and we take $`g=s`$, $`\nu=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L169-L172)

```lean
lemma exists_floorGroup_mul_floorUnipotent (h : s ∈ unitriGroup (l + 1) ⊓ GT l) : ∃ g ∈ GT (l + 1),
  ∃ ν ∈ floorUnipotent l, s = g * ν := if k : _ then ⟨_, (exists_heisenbergElem_mem_floorGroup (a :=
  ⟨l, k⟩) (inv_mem h)).choose_spec, by simp [← inv_mul_eq_iff_eq_mul,
  heisenbergElem_mem_floorUnipotent ⟨l, k⟩]⟩ else ⟨s, by simp_all; grind⟩
```
