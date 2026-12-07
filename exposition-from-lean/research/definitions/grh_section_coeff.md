---
type: definition
title: "Section coefficient matrix"
status: draft
depends_on: [grh_diag_last]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sectionCoeff"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "39-40"
  statement_hash: "8650dfa8aafa"
  proof_hash: "a92e87cb9f37"
---

## Statement

A shape $`\mathfrak{s}`$ consists of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Set $`n=\varrho+1`$. A frame matrix of shape $`\mathfrak{s}`$ is a complex $`n\times n`$ matrix indexed by $`\{0,\ldots,\varrho\}`$. For any two such matrices $`Z`$ and $`W`$, with $`W`$ defaulting to the conjugate transpose $`Z^*`$ when omitted, define $`D(t)=\mathrm{diag}(1,\ldots,1,t)`$ for $`t\in\mathbb C`$, the [diagonal matrix with last entry](grh_diag_last.md) $`t`$. We write $`\Upsilon(Z,W)`$ for the section coefficient matrix

```math
\Upsilon(Z,W)=D(0)-I_n-D(0)W^{-1}\bigl(I_n-D(1/2)\bigr)Z^{-1}D(2).
```

The inverse is the total matrix inverse, which is the zero matrix for a singular input. With $`\ell=\varrho`$ denoting the last index, the last row is zero except for a $`-1`$ in column $`\ell`$. For every row $`a<\ell`$ and every column $`0\le b\le\ell`$, the entry is

```math
\bigl(\Upsilon(Z,W)\bigr)_{ab}
=
\begin{cases}
-\tfrac12(W^{-1})_{a\ell}(Z^{-1})_{\ell b}, & b<\ell,\\
-(W^{-1})_{a\ell}(Z^{-1})_{\ell b}, & b=\ell.
\end{cases}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L39-L40)

```lean
/-- For Z and W (by default Zᴴ), the matrix with last row (0, …, 0, −1) and other entries
−(W⁻¹)_{a,last}(Z⁻¹)_{last,b}, halved unless b is last. -/
def sectionCoeff := diagLast (𝔰 := 𝔰) 0 - 1 - diagLast (𝔰 :=
  𝔰) 0 * W⁻¹ * (1 - diagLast (𝔰 := 𝔰) 2⁻¹) * Z⁻¹ * diagLast (𝔰 := 𝔰) 2
```
