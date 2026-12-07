---
type: definition
title: "The section frame matrix"
status: draft
depends_on: [grh_frame_cols, grh_section_coeff, grh_dual_frame_cols, grh_diag_last]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sectionFrame"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "44-44"
  statement_hash: "9836c9a20a62"
  proof_hash: "f3bb91174120"
---

## Statement

Fix a shape $`\mathfrak{s}`$ consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`n=\varrho+1`$ and let $`I=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\})`$ be the ambient basis index set. Write $`e_1,\ldots,e_\varrho`$ and $`e_1^*,\ldots,e_\varrho^*`$ for the standard basis vectors in the first and last blocks, respectively. Write $`x_{k_0}`$ for the standard basis vector indexed by $`k_0`$ and $`z`$ for the one indexed by $`*`$. Form the [frame matrix](grh_frame_cols.md) and the [dual frame matrix](grh_dual_frame_cols.md)

```math
\mathbf f=[e_1\ \cdots\ e_\varrho\ z],\qquad \mathbf f'=[e_1^*\ \cdots\ e_\varrho^*\ x_{k_0}].
```

For $`u\in\mathbb C`$, let $`D(u)=\mathrm{diag}(1,\ldots,1,u)`$, the [diagonal matrix](grh_diag_last.md) with $`\varrho`$ initial ones. Let $`Z`$ be any complex matrix with rows and columns indexed by $`\{0,\ldots,n-1\}`$. The optional matrix argument $`W`$ has the same domain as $`Z`$ and defaults to the conjugate transpose $`Z^{\mathrm H}`$. The optional scalar argument $`s\in\mathbb C`$ defaults to the principal complex square root $`\sqrt{1-(Z^{-1})_{\varrho,\varrho}(W^{-1})_{\varrho,\varrho}}`$, evaluated using the supplied or default $`W`$. Matrix inversion uses the convention that a singular matrix has inverse equal to the zero matrix.

With $`I_n`$ denoting the identity matrix, let $`\Upsilon(Z,W)`$ be the [section coefficient matrix](grh_section_coeff.md)

```math
\Upsilon(Z,W)=D(0)-I_n-D(0)W^{-1}\bigl(I_n-D(1/2)\bigr)Z^{-1}D(2).
```

We write $`\gamma_{Z,W,s}\mathbf f`$ for the section frame, the complex matrix with rows indexed by $`I`$ and columns indexed by $`\{0,\ldots,n-1\}`$ defined by

```math
\gamma_{Z,W,s}\mathbf f=\bigl(\mathbf f\,\Upsilon(Z,W)+\mathbf f'D(s)\bigr)Z.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L44-L44)

```lean
/-- The matrix (F·Y + F'·diag(1, …, 1, s))·Z, with F the frame, F' = (e*₁, …, e*_ϱ, x_{k₀}), Y =
`sectionCoeff`; its columns are the images of the frame under γ_Z. -/
def sectionFrame := (𝔰.frameCols * sectionCoeff Z W + 𝔰.dualFrameCols * @diagLast 𝔰 s) * Z
```
