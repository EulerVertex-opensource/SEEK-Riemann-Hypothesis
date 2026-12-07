---
type: lemma
title: "Factorization into a floor subgroup and a unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_exists_floor_group_mul_floor_unipotent, grh_unipotent_below_le_unitri_group]
uses_definitions: [grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_floorGroup_mul_unipotentBelow"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "174-179"
  statement_hash: "6fff76b52d1d"
  proof_hash: "f4e2e84e9c35"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$ and a chosen element $`\tau\in A`$ satisfying $`\tau+\bar\tau=1`$. Let $`\mathfrak s`$ be a shape consisting of a natural number $`\rho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ and $`B=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$, with the two copies of $`a\in\{0,\ldots,\rho-1\}`$ denoted by $`e_{a+1}`$ and $`e^*_{a+1}`$. Let $`T\in\mathrm{Mat}_{M\times M}(A)`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) on $`B`$ with middle block $`T`$, identity blocks pairing the two outer copies of $`\{0,\ldots,\rho-1\}`$, and all remaining blocks zero. Assume that $`J_T`$ is Hermitian and invertible. Put $`G=U(J_T)=\{g\in\mathrm{GL}_B(A)\mid g^*J_Tg=J_T\}`$, where $`g^*`$ denotes conjugate transpose.

For $`i\in B`$, let $`f(i)`$ denote its floor and $`\ell(i)`$ its level. The indices $`e_{a+1}`$ and $`e^*_{a+1}`$ both have floor $`a`$ and have levels $`a`$ and $`2\rho-a`$, respectively. The index $`z`$ has floor $`\rho`$, the indices in $`\kappa`$ have floor $`\rho+1`$, and all indices in $`M`$ have level $`\rho`$. For $`j\in\mathbb N`$, set $`L_j(i)=\ell(i)`$ if $`f(i)< j`$ and $`L_j(i)=\rho`$ otherwise. Define the following subgroups of $`G`$ by their entry conditions, with $`\delta_{ik}`$ the entry of the identity matrix:

```math
\begin{aligned}
H_j&=\{g\in G\mid g_{ik}=\delta_{ik}\text{ whenever }f(k)< j\},\\
\mathcal N_{< j}&=\{g\in G\mid g_{ik}=\delta_{ik}\text{ whenever }L_j(k)\le L_j(i)\},\\
Q_j&=\{g\in G\mid g_{ik}=\delta_{ik}\text{ whenever }\ell(k)\le\ell(i)\text{ and }(\max\{f(k),\ell(k)\}< j\text{ or }\rho+1< j)\}.
\end{aligned}
```

For every $`s\in G`$ and every $`j\in\mathbb N`$, if $`s\in Q_j`$, then there exist $`\gamma\in H_j`$ and $`\nu\in\mathcal N_{< j}`$ such that $`s=\gamma\nu`$ in $`G`$.

## Proof

Induct on $`j`$; for $`j=0`$ we have $`H_0=G`$ and take $`\gamma=s`$, $`\nu=1`$. If $`s\in Q_{j+1}\subseteq Q_j`$, the induction hypothesis gives $`s=\gamma\nu`$ with $`\gamma\in H_j`$ and $`\nu\in\mathcal N_{< j}\subseteq Q_{j+1}`$, so $`\gamma=s\nu^{-1}\in Q_{j+1}\cap H_j`$, and the [factorization into the next floor subgroup and the floor unipotent subgroup](./grh_exists_floor_group_mul_floor_unipotent.md) gives $`\gamma=g u`$ with $`g\in H_{j+1}`$ and $`u\in\mathcal N_j\subseteq\mathcal N_{< j+1}`$. Since $`L_j`$ is a nondecreasing function of $`L_{j+1}`$, also $`\mathcal N_{< j}\subseteq\mathcal N_{< j+1}`$, and $`s=g(u\nu)`$ is the required factorization.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L174-L179)

```lean
lemma exists_floorGroup_mul_unipotentBelow {j} : s ∈ unitriGroup j → ∃ γ ∈ GT j,
  ∃ ν ∈ unipotentBelow j, s = γ * ν :=
  j.rec (fun _ ↦ ⟨s, by simp⟩) fun j i h ↦ have ⟨γ, a, ν, b, e⟩ := i (by grind)
  (exists_floorGroup_mul_floorUnipotent ⟨by simp_all [mul_mem_cancel_right,
    unipotentBelow_le_unitriGroup b], a⟩).imp fun g
  ⟨c, n, k, d⟩ ↦ ⟨c, n * ν, mul_mem k.2 (by grind), by grind⟩
```
