---
type: lemma
title: "Endomorphisms commuting with the subgroup action preserve the level space"
status: draft
source:
  kind: note
depends_on: [grh_mem_level_space]
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "map_mem_levelSpace_of_commute"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "115-116"
---

## Statement

Let $`A`$ be a commutative semiring, let $`G`$ be a group, let $`W`$ be an $`A`$-module, let $`\pi`$ be an $`A`$-linear representation of $`G`$ on $`W`$, let $`K \le G`$ be a subgroup, and let $`\chi : K \to A`$ be a multiplicative monoid homomorphism. The level submodule $`\mathrm{levelSpace}(\pi,K,\chi)`$ consists of the vectors $`w\in W`$ satisfying $`\pi(k)(w)=\chi(k)\cdot w`$ for every $`k\in K`$. If $`v \in \mathrm{levelSpace}(\pi, K, \chi)`$ and $`a \in \mathrm{End}_A(W)`$ commutes with $`\pi(k)`$ for every $`k \in K`$, then $`a(v) \in \mathrm{levelSpace}(\pi, K, \chi)`$.

## Proof

For every $`k \in K`$, using commutativity $`\pi(k) \circ a = a \circ \pi(k)`$, [membership in the level submodule](../assets/grh_mem_level_space.md), and $`A`$-linearity of $`a`$, we obtain $`\pi(k)(a(v)) = a(\pi(k) v) = a(\chi(k) v) = \chi(k) a(v)`$. Hence $`a(v) \in \mathrm{levelSpace}(\pi, K, \chi)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L115-L116)

```lean
lemma map_mem_levelSpace_of_commute {χ v a} : v ∈ levelSpace π K χ → (∀ k : K, Commute (π k) a) →
  a v ∈ levelSpace π K χ := by simp_all [commute_iff_eq, DFunLike.ext_iff]
```
