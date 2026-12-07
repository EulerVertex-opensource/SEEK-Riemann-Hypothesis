---
type: lemma
title: "Weighted energy bound for a pointwise sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_energy, grh_filling_2, grh_filling_classes, grh_g_res, grh_bessel_index, grh_unip_covolume]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.energy_add_le"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "35-38"
  statement_hash: "d79a5f81f4a1"
  proof_hash: "772671a374e1"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`V`$ be a normed additive abelian group and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`\mathcal C_S`$ for the finite [double-coset set](../definitions/grh_filling_classes.md) of the standard unitary space on $`\kappa`$ at the column level $`K_c`$ of $`S`$, and write $`\mathsf G_S`$ for the [residue group at the chosen places](../definitions/grh_g_res.md), the finite product of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w)`$ over $`i\in\{0,1\}`$ and $`w\in\mathcal P_i`$. Here $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](../definitions/grh_bessel_index.md) of $`\mathfrak s`$, $`\mathcal P_i`$ is the set of chosen places of $`S`$ over the level prime $`g_i`$, and $`k_w`$ is the residue field of the completion at $`w`$.

For every $`\varepsilon\in\mathbb R`$, every $`A,B:\mathcal C_S\times\mathsf G_S\times\mathcal C_S\to V`$, and every subset $`\Omega\subseteq\mathsf G_S`$, if $`\varepsilon>0`$, then

```math
\mathcal E_S(A+B,\Omega)
\le (1+\varepsilon)\mathcal E_S(A,\Omega)
 +(1+\varepsilon^{-1})\mathcal E_S(B,\Omega).
```

Here $`A+B`$ is pointwise addition and, with $`\nu=d_{\mathrm{unip}}(S)`$ the [unipotent covolume](../definitions/grh_unip_covolume.md), the [energy](../definitions/grh_energy.md) of a family $`F`$ is

```math
\mathcal E_S(F,\Omega)=
\sum_{c\in\mathcal C_S}\sum_{c'\in\mathcal C_S}\sum_{s\in\Omega}
\frac{\|F(c,s,c')\|^2}{\nu^2}.
```

Real division by zero is defined to be zero.

## Proof

Fix $`c,c'\in\mathcal C_S`$ and $`s\in\Omega`$, and put $`x=A(c,s,c')`$, $`y=B(c,s,c')`$, $`a=\|x\|`$, and $`b=\|y\|`$. The triangle inequality gives $`\|x+y\|\le a+b`$. Both sides are nonnegative, so $`\|x+y\|^2\le(a+b)^2`$. Since $`\varepsilon>0`$,

```math
(1+\varepsilon)a^2+(1+\varepsilon^{-1})b^2-(a+b)^2
=\frac{(\varepsilon a-b)^2}{\varepsilon}\ge 0.
```

Multiplying the resulting bound for $`\|x+y\|^2`$ by the nonnegative real number $`(\nu^2)^{-1}`$ yields

```math
\frac{\|x+y\|^2}{\nu^2}
\le (1+\varepsilon)\frac{\|x\|^2}{\nu^2}
 +(1+\varepsilon^{-1})\frac{\|y\|^2}{\nu^2}.
```

When $`\nu=0`$, all three quotients are zero by the division convention. Summing the pointwise inequality over $`s\in\Omega`$ and over $`c,c'\in\mathcal C_S`$ preserves the inequality. Distributing each finite sum over the two terms and pulling out the constant coefficients gives the claimed energy bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L35-L38)

```lean
lemma energy_add_le (hε : 0 < ε) : energy (A + B) Ω ≤
  (1 + ε) * energy A Ω + (1 + ε⁻¹) * energy B Ω := by
  simp [energy, mul_sum, ← sum_add_distrib]
  gcongr; grw [norm_add_le, add_sq, two_mul_le_add_mul_sq hε]; grind
```
