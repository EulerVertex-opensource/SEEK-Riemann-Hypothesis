---
type: lemma
title: "Divisibility of relative submodule indices under a linear map"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.submoduleIndex_dvd_of_le"
  module: "Lib.General.Algebra.LatticeComplement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/LatticeComplement.lean"
  lines: "31-36"
  statement_hash: "7cae821f6106"
  proof_hash: "8bd32dcd3b07"
---

## Statement

Let $`A`$ be a commutative ring, let $`R`$ be a subring of $`A`$, and let $`\sigma`$ and $`\tau`$ be arbitrary types. Write $`A^\tau`$ and $`A^\sigma`$ for the corresponding modules of all functions into $`A`$, with pointwise $`R`$-module operations. Let $`M,D\le A^\tau`$ and $`K,K'\le A^\sigma`$ be $`R`$-submodules, and let $`P\colon A^\tau\to A^\sigma`$ be $`R`$-linear. Assume $`D\subseteq P^{-1}(K)`$ and $`K'\subseteq P(M)+K`$. Then

```math
[K':K'\cap K]\mid[M:M\cap D].
```

Both indices are indices of additive groups, taken in $`\mathbb N`$ with value $`0`$ when the corresponding quotient is infinite.

## Proof

Since $`D\subseteq P^{-1}(K)`$, the map $`m\mapsto P(m)+K`$ induces a surjection from $`M/(M\cap D)`$ onto $`G=(P(M)+K)/K`$, and since $`K'\subseteq P(M)+K`$, the group $`K'/(K'\cap K)`$ embeds in $`G`$. If $`M/(M\cap D)`$ is infinite, the right-hand index is $`0`$, which every natural number divides. Otherwise $`G`$ is finite and, by Lagrange's theorem, $`[K':K'\cap K]`$ divides $`|G|`$, which divides $`[M:M\cap D]`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/LatticeComplement.lean#L31-L36)

```lean
lemma Filling.submoduleIndex_dvd_of_le (h : D ≤ K.comap P) (h' : K' ≤ M.map P ⊔ K) :
  submoduleIndex K K' ∣ submoduleIndex D M := by
  grw [submoduleIndex, ← relIndex_addSubgroupOf (toAddSubgroup_mono h'),
    relIndex_dvd_index_of_normal]
  simpa [← relIndex.eq_1, sup_toAddSubgroup, map_toAddSubgroup, ← relIndex_comap] using
    relIndex_dvd_of_le_left _ h
```
