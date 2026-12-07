---
type: lemma
title: "Conjugation by the floor stabilizer preserves the unitriangular subgroup"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "conj_mem_unipotentBelow"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "151-152"
  statement_hash: "6244b14c2e7c"
  proof_hash: "f895e80eecc7"
---

## Statement

Let $`A`$ be a commutative ring with involution and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$, where the singleton $`\{z\}`$ is a separate summand. Let $`T`$ be any $`M\times M`$ matrix over $`A`$. In the displayed order of the three summands of $`I`$, set

```math
J_T=\begin{pmatrix}0&0&1_{\varrho}\\0&T&0\\1_{\varrho}&0&0\end{pmatrix},\qquad U(J_T)=\{u\in\mathrm{GL}_I(A):u^*J_Tu=J_T\},
```

where $`u^*`$ denotes conjugate transpose and $`1_{\varrho}`$ is the identity matrix on $`\{0,\ldots,\varrho-1\}`$.

For $`a\in\{0,\ldots,\varrho-1\}`$, write $`e_{a+1}`$ and $`e^*_{a+1}`$ for the indices in the first and last summands corresponding to $`a`$. Both have floor $`a`$, and their levels are $`a`$ and $`2\varrho-a`$, respectively. All middle indices have level $`\varrho`$. The floor of $`z`$ is $`\varrho`$, and each index of $`\kappa`$ has floor $`\varrho+1`$. For each $`l\in\mathbb N`$, let $`L_l(i)`$ equal the level of $`i`$ when its floor is less than $`l`$, and equal $`\varrho`$ otherwise. Let $`H_l`$ consist of the matrices $`u\in U(J_T)`$ for which $`u_{ij}=\delta_{ij}`$ for every $`i`$ and every $`j`$ of floor less than $`l`$. Let $`\mathcal N_{< l}`$ consist of the matrices $`u\in U(J_T)`$ for which $`u_{ij}=\delta_{ij}`$ whenever $`L_l(i)\ge L_l(j)`$.

For every $`l\in\mathbb N`$ and every $`g,\sigma\in U(J_T)`$, if $`\sigma\in H_l`$ and $`g\in\mathcal N_{< l}`$, then $`\sigma g\sigma^{-1}\in\mathcal N_{< l}`$.

## Proof

Put $`d=\sigma^{-1}\in H_l`$. To see that $`d`$ is block upper triangular for $`L_l`$, take $`i,j`$ with $`L_l(j)< L_l(i)`$, so $`i\ne j`$. If $`j`$ has floor below $`l`$, its column in $`d`$ is an identity column and $`d_{ij}=0`$. Otherwise $`L_l(j)=\varrho`$, so $`i=e^*_{a+1}`$ with floor $`a< l`$ and $`a<\varrho`$. Since $`d\in H_l`$, the row condition in [Identity entries in the low-floor columns and hyperbolic rows](grh_floor_group_apply.md) applies. Explicitly, write $`E_k`$ for the $`k`$-th coordinate vector, put $`p=e_{a+1}`$, and set $`h(x,y)=x^*J_Ty`$. The column at $`p`$ has floor $`a< l`$, so $`dE_p=E_p`$. Row $`p`$ of $`J_T`$ selects coordinate $`i`$, and preservation of $`h`$ gives $`d_{ij}=h(E_p,dE_j)=h(dE_p,dE_j)=h(E_p,E_j)=\delta_{ij}=0`$. Conjugation by a block upper triangular matrix preserves block unitriangularity, so $`\sigma g\sigma^{-1}=d^{-1}gd\in\mathcal N_{< l}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L151-L152)

```lean
lemma conj_mem_unipotentBelow (h : σ ∈ GT l) : g ∈ unipotentBelow l →
  σ * g * σ⁻¹ ∈ unipotentBelow l := conj_mem_unitriangular (d := σ⁻¹.1) fun _ ↦ by grind [inv_mem h]
```
