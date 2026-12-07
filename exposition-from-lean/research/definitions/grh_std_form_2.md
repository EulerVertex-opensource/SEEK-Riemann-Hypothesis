---
type: definition
title: "Standard diagonal matrix over the adelic coefficient ring"
status: draft
depends_on: [grh_a]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdForm"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "126-126"
  statement_hash: "900df154ebfd"
  proof_hash: "0ceddaf55191"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be any index set, and let $`s\colon n\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{-1,1\}`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ associated with its ring of integers $`\mathcal O_E`$. The coefficient ring is the [ring](grh_a.md)
```math
\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f},
```
with a complex coordinate at every infinite place of $`E`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. We write $`J_{s,\mathbb A}`$ for the standard form: the $`n\times n`$ matrix over $`\mathbb A_E`$ whose entry at $`(i,j)`$ is
```math
(J_{s,\mathbb A})_{ij}=
\begin{cases}
\bigl(v\mapsto s(i),\,1_{\mathbb A_{E,f}}\bigr), & i=j,\\
\bigl(v\mapsto 0,\,0_{\mathbb A_{E,f}}\bigr), & i\ne j,
\end{cases}
```
where $`v`$ ranges over the infinite places of $`E`$ and $`s(i)`$ is viewed as a complex number via its underlying integer. Thus each infinite coordinate is the diagonal matrix with entries $`s(i)`$, and the finite adelic component is the identity matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L126-L126)

```lean
/-- The diagonal adelic matrix that is diag(s) at every infinite place and the identity at the
finite places. -/
def stdForm := diagonal (α := 𝔸 E) fun i ↦ (fun _ ↦ s i, 1)
```
