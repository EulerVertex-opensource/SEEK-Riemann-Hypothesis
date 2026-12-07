---
type: lemma
title: "The Schur determinant exponent vanishes for identical index families"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rank_at, grh_schur_det_exp]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "schurDetExp_self"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "110-110"
---

## Statement

Let $`\Phi`$ be a set of places, let $`n=(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. Then the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) $`\tau\mapsto e^{\mathrm{sch}}_\tau`$ for the pair of families $`(n,n)`$ and $`\kappa`$ is identically zero: $`e^{\mathrm{sch}}_\tau=0`$ for every $`\tau\in\Phi`$. Here the two [cardinalities](../definitions/grh_rank_at.md) at each $`\tau`$ are both $`|n_\tau|`$.

## Proof

By definition, the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) at $`\tau`$ equals $`\kappa_\tau(|n_\tau|)`$ only when $`|n_\tau|<|n'_\tau|`$, and $`0`$ otherwise. For the pair $`(n,n)`$ both cardinalities are $`|n_\tau|`$, so the strict inequality fails and $`e^{\mathrm{sch}}_\tau=0`$ for every $`\tau\in\Phi`$.

## Formalization

```lean
@[simp] lemma schurDetExp_self : schurDetExp n n κ = 0
```
