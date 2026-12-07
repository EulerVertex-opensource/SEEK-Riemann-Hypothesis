---
type: lemma
title: "Archimedean bound for frame products of near elements"
status: draft
source:
  kind: note
depends_on: [grh_norm_real_frame_gram_le_mul, grh_real_frame_gram_rat_to_inf]
uses_definitions: [grh_filling_is_admissible, grh_filling_is_near, grh_frame_products, grh_shape_n, grh_rat_to_inf, grh_boxed_points, grh_box_size, grh_bessel_size, grh_filling_kappa, grh_real_frame_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.IsNear.norm_frameProducts_le"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "295-300"
  statement_hash: "567276e5fafb"
  proof_hash: "9c111f00c0e2"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic pairs, and put $`n=\varrho+1`$. Let $`E`$ be a CM number field equipped with a chosen embedding $`\Phi_v\colon E\to\mathbb C`$ inducing each infinite place $`v`$. Let $`S`$ be filling data for $`E`$ and $`\mathfrak{s}`$, and let $`\gamma\in G_S(E)`$, the unitary group over $`E`$ of the form with those hyperbolic pairs, identity Gram matrix on $`X_0`$, and Gram entry $`-N`$ at $`z`$, where $`N`$ is the prime of $`S`$. Fix an infinite place $`w`$ of $`E`$ and indices $`a,b\in\{0,\ldots,\varrho\}`$. Let $`b_S`$ denote the real scale of $`S`$. Assume that $`S`$ is admissible and that $`\gamma`$ is near. Then
```math
\left|\Phi_w\bigl(Z(\gamma)_{ab}\bigr)\right|
\le b_S^{5n^2}.
```
Here the frame is $`(e_1,\ldots,e_\varrho,z)`$, indexed from zero, and the [frame product matrix](../definitions/grh_frame_products.md) $`Z(\gamma)`$ has entries $`h_S(f_a,\gamma f_b)`$ for the Hermitian form $`h_S`$ just specified. Nearness means that there is a tuple $`y`$ of points in the complex unitary group $`G_1`$ of the shape, indexed by the infinite places of $`E`$, such that both $`y`$ and $`\gamma_\infty^{-1}y`$ lie in the set $`G_\infty^{\mathrm{box}}`$ of [boxed archimedean points](../definitions/grh_boxed_points.md), where $`\gamma_\infty`$ is the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\gamma`$. A tuple lies in this set when, at each infinite place, its component $`u`$ satisfies $`\|u^{-1}f_i\|_2\le b_S^{2n^2}`$ for every frame index $`i`$ and $`\lVert u\rVert_{\mathsf S}\le b_S^{6n+2}`$, where $`\lVert u\rVert_{\mathsf S}`$ is the [Bessel size](../definitions/grh_bessel_size.md).

## Proof

Write $`B=b_S`$, and let $`\kappa_w`$ be the [real frame parameter](../definitions/grh_filling_kappa.md) of $`S`$ at $`w`$. Choose a tuple $`y`$ witnessing nearness and set $`x=(\gamma_\infty)_w`$. Since multiplication and inversion of tuples are pointwise, the two boxed-point conditions at $`w`$ give
```math
\|y(w)^{-1}f_a\|_2\le B^{2n^2},
\qquad
\|(x^{-1}y(w))^{-1}f_b\|_2\le B^{2n^2}.
```
[The Euclidean norm bound for an entry of the frame Gram matrix](grh_norm_real_frame_gram_le_mul.md), applied to $`x`$, $`y(w)`$, and the indices $`a,b`$, bounds the absolute value of the entry of the complex [frame Gram matrix](../definitions/grh_real_frame_gram.md) $`Z_{\mathfrak s}(x)`$ by the product of these two Euclidean norms. Both norms are nonnegative, so
```math
\left|Z_{\mathfrak s}(x)_{ab}\right|\le B^{4n^2}.
```
Set $`\zeta=\Phi_w(Z(\gamma)_{ab})`$. [The rescaling identity for frame Gram entries](grh_real_frame_gram_rat_to_inf.md) gives
```math
Z_{\mathfrak s}(x)_{ab}
=\frac{\kappa_w^{\varrho-a}\kappa_w^{\varrho-b}}{N}\,\zeta,
```
with the real scalar viewed in $`\mathbb C`$. Both differences in the exponents are nonnegative because $`a,b\le\varrho`$, and the natural number $`N`$ is positive because it is prime. Taking absolute values and using the admissibility bound $`|\kappa_w|\ge1`$ yields
```math
\frac{|\zeta|}{N}
\le \frac{|\kappa_w|^{\varrho-a}|\kappa_w|^{\varrho-b}}{N}|\zeta|
=\left|Z_{\mathfrak s}(x)_{ab}\right|
\le B^{4n^2}.
```
Multiplying by $`N`$ and using the admissibility bound $`N\le B^{60n}`$ gives $`|\zeta|\le B^{4n^2+60n}`$. The filling data give $`\varrho\ge10^5`$, so $`n\ge60`$ and $`60n\le n^2`$. Since the filling data also give $`B\ge1000`$, powers of $`B`$ are nondecreasing in the exponent. Thus $`|\zeta|\le B^{5n^2}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L295-L300)

```lean
lemma IsNear.norm_frameProducts_le [S.IsAdmissible] : S.IsNear γ → ‖Φ w (S.frameProducts γ a b)‖ ≤
  S.b ^ (5 * 𝔰.n ^ 2) | ⟨y, h, k⟩ => (by
  obtain ⟨t⟩ := norm_realFrameGram_le_mul (S.ratToInf γ w) (y w) a b, S.thousand_le_b
  simp [boxedPoints, boxSize, forall_and, -forall_fin_succ'] at *
  nth_grw 1 [← one_le_abs_kappa, h.1, k.1, N_le] at t <;> simp [field] at *
  grw [t]; gcongr <;> nlinarith [S.ϱ_le])
```
