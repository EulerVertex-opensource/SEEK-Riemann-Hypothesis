---
type: definition
title: "Archimedean coordinates of a vector in a pointed Hermitian space"
status: draft
depends_on: [grh_vec_at_point, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.archCoords"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "67-68"
  statement_hash: "9d6eb3c3ae46"
  proof_hash: "70d226858143"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a chosen complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w\in V_E^\infty`$. Let $`N`$ be a finite index set, let $`s:N\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,N,s)`$. The data of $`V`$ are a matrix $`J\in\mathrm{Mat}_{N\times N}(E)`$, an invertible adelic matrix $`x\in\mathrm{GL}_N(\mathbb A_E)`$, and the Gram identity $`x^H J_{\mathbb A_E}x=J_{s,\mathbb A}`$. Here $`J_{\mathbb A_E}`$ is the entrywise diagonal adelic image of $`J`$, and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ has diagonal entries $`s(i)`$ at every infinite place and is the identity on the finite adelic factor.

We write $`y\mapsto(x^{-1}y)_\infty`$ for the map $`E^N\to\mathbb C^{V_E^\infty\times N}`$ of archimedean coordinates, an additive monoid homomorphism. For $`y\in E^N`$, $`w\in V_E^\infty`$, and $`i\in N`$, let $`x_w`$ be the matrix obtained by projecting each entry of $`x`$ to its component at $`w`$. The defining coordinates are

```math
\bigl((x^{-1}y)_\infty\bigr)_{(w,i)}
=\sum_{j\in N}(x_w^{-1})_{ij}\,\Phi_w(y_j).
```

Equivalently, embed $`y`$ entrywise into $`\mathbb A_E^N`$, multiply by $`x^{-1}`$ to obtain the [adelic coordinates](grh_vec_at_point.md) $`x^{-1}y`$, and take the $`w`$-component of entry $`i`$. The target is equipped with the Euclidean norm $`\|z\|_2=(\sum_{(w,i)\in V_E^\infty\times N}|z_{(w,i)}|^2)^{1/2}`$. The homomorphism preserves addition and zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L67-L68)

```lean
/-- For a space (J, x), the additive map sending y ∈ E^n to the archimedean components of x⁻¹y
in Euclidean space ℂ^{fn}; its norm is the length of y. -/
noncomputable def Space.archCoords := AddMonoidHom.mk' (G := EuclideanSpace ℂ (_ × n))
    (.toLp 2 fun p ↦ V.vecAtPoint · p.2 |>.1 p.1) (by aesop)
```
