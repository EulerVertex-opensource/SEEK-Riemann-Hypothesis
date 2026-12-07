---
type: lemma
title: "The cusp constant is at least one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cusp_const]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "one_le_cuspConst"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "65-66"
  statement_hash: "bc42dafe1c27"
  proof_hash: "0b3e0d7f983d"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`w`$ of $`E`$, of a complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing $`w`$. Let $`n`$ be a finite set and let $`N\in\mathbb N`$. Write $`f`$ for the number of infinite places of $`E`$, $`m`$ for the cardinality of $`n`$, and $`\mathrm{rd}(E)`$ for the root discriminant of $`E`$. Then

```math
1\le C_{\mathrm{cusp}}(E,n,N)
=8fm\mathrm{rd}(E)+\bigl(48m^6f^2N+1\bigr),
```

where $`C_{\mathrm{cusp}}(E,n,N)`$ is the [cusp constant](../definitions/grh_cusp_const.md), and the counts and $`N`$ are viewed as real numbers in the formula.

## Proof

The root discriminant $`\mathrm{rd}(E)=|d_E|^{1/d}`$ (where $`d_E`$ is the discriminant of the ring of integers of $`E`$ and $`d=[E:\mathbb Q]`$) is nonnegative, as are $`f`$, $`m`$ and $`N`$, so $`C_{\mathrm{cusp}}(E,n,N)-1=8fm\mathrm{rd}(E)+48m^6f^2N\ge0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L65-L66)

```lean
lemma _root_.one_le_cuspConst : 1 ≤
  cuspConst E n N := by rw [cuspConst, rootDiscr, ← add_assoc]; bound
```
