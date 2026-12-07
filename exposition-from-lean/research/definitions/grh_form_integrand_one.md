---
type: definition
title: "Product of Two Averaged Pairing Kernels with Conjugation"
status: draft
depends_on: [grh_upper_pairing, grh_translate_pairing, grh_place_2, grh_split_gram, grh_level_2, grh_upper_measure, grh_floor_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.formIntegrandOne"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "53-54"
  statement_hash: "effa84cae857"
  proof_hash: "3a40f53a2e5a"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Fix a finite index set $`\iota`$, natural numbers $`m`$ and $`j`$, and a shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is finite, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$. Require that the [split Gram matrix](grh_split_gram.md) $`J_T`$ be Hermitian and invertible. With the blocks ordered as the first $`\varrho`$ indices, the middle indices, and the last $`\varrho`$ indices, this matrix has $`T`$ in its middle diagonal block, identity blocks pairing the first and last blocks, and zeros elsewhere. Write $`G=\{u\in\mathrm{GL}(A)\mid u^*J_Tu=J_T\}`$, with the general linear group taken on this full index set and $`u^*`$ denoting conjugate transpose.

Fix a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$, a finite index set $`I`$, a function $`W\colon G\to\mathbb C^I`$ with values in the complex Euclidean space indexed by $`I`$, and an element $`x\in G`$. Write $`\theta_{\ge j}`$ for the [upper measure](grh_upper_measure.md) of $`F`$: when $`j\le\varrho+1`$, it is the ordered convolution of the [floor measures](grh_floor_measure.md) $`\theta_{\varrho+1},\ldots,\theta_j`$ in descending order. For $`j>\varrho+1`$, $`\theta_{\ge j}`$ is the Dirac measure at the group identity $`1`$.

For $`a,u,v\in G`$, set

```math
K_{j,a}(u,v)=\int_G\big\langle W(\sigma u),W(a\sigma v)\big\rangle_{\mathbb C}\,d\theta_{\ge j}(\sigma).
```

Thus $`K_{j,a}=\mathrm{av}_{\ge j}\langle W,W\rangle_a`$ is the [average over the upper floors](grh_upper_pairing.md) of the [inner-product kernel for the left translate](grh_translate_pairing.md) by $`a`$. The inner product is conjugate-linear in its first argument. Each integral is the Bochner integral, with value zero when its integrand is nonintegrable. With $`F`$, $`W`$ and $`x`$ fixed, we write, for arbitrary $`d,w,g\in G`$,

```math
\mathcal Q^{(1)}_j(d,w,g)
=K_{j,1}(g,gx)\,\overline{K_{j,d}(w^{-1}g,w^{-1}gx)}\in\mathbb C.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L53-L54)

```lean
/-- At g, the product k_j(g, gx)·conj(k'_j(w⁻¹g, w⁻¹gx)) of averaged kernels. -/
def Level.formIntegrandOne d w g := F.upperPairing j (translatePairing W W 1) g (g * x) * conj
  (F.upperPairing j (translatePairing W W d) (w⁻¹ * g) (w⁻¹ * g * x))
```
