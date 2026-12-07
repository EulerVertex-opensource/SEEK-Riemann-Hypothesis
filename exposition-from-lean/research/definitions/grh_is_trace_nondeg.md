---
type: definition
title: "Nondegeneracy of the Trace Form on the Span of a Representation"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTraceNondeg"
  module: "Lib.General.LinearAlgebra.CommonEigenvectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/CommonEigenvectors.lean"
  lines: "62-62"
  statement_hash: "6a37bd489522"
  proof_hash: "e3a19d1a4377"
---

## Statement

Let $`k`$ be a field, $`G`$ a group, $`n`$ a finite index set, and $`r\colon G\to\mathrm{GL}_n(k)`$ a group homomorphism. For each $`g\in G`$, let $`R_g\in k^{n\times n}`$ be the underlying matrix of $`r(g)`$. Let $`S=\mathrm{span}_k\{R_g\mid g\in G\}`$ inside $`k^{n\times n}`$, the space of finite $`k`$-linear combinations of these matrices.

We say that the trace form is nondegenerate on the span of $`r(G)`$ if

```math
\forall X\in S,\qquad \bigl(\forall g\in G,\ \mathrm{tr}(XR_g)=0\bigr)\ \Longrightarrow\ X=0.
```

Here $`XR_g`$ is the matrix product and $`\mathrm{tr}(A)=\sum_{i\in n} A_{ii}`$, with the empty sum equal to zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/CommonEigenvectors.lean#L62-L62)

```lean
/-- Non-degeneracy of the trace form on the span of r(G): any x in that span with tr(x r(g)) = 0
for all g is zero. -/
def IsTraceNondeg := ∀ x ∈ span k (.range (r · |>.1)), (∀ g, (x * r g).trace = 0) → x = 0
```
