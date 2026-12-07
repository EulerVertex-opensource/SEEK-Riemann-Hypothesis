---
type: definition
title: "Finite adelic frame for a matrix over a CM field"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsFrameFor"
  module: "Lib.Shimura.Uniformisation.Frames"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/Frames.lean"
  lines: "35-35"
  statement_hash: "56c9f8ca6241"
  proof_hash: "93afac684fca"
---

## Statement

Let $`E`$ be a CM number field and $`n`$ a finite index set, possibly empty. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$. Given a matrix $`\beta\in\mathrm{Mat}_{n\times n}(E)`$ and an invertible matrix $`x\in\mathrm{GL}_n(\mathbb A_{E,f})`$, let $`\beta_f`$ be obtained by applying the canonical map $`E\to\mathbb A_{E,f}`$ to each entry of $`\beta`$. Let $`x^*`$ be the conjugate transpose of the underlying matrix of $`x`$, using the involution on $`\mathbb A_{E,f}`$ induced by CM conjugation on $`E`$. Write $`\widehat{\mathbb Z}=\prod_p\mathbb Z_p`$ for the subring of $`\mathbb A_{\mathbb Q,f}`$ consisting of adeles integral at every finite place, and let $`\iota_{E/\mathbb Q}\colon\mathbb A_{\mathbb Q,f}\to\mathbb A_{E,f}`$ be the map on finite adeles induced by $`\mathbb Q\hookrightarrow E`$.

We say that $`x`$ is a frame for $`\beta`$ if there exists a unit $`\varepsilon\in\widehat{\mathbb Z}^{\times}`$ such that

```math
x^*\beta_f x=\iota_{E/\mathbb Q}(\varepsilon)I_n.
```

In this equality, $`x`$ on the left denotes its underlying matrix, and $`\iota_{E/\mathbb Q}(\varepsilon)`$ is the image of the underlying finite rational adele of the unit $`\varepsilon`$. The right-hand side is its scalar multiple of the identity matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/Frames.lean#L35-L35)

```lean
/-- x in GL_n of the finite adeles of E is a frame for the matrix β over E: xᴴβx is a scalar
matrix ε·1 with ε a unit of the profinite integers Ẑ. -/
def IsFrameFor := ∃ ε : (Ô ℚ)ˣ, xᴴ * β.map (algebraMap ..) * x.1 = finAdeleIncl ℚ E ε • 1
```
