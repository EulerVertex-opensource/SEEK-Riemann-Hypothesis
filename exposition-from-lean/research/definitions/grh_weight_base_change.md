---
type: definition
title: "Base change of a weight"
status: draft
depends_on: [grh_weight_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Weight.baseChange"
  module: "Lib.GaloisRep.BaseChange.BaseChangeWeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeWeight.lean"
  lines: "123-124"
  statement_hash: "ac2e5795ee65"
  proof_hash: "238890f52036"
---

## Statement

Let $`E`$ and $`E'`$ be fields with an $`E`$-algebra structure on $`E'`$, and write $`\iota\colon E\to E'`$ for its structure map. A [weight](grh_weight_2.md) on $`E`$ is a pair $`\kappa=(c,d)`$ with $`c\colon V_E^\infty\to\mathbb N\to\mathbb N`$ and $`d\colon V_E^\infty\to\mathbb Z`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. At an infinite place $`v`$ of $`E`$, $`c(v)(h)`$ records the number of columns of height $`h`$ for each $`h\in\mathbb N`$, and $`d(v)`$ is the determinant exponent. We write $`\kappa_{E'}=(c',d')`$ for the base change of $`\kappa`$, the weight on $`E'`$ defined by the following formulas. For each infinite place $`v'`$ of $`E'`$, let $`v`$ be the infinite place of $`E`$ below $`v'`$, obtained by pulling $`v'`$ back along $`\iota`$. Then $`c'(v')(h)=c(v)(h)`$ for every $`h\in\mathbb N`$ and $`d'(v')=d(v)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeWeight.lean#L123-L124)

```lean
/-- Base change of a weight κ from E to E': its column numbers and determinant exponent at an
infinite place are those of κ at the place of E below. -/
noncomputable def Weight.baseChange (κ : Weight E) : Weight E' :=
  ((κ.1 <| ·.comap (algebraMap ..)), (κ.2 <| ·.comap (algebraMap ..)))
```
