---
type: definition
title: "Rational representative modulo integers in the unit interval"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "QZ.fracRep"
  module: "Lib.ClassField.GaloisCohomology.CyclicClass"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/CyclicClass.lean"
  lines: "25-25"
  statement_hash: "53f6f3227de3"
  proof_hash: "3edfb7850cd3"
---

## Statement

For each class $`a\in\mathbb{Q}/\mathbb{Z}`$, we write $`\{a\}`$ for the unique rational number $`r`$ such that $`0\le r<1`$ and $`r+\mathbb{Z}=a`$. It is the value at $`a`$ of the bijection between $`\mathbb{Q}/\mathbb{Z}`$ and the half-open interval $`[0,1)\cap\mathbb{Q}`$ that sends each class of the quotient of period $`1`$ to its representative in that interval.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/CyclicClass.lean#L25-L25)

```lean
/-- For a class a in ℚ/ℤ, its unique rational representative in the interval [0,1). -/
def QZ.fracRep := (a.equivIco 1 0).1
```
