---
type: definition
title: "The carry of two classes in $\\mathbb{Q}/\\mathbb{Z}$"
status: draft
depends_on: [grh_frac_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "QZ.carry"
  module: "Lib.ClassField.GaloisCohomology.CyclicClass"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/CyclicClass.lean"
  lines: "29-29"
  statement_hash: "3bbab0f5f039"
  proof_hash: "e624396d5bf0"
---

## Statement

For each $`a,b\in\mathbb{Q}/\mathbb{Z}`$, let $`\{a\},\{b\}\in[0,1)\cap\mathbb{Q}`$ be the [unique representatives](grh_frac_rep.md) of $`a`$ and $`b`$, respectively. We write $`\mathrm{carry}\colon (\mathbb{Q}/\mathbb{Z})\times(\mathbb{Q}/\mathbb{Z})\to\mathbb{Z}`$ for the integer-valued function

```math
\mathrm{carry}(a,b)=\lfloor \{a\}+\{b\}\rfloor.
```

Since $`0\le \{a\}+\{b\}<2`$, the carry is $`0`$ if $`\{a\}+\{b\}<1`$ and $`1`$ if $`\{a\}+\{b\}\ge 1`$, including when the sum equals $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/CyclicClass.lean#L29-L29)

```lean
/-- For a, b in ℚ/ℤ, the integer part of the sum of their representatives in [0,1), an integer
equal to 0 or 1. -/
def QZ.carry b := ⌊fracRep a + fracRep b⌋
```
