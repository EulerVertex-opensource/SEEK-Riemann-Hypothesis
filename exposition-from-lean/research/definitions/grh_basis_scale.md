---
type: definition
title: "Scaling factors for the normalized Bessel basis"
status: draft
depends_on: [grh_bessel_index, grh_filling_kappa, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.basisScale"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "132-133"
  statement_hash: "c9b53bdc652a"
  proof_hash: "67a1885e4f8b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Let $`S`$ be any [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak{s}`$, and let $`v`$ be an infinite place of $`E`$. Write $`N`$ for the prime of $`S`$, $`g_0,g_1`$ for the level primes of $`S`$, $`g=g_0g_1`$, and $`\varpi\in\mathcal O_E`$ for the chosen generator of the different that is part of $`S`$. Define

```math
\kappa_v=\mathrm{Re}\!\left(\frac{g\,\Phi_v(\varpi)}{2\pi i}\right),
\qquad
s(a)=\frac{\kappa_v^{\max(\varrho-a,0)}}{\sqrt N}\quad(a\in\mathbb N).
```

Here $`\sqrt N`$ is the real square root of $`N`$ viewed as a real number, and $`s(a)`$ is viewed in $`\mathbb C`$. The index set is the [Bessel index set](grh_bessel_index.md), the disjoint union $`\{0,\dots,\varrho-1\}\sqcup((\kappa\sqcup\{\ast\})\sqcup\{0,\dots,\varrho-1\})`$, where $`\ast`$ indexes $`z`$. We write $`\lambda_v`$ for the complex-valued function on this index set that assigns $`s(a)`$ to each $`e_a`$ in the first block, $`1`$ to every index in $`\kappa`$, $`s(\varrho)=1/\sqrt N`$ to $`z`$, and $`s(a)^{-1}`$ to each $`e_a^*`$ in the last block. The power at exponent zero is $`1`$, including for base zero, and complex inversion is totalized by $`0^{-1}=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L132-L133)

```lean
/-- The scales of the normalised basis at v: κ_v^(ϱ−a)/√N on e_a, 1 on κ, 1/√N on z, and the
inverse of the scale of e_a on e*_a. -/
def basisScale : 𝔰.BesselIndex → ℂ := let s a := S.kappa v ^ (𝔰.ϱ - a) / √S.N; (s ·) ⊕ᵥ
    ((1 ⊕ᵥ fun _ ↦ s 𝔰.ϱ) ⊕ᵥ (s ·)⁻¹)
```
