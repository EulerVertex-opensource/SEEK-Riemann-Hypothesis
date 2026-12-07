---
type: definition
title: "Section Matrix in Bessel Coordinates"
status: draft
depends_on: [grh_section_frame, grh_frame_cols, grh_section_coeff, grh_diag_last, grh_dual_frame_cols]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sectionMatrix"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "48-49"
  statement_hash: "562a233a1382"
  proof_hash: "a299102258c0"
---

## Statement

A shape consists of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`n=\varrho+1`$ and let $`B`$ be the disjoint union of three ordered blocks: $`\varrho`$ indices for $`e_1,\ldots,e_\varrho`$, the indices $`\kappa`$ for the vectors $`x_j`$ together with one extra index for $`z`$, and $`\varrho`$ indices for $`e_1^*,\ldots,e_\varrho^*`$. These vectors are the corresponding standard coordinate vectors in $`\mathbb C^B`$. Let $`F=[e_1,\ldots,e_\varrho,z]`$ and $`F'=[e_1^*,\ldots,e_\varrho^*,x_{k_0}]`$ be the $`B`$-by-$`n`$ [frame](grh_frame_cols.md) and [dual frame](grh_dual_frame_cols.md) matrices, with these ordered columns.

For $`a\in\mathbb C`$, set $`D(a)=\mathrm{diag}(1,\ldots,1,a)`$, the [diagonal matrix](grh_diag_last.md) with $`\varrho`$ initial ones. For any complex $`n`$-by-$`n`$ matrix $`A`$, write $`c(A)`$ for the last diagonal entry of $`A^{-1}`$. Matrix inversion is totalized by taking the inverse of a singular matrix to be the zero matrix. Scalar inversion uses $`0^{-1}=0`$. Write $`A^{\mathrm H}`$ for the conjugate transpose and use the principal complex square root.

Given any complex $`n`$-by-$`n`$ matrix $`Z`$, take an optional complex $`n`$-by-$`n`$ matrix $`W`$ with default $`Z^{\mathrm H}`$. Set $`t=\sqrt{1-c(Z)c(W)}`$ and take an optional scalar $`s\in\mathbb C`$ with default $`t`$. For complex $`n`$-by-$`n`$ matrices $`A,C`$, let $`\Upsilon(A,C)`$ be the [section coefficient matrix](grh_section_coeff.md)

```math
\Upsilon(A,C)=D(0)-I_n-D(0)C^{-1}\bigl(I_n-D(1/2)\bigr)A^{-1}D(2).
```

The [section frame](grh_section_frame.md) of $`(Z,W)`$ is taken with its own default scalar $`t`$, so its value is

```math
S=\gamma_{Z,W,t}\mathbf f=\bigl(F\Upsilon(Z,W)+F'D(t)\bigr)Z.
```

We write $`\gamma_{Z,W,s}`$ for the section matrix, the complex $`B`$-by-$`B`$ matrix

```math
\gamma_{Z,W,s}
=I_B+(S-F)F^{\mathrm H}
+\Bigl(\bigl(FW^{-1}-S\Upsilon(W,Z)\bigr)D(s^{-1})-F'\Bigr)(F')^{\mathrm H}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L48-L49)

```lean
/-- The matrix 1 − FFᴴ − F'F'ᴴ + SFᴴ + (FW⁻¹ − S·Y(W, Z))·diag(1, …, 1, s⁻¹)·F'ᴴ, with S =
`sectionFrame`, Y = `sectionCoeff`; by default W = Zᴴ, s = √δ. -/
def sectionMatrix := 1 + (sectionFrame Z W - 𝔰.frameCols) * 𝔰.frameColsᴴ + ((𝔰.frameCols * W⁻¹ -
  sectionFrame Z W * sectionCoeff W Z) * @diagLast 𝔰 s⁻¹ - 𝔰.dualFrameCols) * 𝔰.dualFrameColsᴴ
```
