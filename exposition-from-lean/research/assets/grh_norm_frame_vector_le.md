---
type: lemma
title: "Operator-norm bound for a transported Bessel frame vector"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_vector, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_frameVector_le"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "25-26"
  statement_hash: "68fa4a2e4b39"
  proof_hash: "ad6ba895621c"
---

## Statement

Let $`\mathfrak{s}`$ be a shape consisting of $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Set $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. Let $`J_1`$ be the Gram matrix on $`\mathbb C^I`$ that pairs the two copies of $`\{0,\ldots,\varrho-1\}`$ by identity blocks, has diagonal blocks $`I_\kappa`$ and $`-1`$ on $`\kappa`$ and $`\{z\}`$, respectively, and has all other entries zero. Write $`G_1=\{y\in\mathrm{GL}_I(\mathbb C):y^*J_1y=J_1\}`$, where $`y^*`$ is the conjugate transpose. For each $`a\in\{0,\ldots,\varrho\}`$ and each $`y\in G_1`$, let $`f_a`$ be the standard coordinate vector at index $`a`$ in the first copy of $`\{0,\ldots,\varrho-1\}`$ when $`a<\varrho`$, and the standard coordinate vector at $`z`$ when $`a=\varrho`$. Then the [moved frame vector](../definitions/grh_frame_vector.md) satisfies

```math
\|y^{-1}f_a\|_2\le \|y\|_{2\to2},
```

where the matrix norm is the operator norm induced by the standard Euclidean norm on $`\mathbb C^I`$.

## Proof

By the definition of the [Bessel frame](../definitions/grh_bessel_frame.md) $`f_{\mathfrak s}`$, the selected index $`f_{\mathfrak s}(a)`$ is in the first copy of $`\{0,\ldots,\varrho-1\}`$ for $`a<\varrho`$ and is $`z`$ for $`a=\varrho`$. The coordinate vector $`f_a`$ has one entry equal to $`1`$ and all others zero, so its Euclidean norm is $`1`$. By definition, the moved frame vector is the matrix–vector product $`y^{-1}f_a`$ regarded as an element of the Euclidean space. The operator-norm estimate gives

```math
\|y^{-1}f_a\|_2\le \|y^{-1}\|_{2\to2}\,\|f_a\|_2=\|y^{-1}\|_{2\to2}.
```

The block form of $`J_1`$ gives $`J_1^*=J_1`$ and $`J_1^2=1`$. Multiplying $`y^*J_1y=J_1`$ on the left by $`J_1`$ and on the right by $`y^{-1}`$ gives $`J_1y^*J_1=y^{-1}`$. Since $`J_1^*J_1=1`$, multiplication by $`J_1`$ on either side preserves the Euclidean operator norm. Hence $`\|y^{-1}\|_{2\to2}=\|y^*\|_{2\to2}=\|y\|_{2\to2}`$, where the last equality uses invariance under adjoints. Substitution yields the bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L25-L26)

```lean
lemma norm_frameVector_le : ‖frameVector y a‖ ≤ ‖y.1.1‖ := by
  simpa [↓U.norm_inv, frameVector] using! y⁻¹.1.1.l2_opNorm_mulVec (.single _ 1)
```
