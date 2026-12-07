---
type: definition
title: "Hermitian products of a frame with its unitary image"
status: draft
depends_on: [grh_filling_g_2, grh_rat_middle, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameProducts"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "107-107"
  statement_hash: "d1f07b4fc60d"
  proof_hash: "e696aba33c39"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and use its CM involution for conjugation. Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak{s}`$, and write $`N`$ for the prime of $`S`$, viewed in $`E`$ in the matrices below.

Put $`I=\{0,\ldots,\varrho-1\}`$, with $`I=\varnothing`$ if $`\varrho=0`$. In the basis consisting of $`(e_i)_{i\in I}`$, the middle block indexed by $`\kappa`$ followed by $`z`$, and $`(e_i^*)_{i\in I}`$, the Hermitian Gram matrix is
```math
J=\begin{pmatrix}
0&0&I_{\varrho}\\
0&\mathrm{diag}(I_{\kappa},-N)&0\\
I_{\varrho}&0&0
\end{pmatrix}.
```
Its middle block is the [standard Gram matrix of the middle summand](grh_rat_middle.md). For $`\gamma\in G_S(E)`$, the [unitary group of the filling form](grh_filling_g_2.md), so that $`\gamma`$ is an invertible matrix in this basis satisfying $`\gamma^*J\gamma=J`$, we write $`Z(\gamma)`$ for the frame products: the $`E`$-valued matrix whose rows and columns are indexed by $`\{0,\ldots,\varrho\}`$. Set $`f_j=e_j`$ for $`j<\varrho`$ and $`f_{\varrho}=z`$. Its entries are
```math
Z(\gamma)_{j\ell}=(J\gamma)_{f_j,f_\ell}=h(f_j,\gamma f_\ell),\qquad 0\le j,\ell\le\varrho,
```
where the subscripts $`f_j,f_\ell`$ denote the corresponding basis labels and $`h(x,y)=\overline{x}^{\mathsf T}Jy`$ for column vectors $`x,y`$. The symbol $`\gamma^*`$ denotes conjugate transpose.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L107-L107)

```lean
/-- For a rational element γ of the unitary group, the matrix Z(γ) = (h(f_j, γf_l)) of products
between the frame and its image under γ. -/
abbrev frameProducts (γ : S.G E) := (S.ratMiddle E).frameGram γ
```
