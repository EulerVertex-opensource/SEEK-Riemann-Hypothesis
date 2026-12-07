---
type: lemma
title: "Inverting the diagonal matrix formed from the square root of the corner defect"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_diag_last, grh_corner_defect, grh_shape_open_cell]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "diagLast_sqrt_mul_inv"
  module: "New.RealPlace.GramSection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSection.lean"
  lines: "49-50"
  statement_hash: "0cc89dc84b08"
  proof_hash: "405477653f33"
---

## Statement

Let $`\mathfrak s`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`n=\varrho+1`$. Let $`Z`$ be a complex $`n\times n`$ matrix in the [open cell](../definitions/grh_shape_open_cell.md) $`\mathbb D_{\mathfrak s}`$. Thus $`\det Z\ne 0`$ and $`|\xi|<1`$, where $`\xi=(Z^{-1})_{n,n}`$ is the last diagonal entry of $`Z^{-1}`$ in one-based indexing. Set $`d=1-|\xi|^2`$, the [corner defect](../definitions/grh_corner_defect.md), and let $`a`$ be the nonnegative real square root of $`d`$, viewed as a complex scalar. For $`x\in\mathbb C`$, write $`D(x)=\mathrm{diag}(1,\ldots,1,x)`$ for the [diagonal matrix with last entry](../definitions/grh_diag_last.md) $`x`$, with $`n-1`$ initial ones. Then
```math
D(a)D(a^{-1})=I_n.
```
Here $`a^{-1}`$ denotes the complex scalar inverse, with the convention $`0^{-1}=0`$.

## Proof

Write $`r=|\xi|`$. The open-cell hypothesis gives $`0\le r<1`$, so $`1-r>0`$ and $`1+r>0`$. Their product is $`d=1-r^2>0`$. Therefore the nonnegative real square root of $`d`$ is strictly positive, and its image $`a`$ in $`\mathbb C`$ is nonzero. In particular, $`aa^{-1}=1`$.

In the entry formula for the product $`D(a)D(a^{-1})`$, a term indexed by $`k`$ can be nonzero only if $`k`$ equals both the row and the column index, since both factors are diagonal. Thus every off-diagonal entry is zero. Each diagonal entry before the last is $`1\cdot 1=1`$, and the last is $`aa^{-1}=1`$. This also covers $`n=1`$, when the last entry is the only entry. Hence the product is $`I_n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSection.lean#L49-L50)

```lean
lemma diagLast_sqrt_mul_inv :
  @diagLast 𝔰 √(cornerDefect Z) * diagLast (√(cornerDefect Z))⁻¹ = 1 := by aesop
```
