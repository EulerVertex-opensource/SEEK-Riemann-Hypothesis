---
type: definition
title: "Gram Matrix of the Bessel Frame and Its Translate"
status: draft
depends_on: [grh_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realFrameGram"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "64-64"
  statement_hash: "7c87944bd65c"
  proof_hash: "16fc8adeb859"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. The ambient complex coordinate space has basis indexed by $`F\sqcup(\kappa\sqcup\{z\})\sqcup F`$, where $`F=\{0,\ldots,\varrho-1\}`$. Write $`e_0,\ldots,e_{\varrho-1}`$ and $`e_0^*,\ldots,e_{\varrho-1}^*`$ for the basis vectors of the first and last summands. In this three-block order, the ambient Gram matrix is

```math
J_{T_1}=\begin{pmatrix}0&0&I_{\varrho}\\0&\mathrm{diag}(I_\kappa,-1)&0\\I_{\varrho}&0&0\end{pmatrix}.
```

For $`y\in G_1=U(J_{T_1})`$, the complex unitary subgroup of the ambient general linear group for $`J_{T_1}`$, let $`Y`$ be the underlying complex matrix of $`y`$. Define $`f_i=e_i`$ for $`0\le i<\varrho`$ and $`f_{\varrho}=z`$. We write $`Z_{\mathfrak s}(y)`$ for the complex matrix whose rows and columns are indexed by $`\{0,\ldots,\varrho\}`$ and whose entries are

```math
Z_{\mathfrak s}(y)_{ij}=(J_{T_1}Y)_{f_i,f_j},\qquad i,j\in\{0,\ldots,\varrho\}.
```

Here the subscripts $`f_i,f_j`$ denote the ambient basis indices of the corresponding frame vectors. Equivalently, the $`(i,j)`$ entry is the form pairing $`h(f_i,Yf_j)`$ for the Gram matrix $`J_{T_1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L64-L64)

```lean
/-- For y∈G₁, the (ϱ+1)×(ϱ+1) complex matrix Z(y) of products h(f_j, y f_l) of the frame with
its translate. -/
abbrev realFrameGram := (𝔰.middleGram 1).frameGram y.1.1
```
