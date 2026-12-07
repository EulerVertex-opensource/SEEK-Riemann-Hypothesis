---
type: lemma
title: "Invariance of the filtration under same-sign matrix units"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filtration]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GlModule.E_mem_filtration"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "82-85"
  statement_hash: "be4d0e7ace97"
  proof_hash: "5f95fd6e5d70"
---

## Statement

Let $`I`$ be a finite index set, let $`M`$ be a complex vector space, and let $`\rho\colon\mathrm{Mat}_{I}(\mathbb C)\to\mathrm{End}_{\mathbb C}(M)`$ be a complex-linear map preserving commutators, that is, a $`\mathfrak{gl}_I(\mathbb C)`$-module structure on $`M`$. Fix a map $`\varepsilon\colon I\to\mathbb Z^\times=\{-1,1\}`$, vectors $`x,y\in M`$, and $`s\in\mathbb N`$. For $`i,j\in I`$, write $`E_{ij}=\rho(e_{ij})`$ for the action of the matrix unit $`e_{ij}`$. Let $`(M_s)_{s\in\mathbb N}`$ be the [filtration](../definitions/grh_filtration.md) of $`(\rho,\varepsilon,x)`$: $`M_0`$ is the intersection of all complex subspaces of $`M`$ that contain $`x`$ and are invariant under every $`E_{ij}`$ with $`\varepsilon(i)=\varepsilon(j)`$. The subsequent terms are

```math
M_{r+1}=M_r+\sum_{i,j\in I}E_{ij}(M_r)\qquad(r\in\mathbb N),
```

where the sum is a sum of subspaces. If $`y\in M_s`$, then for every $`a,b\in I`$ with $`\varepsilon(a)=\varepsilon(b)`$, one has $`E_{ab}y\in M_s`$.

## Proof

Induct on $`s`$. The intersection defining $`M_0`$ is invariant under every $`E_{ab}`$ with $`\varepsilon(a)=\varepsilon(b)`$, since each subspace in it is. For the inductive step, write $`y\in M_{s+1}`$ as $`m+\sum_{i,j}E_{ij}m_{ij}`$ with $`m,m_{ij}\in M_s`$; then $`E_{ab}m\in M_s`$ by induction, and $`E_{ab}E_{ij}m_{ij}=E_{ij}E_{ab}m_{ij}+\rho([e_{ab},e_{ij}])m_{ij}`$, where the first term lies in $`E_{ij}(M_s)`$ by induction and the second in $`M_{s+1}`$ because $`[e_{ab},e_{ij}]=\delta_{bi}e_{aj}-\delta_{ja}e_{ib}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L82-L85)

```lean
lemma E_mem_filtration (h : ε a = ε b) : ρ.E a b y ∈ ρ.filtration ε x s := by
  induction s generalizing y; grind [filtration, mem_sInf]; apply mem_comap.1 (le_def.1 (sup_le _
    (iSup₂_le _)) hy) <;> simp [le_def, ρ.apply_apply_eq_swap_add_bracket (single a b _),
    map_single_mul_single] <;> aesop
```
