---
type: lemma
title: "Left invariance of Bessel size under the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_size]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselSize_besselS_mul"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "44-45"
  statement_hash: "468e0b30b3e9"
  proof_hash: "033f2f109e03"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`G_1`$ be the complex unitary group for the Hermitian Gram matrix that pairs $`e_j`$ with $`e_j^*`$ in $`\varrho`$ hyperbolic planes, is the identity on $`X_0`$ with basis indexed by $`\kappa`$, and has entry $`-1`$ on the remaining middle basis vector $`z`$. Let $`\mathsf S=Q_{\varrho+1}`$ be the Bessel subgroup for this form, the subgroup unitriangular on the frame $`(e_1,\ldots,e_\varrho,z)`$. For $`g\in G_1`$ let $`\lVert g\rVert_{\mathsf S}=\inf_{t\in \mathsf S}(\lVert tg\rVert_{\mathrm{op}}+1)`$ be the [Bessel size](../definitions/grh_bessel_size.md), using the operator norm of the underlying complex matrix on the Euclidean coordinate space. For all $`y,s\in G_1`$, if $`s\in \mathsf S`$, then

```math
\lVert sy\rVert_{\mathsf S}=\lVert y\rVert_{\mathsf S}.
```

## Proof

Fix $`y,s\in G_1`$ with $`s\in \mathsf S`$. Right multiplication by $`s`$ gives a bijection $`t\mapsto ts`$ of $`\mathsf S`$ onto itself. Indeed, $`\mathsf S`$ is closed under multiplication and contains $`s^{-1}`$, and right multiplication by $`s^{-1}`$ is the inverse map. For each $`t\in \mathsf S`$, associativity gives $`t(sy)=(ts)y`$, so the corresponding underlying matrices have the same operator norm. The two families of real numbers $`\lVert t(sy)\rVert_{\mathrm{op}}+1`$ and $`\lVert ty\rVert_{\mathrm{op}}+1`$, indexed by $`t\in \mathsf S`$, therefore have the same range. Each range is nonempty because $`\mathsf S`$ contains the identity, and every value is at least $`1`$ by nonnegativity of the norm. Their real infima agree, giving the claimed equality by the definition of Bessel size.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L44-L45)

```lean
lemma besselSize_besselS_mul (hs : s ∈ besselS) :
    besselSize (s * y) = besselSize y := (Equiv.mulRight ⟨s, hs⟩).iInf_congr (by simp [mul_assoc])
```
