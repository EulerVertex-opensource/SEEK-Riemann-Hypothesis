---
type: lemma
title: "Frame Gram entries as inner products of translated frame vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_real_frame_gram, grh_frame_vector, grh_shape_j1, grh_form_frame_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realFrameGram_eq_inner"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "80-82"
  statement_hash: "8715610461e1"
  proof_hash: "011ffd55cbd0"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Put $`I=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\})`$, where $`z`$ is the extra middle index. Let $`J_{T_1}`$ be the [Gram matrix](../definitions/grh_shape_j1.md) on $`\mathbb C^I`$ that pairs the two outer blocks by identity matrices, is the identity on the $`\kappa`$ block, has entry $`-1`$ at $`z`$, and has all other entries zero. Let $`G_1=\{g\in\mathrm{GL}(\mathbb C^I):g^*J_{T_1}g=J_{T_1}\}`$, where $`g^*`$ is the conjugate transpose. For $`j\in\{0,\ldots,\varrho\}`$, let $`f_j`$ be the $`j`$-th coordinate vector in the first outer block when $`j<\varrho`$, and the coordinate vector at $`z`$ when $`j=\varrho`$. For $`g\in G_1`$ write $`g^{-1}f_j`$ for the [moved frame vector](../definitions/grh_frame_vector.md), viewed in the standard complex Euclidean space, and $`Z_{\mathfrak s}(g)_{j,k}=f_j^*J_{T_1}g f_k`$ for the entries of the [frame Gram matrix](../definitions/grh_real_frame_gram.md) $`Z_{\mathfrak s}(g)`$. Then for every $`x,y'\in G_1`$ and every $`a',b\in\{0,\ldots,\varrho\}`$,

```math
Z_{\mathfrak s}(x)_{a',b}=\big\langle y'^{-1}f_{a'},\,J_{T_1}(x^{-1}y')^{-1}f_b\big\rangle_{\mathbb C},
```

where the inner product is conjugate-linear in its first argument and $`J_{T_1}`$ acts by matrix-vector multiplication.

## Proof

By the definition of the [frame submatrix](../definitions/grh_form_frame_gram.md), $`Z_{\mathfrak s}(x)_{a',b}`$ is the entry of $`J_{T_1}x`$ in the row and column selected by $`a'`$ and $`b`$. Multiplication on the left by $`f_{a'}^*`$ selects that row, and multiplication on the right by $`f_b`$ selects that column. Set $`u=(y')^{-1}\in G_1`$. The group inverse rule gives $`(x^{-1}y')^{-1}=ux`$, so the two vectors in the claimed inner product are $`uf_{a'}`$ and $`uxf_b`$. Since $`u\in G_1`$, the defining equation of $`G_1`$ gives $`u^*J_{T_1}u=J_{T_1}`$. Using the coordinate formula $`\langle p,q\rangle_{\mathbb C}=\sum_{i\in I}\overline{p_i}q_i`$, the conjugate-transpose rule for products, and associativity, we obtain

```math
\begin{aligned}
\big\langle uf_{a'},J_{T_1}uxf_b\big\rangle_{\mathbb C}
&=(uf_{a'})^*J_{T_1}uxf_b\\
&=f_{a'}^*(u^*J_{T_1}u)xf_b\\
&=f_{a'}^*J_{T_1}xf_b\\
&=Z_{\mathfrak s}(x)_{a',b}.
\end{aligned}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L80-L82)

```lean
lemma realFrameGram_eq_inner : realFrameGram x a' b = ⟪frameVector y' a',
  toEuclideanLin 𝔰.J₁ (frameVector (x⁻¹ * y') b)⟫_ℂ :=
  congr(($(y'⁻¹.2.symm) * x) _ _).trans (by simp_rw [mul_assoc]; apply dotProduct_comm)
```
