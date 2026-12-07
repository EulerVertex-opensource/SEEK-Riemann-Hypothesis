---
type: lemma
title: "Membership in the level submodule"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_levelSpace"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "113-113"
---

## Statement

Let $`A`$ be a commutative semiring, let $`G`$ be a group, let $`W`$ be an $`A`$-module, let $`\pi`$ be an $`A`$-linear representation of $`G`$ on $`W`$, let $`K \le G`$ be a subgroup, and let $`\chi : K \to A`$ be a multiplicative monoid homomorphism. Then a vector $`v \in W`$ belongs to the level submodule $`\mathrm{levelSpace}(\pi, K, \chi)`$ if and only if $`\pi(k) v = \chi(k) v`$ for all $`k \in K`$.

## Proof

The level submodule is defined by taking its underlying set to be
```math
\{w\in W\mid \pi(k)w=\chi(k)w\text{ for every }k\in K\}.
```
For each $`k`$, both sides are $`A`$-linear in $`w`$. $`\pi(k)`$ is linear by hypothesis, and multiplication by $`\chi(k)`$ is linear because $`A`$ is commutative. Thus zero satisfies every equation, and sums and scalar multiples of simultaneous solutions do as well. Membership of $`v`$ in this underlying set is exactly the stated condition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L113-L113)

```lean
@[simp] lemma mem_levelSpace {χ v} : v ∈ levelSpace π K χ ↔ ∀ k, π k.1 v = χ k • v := .rfl
```
