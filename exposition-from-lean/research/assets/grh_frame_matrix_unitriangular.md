---
type: lemma
title: "The Bessel frame submatrix is upper unitriangular"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_matrix, grh_shape_2, grh_split_gram, grh_bessel_u, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameMatrix_unitriangular"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "159-160"
  statement_hash: "ba852aebcd6f"
  proof_hash: "b000ef9fbb5e"
---

## Statement

Let $`A`$ be a commutative ring with involution. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md) with natural number $`\rho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{*\}`$ and let $`T`$ be an $`M\times M`$ matrix over $`A`$. Write $`G`$ for the group of invertible matrices $`x`$ satisfying $`x^*J_Tx=J_T`$, where $`x^*`$ is the conjugate transpose and $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md), which pairs the two $`\mathrm{Fin}(\rho)`$ blocks by identity matrices and has middle block $`T`$. Let $`x\in G`$. If $`x`$ belongs to the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$, then for every $`a\in\mathrm{Fin}(\rho+1)`$ and every $`b\in\mathrm{Fin}(\rho+1)`$ with $`b\le a`$,

```math
x[f,f]_{ab}=(I_{\rho+1})_{ab}.
```

Here $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, and $`x[f,f]`$ is the [frame submatrix](../definitions/grh_frame_matrix.md) of $`x`$, with rows and columns taken in the order of the [Bessel frame](../definitions/grh_bessel_frame.md) $`f`$, consisting of the first $`\rho`$ basis indices followed by the index $`z`$ corresponding to $`*\in M`$.

## Proof

The frame lists indices of levels $`0,1,\ldots,\rho`$ in order, so $`b\le a`$ gives $`\mathrm{lev}(f(b))\le\mathrm{lev}(f(a))`$, and the defining condition of $`\mathsf U`$ gives $`x_{f(a),f(b)}=\delta_{f(a)f(b)}`$. Since $`f`$ is injective, this is $`(I_{\rho+1})_{ab}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L159-L160)

```lean
lemma frameMatrix_unitriangular : x ∈ besselU → ∀ a, ∀ b ≤ a, frameMatrix x a b =
  (1 : Matrix ..) a b := by simp; grind
```
