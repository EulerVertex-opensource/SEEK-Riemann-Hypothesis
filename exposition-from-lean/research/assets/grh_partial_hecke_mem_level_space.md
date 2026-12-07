---
type: lemma
title: "Parahoric invariance of the partial Hecke operator on integral-level fixed vectors"
status: draft
source:
  kind: note
depends_on: [grh_has_finite_cosets_partial_cosets, grh_mul_mem_partial_cosets_iff]
uses_definitions: [lib_standard_parahoric_gln, grh_partial_hecke, grh_partial_cosets]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "partialHecke_mem_levelSpace"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "103-104"
  statement_hash: "7b0a5562f0ff"
  proof_hash: "44e7ec01f32b"
---

## Statement

Let $`E`$ be a number field, $`w`$ a finite place of $`E`$, and $`E_w`$ its completion. Write $`v`$ for the multiplicative valuation on $`E_w`$ and $`\mathcal O_w=\{a\in E_w:v(a)\le 1\}`$. Let $`N,j,m\in\mathbb N`$, use $`\{0,\ldots,N-1\}`$ as the matrix index set, and put $`G=\mathrm{GL}_N(E_w)`$ and $`K=\mathrm{GL}_N(\mathcal O_w)`$. Let $`\rho`$ be a complex linear representation of $`G`$ on a complex vector space $`V`$. Suppose $`x\in V`$ satisfies $`\rho(k)x=x`$ for every $`k\in K`$.

Set $`b(i)=\max(i+1-m,0)`$ and let $`\mathcal P_b`$ be the [block parahoric subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_standard_parahoric_gln.md) attached to $`b`$, the subgroup of $`K`$ consisting of matrices $`p`$ with $`v(p_{ac})<1`$ whenever $`b(c)< b(a)`$. Let $`P^m_j`$ be the [partial Hecke locus](../definitions/grh_partial_cosets.md), consisting of the matrices $`g\in G`$ satisfying all of the following conditions, where $`\exp`$ denotes the multiplicative notation for the integer value group.

```math
v(g_{ac})\le 1\quad\text{for all }a,c,\qquad
v((g^{-1})_{ac})\le \exp(1)\quad\text{for all }a,c,
```

```math
v(\det g)=\exp(-j),\qquad
v((g^{-1})_{ac})\le 1\quad\text{for all }a,c\text{ with }c< m.
```

For each coset $`q=gK\in G/K`$, let $`g_q`$ be its chosen representative. The [partial Hecke operator](../definitions/grh_partial_hecke.md) is the finite-support sum

```math
T^m_j=\sum_{q\in G/K}\mathbf 1_{P^m_j}(g_q)\,\rho(g_q),
```

with the convention that the sum is zero if infinitely many terms are nonzero. Then $`T^m_jx`$ is fixed by every element of $`\mathcal P_b`$.

## Proof

Write $`f=\mathbf 1_{P^m_j}`$. The [left parahoric and right integral invariance of the partial Hecke locus](grh_mul_mem_partial_cosets_iff.md) gives $`f(gk)=f(g)`$ for every $`g\in G`$ and $`k\in K`$, and $`f(pg)=f(g)`$ for every $`g\in G`$ and $`p\in\mathcal P_b`$. Thus $`f`$ descends to a function $`\bar f`$ on $`G/K`$ which is invariant under left multiplication by $`\mathcal P_b`$. By the [finiteness of the coset support of the partial-locus indicator](grh_has_finite_cosets_partial_cosets.md), its support $`Q=\{q\in G/K:\bar f(q)\ne 0\}`$ is finite. Expanding the definitions of $`T^m_j`$ and of the Hecke operator attached to $`f`$ therefore gives

```math
T^m_jx=\sum_{q\in Q}\bar f(q)\rho(g_q)x.
```

Fix $`p\in\mathcal P_b`$. Left multiplication by $`p`$ permutes $`Q`$ because it is a bijection of $`G/K`$ and $`\bar f(pq)=\bar f(q)`$. For each $`q\in Q`$, the matrices $`pg_q`$ and $`g_{pq}`$ represent the same coset, so $`pg_q=g_{pq}k_q`$ for some $`k_q\in K`$. The hypothesis $`\rho(k_q)x=x`$ and the representation law give $`\rho(p)\rho(g_q)x=\rho(g_{pq})x`$. By linearity and reindexing the finite sum,

```math
\rho(p)T^m_jx
=\sum_{q\in Q}\bar f(q)\rho(g_{pq})x
=\sum_{q'\in Q}\bar f(q')\rho(g_{q'})x
=T^m_jx.
```

This is the trivial-character case of the fact that the Hecke operator maps fixed vectors into the prescribed character subspace. Since $`p`$ was arbitrary, the membership criterion for the level space identifies the resulting fixed-vector condition with membership in the level space $`V^{\mathcal P_b}`$ of $`\mathcal P_b`$-fixed vectors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/HeckeCounts.lean#L103-L104)

```lean
lemma partialHecke_mem_levelSpace : partialHecke ρ m j x ∈ levelSpace ρ (blockParahoric
  (· + 1 - m)) := by simp_all [partialHecke, heckeFun_mem_levelSpace hasFiniteCosets_partialCosets]
```
