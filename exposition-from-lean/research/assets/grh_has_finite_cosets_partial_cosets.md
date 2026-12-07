---
type: lemma
title: "Finite coset support of the partial-coset indicator"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_spherical_hecke_operators_gln, grh_has_finite_cosets, grh_partial_cosets, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hasFiniteCosets_partialCosets"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "88-90"
  statement_hash: "857d83a4a342"
  proof_hash: "22c16b577ed7"
---

## Statement

Let $`E`$ be a number field, let $`w`$ be a finite place of $`E`$, and let $`N,j,m\in\mathbb N`$. Write $`E_w`$ for the completion, $`\mathcal O_w`$ for its ring of integers, $`G=\mathrm{GL}_N(E_w)`$, and $`K_w=\mathrm{GL}_N(\mathcal O_w)\subseteq G`$ for the integral general linear subgroup. Use the multiplicative valuation $`v`$ of $`E_w`$, writing $`\exp(k)`$ for the value indexed by $`k\in\mathbb Z`$ in its multiplicative value group. Let the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`K_w\varpi^{(j)}K_w\subseteq G`$ consist of the matrices $`g`$ satisfying
```math
v(g_{ab})\le 1,\qquad v((g^{-1})_{ab})\le\exp(1)\quad\text{for all }a,b\in\{0,\ldots,N-1\},\qquad v(\det g)=\exp(-j).
```
Let the [partial Hecke locus](../definitions/grh_partial_cosets.md) $`P^m_j`$ consist of those $`g\in K_w\varpi^{(j)}K_w`$ for which $`v((g^{-1})_{ab})\le 1`$ for every row index $`a`$ and every column index $`b< m`$. For each coset $`c=gK_w\in G/K_w`$, let $`s(c)\in c`$ be its chosen representative. Then the set $`\{c\in G/K_w\mid \mathbf 1_{P^m_j}(s(c))\ne 0\}`$ is finite, where $`\mathbf 1_{P^m_j}`$ is the complex-valued function equal to $`1`$ on $`P^m_j`$ and $`0`$ elsewhere.

## Proof

Since $`P^m_j\subseteq K_w\varpi^{(j)}K_w`$, the set in question is contained in the set of cosets whose representative lies in $`K_w\varpi^{(j)}K_w`$. That set is finite, because the compact double coset $`K_w\varpi^{(j)}K_w`$ is a finite union of left cosets $`gK_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/HeckeCounts.lean#L88-L90)

```lean
lemma hasFiniteCosets_partialCosets : HasFiniteCosets (A := ℂ) (Kw (Fin N) w)
  ((partialCosets m j).indicator 1) := (isBiInvariant_basicDoubleCoset (A := ℂ) j).1.subset
  (by simp; grind [partialCosets])
```
