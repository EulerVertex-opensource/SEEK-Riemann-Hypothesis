---
type: definition
title: "The subset of the basic Hecke locus with integral first inverse columns"
status: draft
depends_on: [lib_spherical_hecke_operators_gln]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "partialCosets"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "72-72"
  statement_hash: "b0e4a76c3c1a"
  proof_hash: "a30dcfe0fbbd"
---

## Statement

Let $`E`$ be a number field, let $`w`$ be a finite place of $`E`$, and let $`E_w`$ be its completion at $`w`$. Write $`v`$ for the multiplicative valuation on $`E_w`$, and write $`\mathrm{exp}(k)`$ for the value corresponding to $`k\in\mathbb Z`$ in $`\mathbb Z`$ written multiplicatively with zero adjoined. For $`N\in\mathbb N`$, set $`I=\{0,\ldots,N-1\}`$. For each $`r,j\in\mathbb N`$, we write $`P^r_j`$ for the subset of $`\mathrm{GL}_N(E_w)`$ consisting of the matrices $`g`$ satisfying all four conditions.

- For every $`a,b\in I`$, $`v(g_{ab})\le 1`$.
- For every $`a,b\in I`$, $`v((g^{-1})_{ab})\le\mathrm{exp}(1)`$.
- $`v(\det g)=\mathrm{exp}(-j)`$, where the negation is taken after viewing $`j`$ as an integer.
- For every $`b\in I`$ and every $`a\in I`$, if $`b< r`$, then $`v((g^{-1})_{ab})\le 1`$.

For $`N\ge 1`$ and $`0\le j\le N`$, the first three conditions define the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`K_w\varpi^{(j)}K_w`$, where $`K_w`$ is the [integral general linear subgroup](grh_kw.md) of $`\mathrm{GL}_N(E_w)`$, $`\varpi\in E_w^\times`$ is a uniformizer with $`v(\varpi)=\mathrm{exp}(-1)`$, and $`\varpi^{(j)}`$ is diagonal with $`\varpi`$ in its first $`j`$ positions and $`1`$ in the others. For $`j>N`$ the first three conditions define the empty set. For $`N=j=0`$ they define the trivial group $`\mathrm{GL}_0(E_w)`$. The fourth requires integrality in the columns of $`g^{-1}`$ whose indices are less than $`r`$. It is vacuous for $`r=0`$ and applies to every column for $`r\ge N`$. The definition takes arbitrary natural numbers $`r`$ and $`j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/HeckeCounts.lean#L72-L72)

```lean
/-- The g in `basicDoubleCoset` (the double coset of the j-th Hecke operator) whose lattice g𝒪^N
contains the first r basis vectors, i.e. the first r columns of g⁻¹ are integral. -/
def partialCosets r j := {g ∈ basicDoubleCoset (Fin N) w j | ∀ b a, b.1 < r → v (g⁻¹ a b) ≤ 1}
```
