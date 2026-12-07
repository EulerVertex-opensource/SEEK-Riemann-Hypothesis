---
type: definition
title: "Class size function for filling data"
status: draft
depends_on: [grh_tail_scale, grh_main_energy, grh_bessel_energy, grh_count_weight, grh_filling_g, grh_shape_k, grh_reduced_image, grh_filling_classes, grh_column_dim, grh_bessel_degree]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classSize"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "65-67"
  statement_hash: "6d6a2a1771ad"
  proof_hash: "4a5b72430e44"
uses_definitions: [grh_num_inf_places]
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place of $`E`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be filling data over $`E`$ of shape $`\mathfrak s`$, with scale $`b`$ and level $`N`$. Write $`k=|\kappa|`$, $`f=|V_E^\infty|`$ for the number of infinite places, and $`r=2\varrho+k+1`$ for the rank of the full space. Set $`g=g_0g_1`$, the [product of the level primes](grh_filling_g.md), and $`\tau=\tau_S=b^{kf/4}`$, the [tail scale](grh_tail_scale.md), where $`kf/4`$ is a real exponent.

Let $`\overline{\mathsf S}`$ be the [reduced image](grh_reduced_image.md) of the Bessel subgroup $`\mathsf S`$: the image under reduction of the finite adelic Bessel subgroup intersected with the level subgroup on which reduction is defined. Write $`C=|\mathcal C_S|`$ for the number of [double cosets](grh_filling_classes.md) of the standard definite unitary space on $`\kappa`$ at the column level of $`S`$, and let $`d=\dim_{\mathrm{col}}S`$, the [column dimension](grh_column_dim.md), be $`C`$ times the number of index tuples of the local Bessel systems. Let $`\delta=\deg S`$, the [Bessel degree](grh_bessel_degree.md), be the product of their degree constants over the infinite places of $`E`$. The [counting weight](grh_count_weight.md) $`M_0`$, the [main energy](grh_main_energy.md) $`d_{\mathrm{main}}`$ and the [Bessel energy](grh_bessel_energy.md) $`d_1`$ are

```math
M_0=\frac{|\overline{\mathsf S}|C}{N^{kf}},\qquad
d_{\mathrm{main}}=\frac{d^2}{\delta\,\mathrm{mass}(E,r)},\qquad
d_1=|\overline{\mathsf S}|d,
```

where $`\mathrm{mass}(E,r)`$ is the mass of the genus of the standard rank-$`r`$ hermitian lattice over the ring of integers of $`E`$, with each class weighted by the reciprocal of its automorphism group order.

For $`j\in\{0,\ldots,\varrho+1\}`$ and every $`x\in\mathbb R`$, define

```math
D_j=\begin{cases}
d_{\mathrm{main}}, & \varrho< j,\\
\displaystyle\frac{\tau^{13}}{(\tau^{32})^j}\,d_1, & j\le\varrho,
\end{cases}
\qquad
\mathrm{size}_j(x)=\tau^2\sqrt{\frac{D_j}{M_0\,g^{2\min(\varrho,j)kf}\,x^{k+1}}}.
```

We call $`\mathrm{size}_j(x)`$ the class size. The value is real. Natural-number counts and bases in these real expressions are viewed in $`\mathbb R`$, and the powers other than the defining power of $`b`$ in $`\tau`$ use natural exponents. Real division by zero is defined to be zero, and the real square root is zero for a negative radicand. In particular, the formula includes $`x=0`$, where its value is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L65-L67)

```lean
/-- The number τ²·√(D/(M·g^(2min(ϱ,j)kf)·x^(k+1))), with M = `Filling.countWeight` 0, k = |κ|, f the
number of infinite places, and D = 𝖽 for j > ϱ, else τ^(13−32j)𝖽₁. -/
noncomputable def classSize (j : Fin (𝔰.ϱ + 2)) x := S.tailScale ^ 2 * √(ite (𝔰.ϱ < j) S.mainEnergy
  (S.tailScale ^ 13 / (S.tailScale ^ 32) ^ j.1 * S.besselEnergy) /
  (S.countWeight 0 * S.g ^ (2 * min 𝔰.ϱ j * 𝔰.k * numInfPlaces E) * x ^ (𝔰.k + 1)))
```
