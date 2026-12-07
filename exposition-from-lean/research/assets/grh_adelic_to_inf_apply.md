---
type: lemma
title: "Matrix entries of the adelic-to-infinite homomorphism"
status: draft
source:
  kind: note
depends_on: [grh_gram_basis_scale_gl, grh_basis_scale_ne_zero]
uses_definitions: [grh_adelic_to_inf, grh_basis_scale, grh_basis_scale_gl, grh_filling_2, grh_filling_kappa]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.adelicToInf_apply"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "320-321"
  statement_hash: "b850b98d116f"
  proof_hash: "e045770f5107"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Fix a [filling datum](../definitions/grh_filling_2.md) $`S`$ for $`(E,\mathfrak s)`$, and write $`N`$ for its prime. Write $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ for the basis index set, with the two copies of $`\{0,\ldots,\varrho-1\}`$ indexing the $`e_a`$ and $`e_a^*`$, respectively.

Let $`\gamma\in G_S(\mathbb A_E)`$, the group of invertible $`I\times I`$ adelic matrices preserving the Gram matrix with $`\varrho`$ hyperbolic pairs, the identity on $`X_0`$, and entry $`-N`$ at $`z`$. Here $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. For an infinite place $`v`$, write $`\gamma_{ij,v}`$ for the $`v`$-component of the adelic entry $`\gamma_{ij}`$. Write $`\lambda_v(i)`$ for the complex [normalized basis scales](../definitions/grh_basis_scale.md). These are $`\kappa_v^{\varrho-a}/\sqrt{N}`$ on $`e_a`$, $`1`$ on $`\kappa`$, $`1/\sqrt{N}`$ on $`z`$, and the reciprocal of the scale on $`e_a`$ on $`e_a^*`$, where $`\kappa_v`$ is the [real number](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$ and the real values are viewed in $`\mathbb C`$. The exponent is natural-number subtraction with $`a<\varrho`$.

For every infinite place $`v`$ and every $`i,j\in I`$, the underlying matrix of the $`v`$-component of the [normalized archimedean projection](../definitions/grh_adelic_to_inf.md) $`\gamma_\infty`$ satisfies
```math
\bigl((\gamma_\infty)_v\bigr)_{ij}
=\gamma_{ij,v}\,\frac{\lambda_v(j)}{\lambda_v(i)}.
```

## Proof

Fix $`v,i,j`$. Let $`M_v`$ be the underlying complex matrix obtained by applying to $`\gamma`$ the entrywise homomorphism of unitary groups used in the definition of $`\gamma_\infty`$. This map applies the ring homomorphism $`a\mapsto a_v`$ entry by entry, so $`(M_v)_{ij}=\gamma_{ij,v}`$.

Let $`D_v`$ be the underlying matrix of the [diagonal matrix of normalized basis scales](../definitions/grh_basis_scale_gl.md) $`\mathrm{diag}(\lambda_v)`$. By the definition of the diagonal homomorphism, it is diagonal with entries $`\lambda_v(k)`$ for $`k\in I`$. Each entry is nonzero by the [nonvanishing of the normalized basis scales](grh_basis_scale_ne_zero.md). Thus the diagonal matrix with entries $`\lambda_v(k)^{-1}`$ is its inverse, since their product in either order is the identity.

One has $`D_v^*J_ND_v=J_1`$ [↗](grh_gram_basis_scale_gl.md), where $`J_N`$ is the complex Gram matrix with entry $`-N`$ at $`z`$ and $`J_1`$ is the one with entry $`-1`$ there. The conjugation isomorphism $`\mathrm{Ad}_{D_v}`$ for this identity sends a matrix preserving $`J_1`$ to one preserving $`J_N`$ by $`g\mapsto D_v gD_v^{-1}`$. The definition of $`\gamma_\infty`$ uses its inverse after evaluating at $`v`$. Hence the underlying matrix at $`v`$ is $`D_v^{-1}M_vD_v`$.

In the $`(i,j)`$ entry, left multiplication by $`D_v^{-1}`$ selects row $`i`$ and multiplies it by $`\lambda_v(i)^{-1}`$, and right multiplication by $`D_v`$ selects column $`j`$ and multiplies it by $`\lambda_v(j)`$. Thus
```math
(D_v^{-1}M_vD_v)_{ij}
=\lambda_v(i)^{-1}(M_v)_{ij}\lambda_v(j)
=\gamma_{ij,v}\,\frac{\lambda_v(j)}{\lambda_v(i)},
```
using commutativity in $`\mathbb C`$ in the last equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L320-L321)

```lean
lemma adelicToInf_apply : (S.adelicToInf γ v).1 i j = (γ.1 i j).1 v *
  (S.basisScale v j / S.basisScale v i) := by simp! [adelicToInf, basisScaleGL, U.map, diagGL]
```
