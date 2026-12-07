---
type: definition
title: "Weighted Square of the Averaged Kernel"
status: draft
depends_on: [grh_floor_weight, grh_upper_pairing, grh_place_2, grh_split_gram, grh_level_2, grh_floor_values, grh_bessel_index, grh_close_pairs, grh_upper_measure, grh_floor_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.weightedSquare"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "267-267"
  statement_hash: "fe3872467db7"
  proof_hash: "e153db31da69"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\kappa`$ finite and $`k_0\in\kappa`$, and let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$. Write $`J_T`$ for the [split Gram matrix](grh_split_gram.md) formed by adjoining $`\varrho`$ hyperbolic pairs to $`T`$, and assume $`J_T`$ is Hermitian and invertible. Let $`G=U(J_T)`$ be the group of invertible matrices $`u`$ satisfying $`u^{\mathrm H}J_Tu=J_T`$.

Take $`m\in\mathbb N`$, a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, $`j\in\mathbb N`$, a kernel $`k\colon G\times G\to\mathbb C`$, and $`x,g\in G`$. With $`F`$, $`k`$ and $`x`$ fixed, we write $`\mathsf A_j(g)`$ for the weighted square, the following element of $`[0,\infty]`$:

```math
\mathsf A_j(g)
=\left(\prod_{\substack{a\in\{0,\ldots,\varrho-1\}\\a< j}}
\mathrm{vol}\bigl(\mathfrak g_a(g,gx)\bigr)^{s_F}\right)
\left|\int_G k(\sigma g,\sigma(gx))\,d\theta_{\ge j+1}(\sigma)\right|^2.
```

Here $`s_F=\max\{|\iota|-(3(\varrho+1)+1+m),0\}`$ is the volume exponent, and $`\mathrm{vol}`$ is the given measure on $`A`$. The first factor is the [floor weight](grh_floor_weight.md) $`\wp_j(g,gx)`$, and the integral is the [averaged kernel](grh_upper_pairing.md) $`(\mathrm{av}_{\ge j+1}k)(g,gx)`$. The set $`\mathfrak g_a(g,gx)`$ of [floor values](grh_floor_values.md) consists of the $`e_a^*`$-coordinates of vectors $`v\in A^{I_{\mathrm{Bessel}}}`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](grh_bessel_index.md), for which $`(g^{-1}v,(gx)^{-1}v)`$ lies in the set $`\mathcal B^{(2)}`$ of [close pairs](grh_close_pairs.md) and every $`e_b^*`$-coordinate with $`b< a`$ vanishes. Thus the weight takes $`g`$ and $`x`$ as arguments, while the averaged kernel takes $`g`$ and $`gx`$.

The measure $`\theta_{\ge\ell}`$ is the [upper measure](grh_upper_measure.md) of $`F`$. For $`\ell\le\varrho+1`$ it is the convolution of the [floor measures](grh_floor_measure.md) $`\theta_l`$ in descending order from $`\varrho+1`$ through $`\ell`$, inclusive. For $`\ell>\varrho+1`$ it is the Dirac measure at the identity. The complex Bochner integral is defined to be zero when its integrand is not integrable. The modulus is viewed in $`[0,\infty]`$ before squaring. The empty product is $`1`$, a zeroth power is $`1`$, and $`0\cdot\infty=\infty\cdot0=0`$ in $`[0,\infty]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L267-L267)

```lean
/-- The weighted square 𝖠_j(g) = ℘_j(g, gx)·|k_{j+1}(g, gx)|², with the weight `Level.floorWeight`
of the pair (g, gx) and the averaged kernel `Level.upperPairing`. -/
abbrev weightedSquare := F.floorWeight j g x * ‖F.upperPairing (j + 1) k g (g * x)‖ₑ ^ 2
```
