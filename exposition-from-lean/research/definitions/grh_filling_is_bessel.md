---
type: definition
title: "Bessel system of prescribed Harish-Chandra parameter and weight"
status: draft
depends_on: [grh_frame_2, grh_bessel_system, grh_hc_param_2, grh_weyl_dimension_poly, grh_weyl_index, grh_to_bessel_h, grh_schur_2, grh_ds_kernel, grh_frame_equiv_2, grh_bessel_index, grh_ds_coeff, grh_haar_u, grh_flensted_jensen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.IsBessel"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "21-26"
  statement_hash: "125df62f8d6b"
  proof_hash: "025cf08ef70e"
uses_definitions: []
---

## Statement

Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, finite middle index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Write $`I_{\mathrm{Bessel}}`$ for the [basis index set](grh_bessel_index.md) of the whole space. Let $`J_1`$ be its Gram matrix, with the identity form on $`X_0`$ and value $`-1`$ on the remaining middle basis vector $`z`$, and put $`G_1=U(J_1)`$. Fix signs $`\varepsilon:I_{\mathrm{Bessel}}\to\{1,-1\}`$ and a [frame](grh_frame_2.md) $`p`$, a unitary matrix satisfying $`p^*J_1p=\mathrm{diag}(\varepsilon)`$. Write $`G_\varepsilon=U(\mathrm{diag}(\varepsilon))`$.

Let $`b\in\mathbb R`$, $`f\in\mathbb N`$, and let $`\mathcal B`$ be a [Bessel system](grh_bessel_system.md) for $`(\mathfrak s,b,f)`$, with finite nonempty coordinate index set $`I`$ and full function $`W_{\mathrm{full}}(y)\in\mathbb C^I`$ for $`y\in G_1`$. Fix an integer vector $`l:I_{\mathrm{Bessel}}\to\mathbb Z`$, the doubled [Harish-Chandra parameter](grh_hc_param_2.md) attached to $`\varepsilon`$, written $`l=2\lambda`$, and an arbitrary weight function $`k_w:\mathbb N\to\mathbb N`$. We say that $`\mathcal B`$ is a Bessel system of parameter $`l`$ and weight $`k_w`$ if the following three conditions hold.

First, the real degree of $`\mathcal B`$ is the [Weyl dimension polynomial](grh_weyl_dimension_poly.md) at $`l`$:

```math
\deg\mathcal B=\frac{\displaystyle\prod_{i\in I_{\mathrm{Bessel}}}\prod_{\substack{j\in I_{\mathrm{Bessel}}\\l_j< l_i}}\frac{l_i-l_j}{2}}{\displaystyle\prod_{r=0}^{|I_{\mathrm{Bessel}}|-1}r!}.
```

Second, $`\mathcal B`$ is Schur equivariant. This condition uses the index set $`V=I_{\kappa,k_w}`$ of [families of chosen standard fillings](grh_weyl_index.md) for a single place, with rows indexed by $`\kappa`$, column heights below $`|\kappa|`$, and multiplicities given by $`k_w`$. Let $`\iota=\iota_{\mathfrak s,1}:U(1_\kappa)\to G_1`$ be the [block-diagonal embedding](grh_to_bessel_h.md) at $`N=1`$, which acts by $`g`$ on $`X_0`$ and fixes the other basis vectors. For a complex $`\kappa\times\kappa`$ matrix $`Z`$, let $`S_\kappa(Z)`$ be the [Schur matrix](grh_schur_2.md) of the one-place family with entry $`Z`$ and weight $`k_w`$. Its row indexed by $`v\in V`$ is obtained by applying the chosen inverse of the standard-filling coefficient map $`(c_u)_{u\in V}\mapsto\sum_{u\in V}c_u b_u(Y)`$ to $`b_v(ZY)`$, where $`b_u`$ is the minor product of filling $`u`$. The determinant exponent in this coefficient map is zero because the source and target row sets agree. The chosen inverse selects a preimage when one exists and takes an arbitrary fixed value otherwise. The condition requires complex matrices $`A\in\mathbb C^{V\times I}`$ and $`A'\in\mathbb C^{I\times V}`$ satisfying

```math
AA'=1_V,\qquad A'A=1_I,\qquad
\forall g\in U(1_\kappa)\;\forall y\in G_1,\quad A W_{\mathrm{full}}(\iota(g)y)=S_\kappa(g^{\mathsf T})^{\mathsf T}\bigl(AW_{\mathrm{full}}(y)\bigr).
```

Both transposes in this equation are ordinary matrix transposes.

Third, $`W_{\mathrm{full}}`$ is fixed by the discrete-series kernel: for every $`y\in G_1`$ and $`i\in I`$,

```math
\int_{G_\varepsilon} e_\lambda(x)\,W_{\mathrm{full}}(y p x p^{-1})_i\,d\mu_\varepsilon(x)=W_{\mathrm{full}}(y)_i,
\qquad
e_\lambda(x)=\left(\int_{G_\varepsilon}|\psi_\lambda(h)|^2\,d\mu_\varepsilon(h)\right)^{-1}\overline{\psi_\lambda(x)}.
```

Here $`e_\lambda`$ is the [discrete-series kernel](grh_ds_kernel.md), $`x\mapsto pxp^{-1}`$ is the inverse of the [frame isomorphism](grh_frame_equiv_2.md) $`p^{-1}(\cdot)\,p`$, and $`\psi_\lambda`$ is the [normalized Flensted–Jensen coefficient](grh_ds_coeff.md), given by $`\psi_\lambda(x)=\mathrm{FJ}_\lambda(a,a^{-1}x)`$, where $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](grh_flensted_jensen.md) and $`a`$ is the sign-block-diagonal part of $`x`$. The measure $`\mu_\varepsilon=\mu_{\mathrm{diag}(\varepsilon)}`$ is the [Cayley-chart measure](grh_haar_u.md) on $`G_\varepsilon`$. The integrals are Bochner integrals, with value zero for a nonintegrable integrand, and the real reciprocal of zero is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L21-L26)

```lean
/-- B has type (l, kw): degree given by Weyl's dimension formula for l, full function transforming
under U(κ) by weight kw and fixed by right integration against `dsKernel` ε l. -/
structure Filling.IsBessel {𝔰 ε b f} [Frame 𝔰 ε] (B : BesselSystem 𝔰 b f) (l : HCParam ε) kw where
  deg_eq : B.deg = weylDimensionPoly l
  equiv_schur : letI V := WeylIndex 𝔰.κ fun _ : Unit ↦
      kw; ∃ (A : Matrix V ..) (A' : Matrix B.I V ℂ), A * A' = 1 ∧ A' * A = 1 ∧ ∀ g y,
      A *ᵥ B.W .full (toBesselH 𝔰 1 g * y) = (schur _ fun _ ↦ gᵀ)ᵀ *ᵥ A *ᵥ B.W .full y
  kernel_fix y i : ∫ x, l.dsKernel x * B.W .full (y * frameEquiv.symm x) i = B.W .full y i
```
