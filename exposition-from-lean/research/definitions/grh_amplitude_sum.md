---
type: definition
title: "Amplitude sum over the terms of T lying over (c, s, c')"
status: draft
depends_on: [grh_terms_over, grh_amplitude, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_filling_g_2, grh_filling_classes, grh_g_res, grh_side_2, grh_term_position, grh_class_cutoff, grh_rat_to_inf, grh_bessel_kernel]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.amplitudeSum"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "370-370"
  statement_hash: "3d8afe21a068"
  proof_hash: "c8e54aebc446"
uses_definitions: []
---

## Statement

The amplitude sum $`A_{S,\sigma,T}(c,s,c')`$ is the unconditional sum of the [amplitudes](grh_amplitude.md) $`A_{S,\sigma}(c,c',\gamma)`$ over all $`\gamma\in T`$ that lie in the set $`\mathcal T(c,s,c')`$ of [terms](grh_terms_over.md) over $`(c,s,c')`$.

**Scope and conventions.** $`E`$ is a [CM number field with a chosen complex embedding inducing each infinite place](grh_cm_type_2.md), $`\mathfrak s`$ is a [shape](grh_shape_2.md), and $`S`$ is a [filling datum](grh_filling_2.md) for $`E`$ and $`\mathfrak s`$. The data are a subset $`T\subseteq G_S(E)`$ of the [unitary group of the filling form](grh_filling_g_2.md), classes $`c,c'\in\mathcal C_S`$ (the [double coset classes](grh_filling_classes.md) of $`S`$), and an element $`s\in\mathsf G_S`$ of the [residue group at the chosen places](grh_g_res.md). The [side](grh_side_2.md) $`\sigma`$ enters only through the amplitude. Here, with $`\mathrm{red}`$ the reduction at the chosen places and $`\mathrm{pos}_S`$ the [finite adelic position](grh_term_position.md) of a rational element between two classes,

```math
\mathcal T(c,s,c')=\{\gamma\mid \exists k,\ \mathrm{red}(k)=s\ \wedge\ k=\mathrm{pos}_S(c,c',\gamma)\}.
```

For $`y=(y_v)_{v\in V_E^\infty}`$ with each $`y_v`$ in the complex unitary group $`G_1`$ of the shape, the amplitude is

```math
A_{S,\sigma}(c,c',\gamma)=\int_y \big(\beta_c(y)\cdot \beta_{c'}(\gamma_\infty^{-1}\cdot y)\big)\ \bullet\ \mathcal K_{S,\sigma}(\gamma,y)\,dy .
```

Here $`\beta_c`$ is the [archimedean class cutoff](grh_class_cutoff.md), $`\gamma_\infty`$ is the [archimedean image](grh_rat_to_inf.md) of $`\gamma`$, and $`\mathcal K_{S,\sigma}(\gamma,y)`$ is the [Bessel kernel](grh_bessel_kernel.md). The product of the two cutoffs, an extended nonnegative real number, is replaced by the underlying real number (with $`\infty\mapsto 0`$), and $`\bullet`$ is scalar multiplication. The integral is the Bochner integral for the ambient measure on the $`y`$-space.

**Definition.**

```math
A_{S,\sigma,T}(c,s,c') := {\sum_{\gamma\in T\cap \mathcal T(c,s,c')}}^{\prime}\, A_{S,\sigma}(c,c',\gamma).
```

The sum $`\sum'`$ is the unconditional sum over the set $`T\cap\mathcal T(c,s,c')`$. It requires no summability hypothesis, and by convention it equals $`0`$ when the family is not summable. Similarly, the Bochner integral is $`0`$ when the integrand is not integrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L370-L370)

```lean
def amplitudeSum := ∑' γ : ↥(T ∩ S.termsOver c s c'), S.amplitude c c' γ
```
