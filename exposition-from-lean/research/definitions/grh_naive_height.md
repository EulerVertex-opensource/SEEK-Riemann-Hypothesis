---
type: definition
title: "Naive $p$-adic height of a complex point"
status: draft
depends_on: [grh_cm_lattice_theta, lib_normalized_sigma_function, grh_cm_lattice, grh_twisted_translate]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.naiveHeight"
  module: "Lib.CM.LocalHeight.IntegralParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IntegralParameter.lean"
  lines: "158-158"
  statement_hash: "4426e97ebad0"
  proof_hash: "4854ce8c6bbb"
uses_definitions: []
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](grh_cm_lattice.md) for $`d`$. Its data consist of a period pair $`L`$ with lattice $`\Lambda`$ and complex numbers $`t`$ and $`a_1`$ satisfying $`2t\in\Lambda`$, $`t\notin\Lambda`$, $`g_2(L)=12\wp_L(t)^2-4`$, and $`a_1^2=12\wp_L(t)`$. When $`d\ne0`$, the image in $`\mathbb C`$ of the ring of integers of $`\mathbb Q(i\sqrt d)`$ preserves $`\Lambda`$ under multiplication, and both $`\omega t`$ and $`\overline\omega t`$ lie outside $`\Lambda`$, where $`\omega=(1+i\sqrt d)/2`$.

Let $`p\in\mathbb N`$ be prime and fix a $`p`$-adic place, which consists of a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$. For every $`w\in\mathbb C`$, the naive $`p`$-adic height is the real number

```math
h_{C,\iota_p}(w)=\max\bigl\{\|\iota_p(\sigma_C(w))\|_p,\ \|\iota_p(\theta_C(w))\|_p\bigr\},
```

where $`\|\cdot\|_p`$ is the norm on $`\mathbb C_p`$. The function $`\sigma_C`$ is the chosen [odd entire sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) for the period pair $`L`$ with $`\sigma_C'(0)=1`$ and the transformation law

```math
\sigma_C(z+\ell)=\varepsilon_L(\ell)\exp\!\left(\frac{\pi}{A}\left(z\overline\ell+\frac{|\ell|^2}{2}\right)\right)\sigma_C(z)
\qquad(\ell\in\Lambda,\ z\in\mathbb C),
```

where $`A=\mathrm{area}(L)`$ is the area of $`\Lambda`$ and $`\varepsilon_L(\ell)`$ is $`1`$ if $`\ell/2\in\Lambda`$ and $`-1`$ otherwise. Define the [twisted translate](grh_twisted_translate.md) by

```math
(\mathrm{sh}^{(1)}_t F)(z)=\exp\!\left(-\frac{\pi}{A}\left(z\overline t+\frac{|t|^2}{2}\right)\right)F(z+t).
```

Then $`\theta_C(z)=(\mathrm{sh}^{(1)}_t\sigma_C)(z)/(\mathrm{sh}^{(1)}_t\sigma_C)(0)`$ is the [normalized twisted sigma translate](grh_cm_lattice_theta.md), with the convention $`u/0=0`$ for complex division.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/LocalHeight/IntegralParameter.lean#L158-L158)

```lean
/-- The naive p-adic height h(w) = max(|ι(σ(w))|, |ι(θ(w))|) of the point w, for the functions σ
and θ of C and a ring map ι : ℂ → ℂ_p. -/
noncomputable abbrev CMLattice.naiveHeight := max ‖ιₚ (C.σ w)‖ ‖ιₚ (C.θ w)‖
```
