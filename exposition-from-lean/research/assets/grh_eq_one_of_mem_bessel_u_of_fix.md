---
type: lemma
title: "A Bessel unipotent element fixing a normalized frame is the identity"
status: draft
source:
  kind: note
depends_on: [grh_apply_inr_of_mem_bessel_u, grh_mem_bessel_u]
uses_definitions: [grh_bessel_index, grh_e_star, grh_shape_2, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eq_one_of_mem_besselU_of_fix"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "174-178"
  statement_hash: "341144cd7c77"
  proof_hash: "6a5d1cfd006b"
---

## Statement

Let $`A`$ be a commutative ring with involution. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md) consisting of $`\rho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`F=\mathrm{Fin}(\rho)`$ and $`M=\kappa\sqcup\{z\}`$, the [middle index set](../definitions/grh_middle_index.md) $`I_{\mathrm{mid}}`$, where $`\{z\}`$ is a singleton. Let $`I_{\mathrm{Bessel}}=F\sqcup(M\sqcup F)`$ be the [Bessel index set](../definitions/grh_bessel_index.md). For any matrix $`T\in A^{M\times M}`$, set

```math
J=\begin{pmatrix}0&0&I_F\\0&T&0\\I_F&0&0\end{pmatrix},
\qquad G=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^*Jg=J\},
```

where $`I_F`$ is the identity matrix on $`F`$ and $`g^*`$ denotes conjugate transpose. Assign levels $`a`$, $`\rho`$, and $`2\rho-a`$ to the index $`a\in F`$ in the first block, each index in the middle block, and the index $`a\in F`$ in the last block, respectively. Let $`U`$ be the subgroup of $`G`$ whose matrices agree with the identity at every entry $`(i,j)`$ for which $`\mathrm{level}(j)\le\mathrm{level}(i)`$.

Let $`x'\in G`$ and assume $`x'\in U`$. For every matrix $`B\in A^{I_{\mathrm{Bessel}}\times F}`$, if $`x'B=B`$ and the restriction of $`B`$ to the last row block is $`I_F`$, then $`x'=1`$ in $`G`$.

## Proof

Write $`x'`$ in block form for $`F\sqcup M\sqcup F`$. Membership in $`U`$ makes the blocks below the diagonal zero, the middle diagonal block the identity, and the last diagonal block lower unitriangular. The last two row blocks of $`x'B=B`$ force the last diagonal block to be $`I_F`$ and the middle-last block to vanish; then the first two row blocks of $`x'^*Jx'=J`$ force the first diagonal block to be $`I_F`$ and the first-middle block to vanish, and finally the first row block of $`x'B=B`$ forces the first-last block to vanish, so $`x'=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L174-L178)

```lean
/-- An element of the unipotent group 𝖴 that fixes ϱ vectors whose coordinates at e*₁, …, e*_ϱ
form the identity matrix is 1. -/
lemma eq_one_of_mem_besselU_of_fix {B : Matrix 𝔰.BesselIndex (Fin 𝔰.ϱ) A} (h : x'.1.1 * B = B)
    (e : B.toRows₂.toRows₂ = 1) : x' = 1 := by
  have b a := congrFun₂ x'.2 (eStar a)
  ext : 2; simp_all [↓← ext_iff, splitGram, apply_ite star,
    apply_inr_of_mem_besselU hx', -mem_besselU]
```
