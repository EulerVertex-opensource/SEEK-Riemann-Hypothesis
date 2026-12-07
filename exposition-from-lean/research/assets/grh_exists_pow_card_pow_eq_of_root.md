---
type: lemma
title: "Every root is a Frobenius iterate of a given root"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "exists_pow_card_pow_eq_of_root"
  module: "Lib.LocalGL.Green.FrobeniusOrbits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/FrobeniusOrbits.lean"
  lines: "95-96"
---

## Statement

Let $`k`$ be a finite field of cardinality $`q = |k|`$, let $`K`$ be a field extension of $`k`$, let $`P \in k[X]`$ be an irreducible polynomial, and let $`x \in K`$ be a root of $`P`$. Then for every root $`y \in K`$ of $`P`$, there exists $`i \in \mathbb{N}`$ with $`i < \deg P`$ such that

```math
x^{q^i} = y.
```

## Proof

Let $`y`$ be a root of $`P`$ in $`K`$. Irreducibility gives $`P \ne 0`$, so $`y`$ belongs to the multiset of roots of $`P`$ in $`K`$. The Frobenius-orbit formula for the roots of an irreducible polynomial identifies this multiset with the multiset obtained by mapping $`i \mapsto x^{q^i}`$ over the natural numbers $`0 \le i < \deg P`$. Transferring membership across this equality gives an index $`i < \deg P`$ with $`x^{q^i} = y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/FrobeniusOrbits.lean#L95-L96)

```lean
lemma exists_pow_card_pow_eq_of_root {y} : aeval y P = 0 → ∃ i < P.natDegree, x ^ .card k ^ i = y :=
  by simpa [hP.ne_zero] using congr(y ∈ $(aroots_eq_frobenius_orbit hP hx)).mp
```
