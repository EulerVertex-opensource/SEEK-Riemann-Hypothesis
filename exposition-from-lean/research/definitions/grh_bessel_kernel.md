---
type: definition
title: "Archimedean Bessel kernel"
status: draft
depends_on: [grh_bessel_coord, grh_bessel_fn, grh_rat_to_inf, grh_filling_2, grh_filling_g_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselKernel"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "263-264"
  statement_hash: "c598cc501989"
  proof_hash: "9d5b38ddca30"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Fix a shape $`\mathfrak s`$, a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$, and a side $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$. Write $`V_E^\infty`$ for the set of infinite places. Let $`G_S(E)`$ be the [unitary group](grh_filling_g_2.md) over $`E`$ for the form with the hyperbolic pairs of $`\mathfrak s`$, the identity form on $`X_0`$, and coefficient $`-N`$ on the distinguished line, where $`N`$ is the prime of $`S`$. Let $`G_1`$ be the complex unitary group for the corresponding form with coefficient $`-1`$ on that line. Put $`G_\infty=\prod_{v\in V_E^\infty}G_1`$. The [homomorphism](grh_rat_to_inf.md) $`G_S(E)\to G_\infty`$, $`\gamma\mapsto\gamma_\infty`$, takes the archimedean components of the diagonal adelic image and conjugates each by the prescribed diagonal rescaling.

For each infinite place $`v`$, let $`I_v`$ be the finite coordinate set of the local Bessel system in $`S`$, and let $`W_{v,\sigma}\colon G_1\to\ell^2(I_v;\mathbb C)`$ be its Bessel function on side $`\sigma`$. Set $`I_S=\prod_{v\in V_E^\infty} I_v`$, the set of [Bessel coordinate tuples](grh_bessel_coord.md). For $`x=(x_v)_v\in G_\infty`$ and $`i=(i_v)_v\in I_S`$, the [product of local Bessel coordinates](grh_bessel_fn.md) is

```math
W_{S,\sigma}(x)_i=\prod_{v\in V_E^\infty} W_{v,\sigma}(x_v)_{i_v}.
```

For $`\gamma\in G_S(E)`$ and $`y\in G_\infty`$, we write $`\mathcal K_{S,\sigma}(\gamma,y)`$ for the Bessel kernel: the vector in $`\ell^2(I_S\times I_S;\mathbb C)`$ whose coordinate at each $`(i,j)\in I_S\times I_S`$ is

```math
\mathcal K_{S,\sigma}(\gamma,y)_{(i,j)}=W_{S,\sigma}(y)_i\,\overline{W_{S,\sigma}\bigl(\gamma_\infty^{-1}y\bigr)_j}.
```

The inverse and left multiplication in the second argument are taken componentwise in $`G_\infty`$, and the overline denotes complex conjugation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L263-L264)

```lean
/-- For rational γ and y in G_∞, the tensor W(y) ⊗ W(γ⁻¹y)^*, with coordinates W_i(y)
conj(W_j(γ⁻¹y)). -/
def besselKernel : EuclideanSpace ℂ (S.BesselCoord × S.BesselCoord) :=
  .toLp 2 fun i ↦ S.besselFn y i.1 * star (S.besselFn ((S.ratToInf γ)⁻¹ * y) i.2)
```
