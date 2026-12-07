---
type: definition
title: "A chosen saturating matrix over the finite adeles"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "saturatingElem"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "52-52"
  statement_hash: "f1f6b38a6b84"
  proof_hash: "f2863066692c"
---

## Statement

Let $`E`$ be a number field, let $`\iota`$ be a finite index set, and let $`g\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles whose component at every finite place $`w`$ lies in the ring of integers of the completion $`E_w`$, and put $`S=\mathrm{Mat}_{\iota}(\widehat{\mathcal O}_E)`$, viewed as a subring of $`\mathrm{Mat}_{\iota}(\mathbb A_{E,f})`$.

We write $`u_g`$ for the chosen saturating matrix of $`g`$: a fixed choice of a matrix $`u\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$ satisfying the following condition, expressed in the ambient matrix ring:

```math
u\in S\quad\land\quad gu\in S\quad\land\quad\bigl(\exists\ell\in S\;\exists m\in S,\ u^{-1}=\ell+mg\bigr).
```

Here $`u^{-1}`$ is the inverse matrix. [Such a matrix exists](../assets/grh_exists_saturating.md), which makes the choice possible. The choice records only $`u`$ and the fact that it satisfies the condition; $`\ell`$ and $`m`$ are existentially quantified and not part of the data.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L52-L52)

```lean
/-- For g in GL_ι(𝔸_f), a chosen u in GL_ι(𝔸_f) with u and gu integral and u⁻¹ = l + mg for some
integral matrices l, m (`Sat`). -/
def saturatingElem := (nonempty_subtype.2 (Sat.exists_saturating g)).some
```
