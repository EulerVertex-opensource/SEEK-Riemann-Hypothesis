---
type: lemma
title: "Left invariance of the determinant kernel under rational unitary points"
status: draft
source:
  kind: note
depends_on: [grh_real_pair_weil_poly_vector, grh_pair_weil_integrated_all]
uses_definitions: [grh_det_kernel, grh_has_weight, grh_aut_char, grh_std_space_2, grh_modulus_2, grh_mod_kernel, grh_poly_vector, grh_pair_theta_ker, grh_pair_weil, grh_real_pair_weil, grh_integrated, grh_mod_datum, grh_name, grh_vac_elem, grh_modulus_lift_fn, grh_space_hom, grh_space_theta]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "detKernel_embFin_mul"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "35-39"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a Weil datum, let $`\Phi`$ be its set of infinite places, let $`n`$ be a finite index set, $`c\colon\Phi\to\mathbb N`$, $`\mathfrak m`$ a [modulus](../definitions/grh_modulus_2.md) of $`E`$, and $`\psi=(\psi_w)_w`$ a family of complex-valued multiplicative characters of the residue fields. Let $`\alpha\in\widehat{[U(1)]}`$ be a [character of the norm-one adeles](../definitions/grh_aut_char.md) that [has weight](../definitions/grh_has_weight.md) $`\tau\mapsto-c(\tau)`$ with tame part $`\psi`$. Let $`\Psi\colon\mathrm{Mat}_{n\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$, let $`\gamma\in\mathrm{GL}_n(E)`$ with $`\gamma^*\gamma=1`$ be a rational point of the unitary group of the [standard definite space](../definitions/grh_std_space_2.md) $`I_n`$, with image $`\gamma_f`$ in the finite adelic unitary group $`G_f(E,n)`$, and let $`g\in G_f(E,n)`$. Then the [determinant kernel](../definitions/grh_det_kernel.md) satisfies

```math
\Theta^{\det}_{n,\alpha,c,\mathfrak m}[\Psi](\gamma_f\,g)=\Theta^{\det}_{n,\alpha,c,\mathfrak m}[\Psi](g).
```

## Proof

Put $`V=\mathrm{Hom}(I_n,I_n)`$, and abbreviate the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of this pair, with both characters equal to $`\alpha`$, by $`\omega`$. By the definitions of the [determinant kernel](../definitions/grh_det_kernel.md) and the [residue-polynomial theta kernel](../definitions/grh_mod_kernel.md), there is a fixed finite datum $`b_\Psi=\mathcal N_{\mathrm{places}(\mathfrak m)}(\mathrm{infl}_{\mathfrak m}\Psi)\varphi^\circ_V`$ such that, on putting

```math
P_c=\prod_{\tau\in\Phi}\det(X_\tau)^{c(\tau)},\qquad
f_\Psi=I_V(v_{P_c})b_\Psi,
```

one has

```math
\Theta^{\det}_{n,\alpha,c,\mathfrak m}[\Psi](g)
=\theta_V\bigl(\omega((1,1),(1,g))f_\Psi\bigr).
```

Here $`\mathcal N`$ is the [naming map](../definitions/grh_name.md), $`\varphi^\circ_V`$ the [vacuum element](../definitions/grh_vac_elem.md), and $`\mathrm{infl}_{\mathfrak m}`$ the [modulus inflation](../definitions/grh_modulus_lift_fn.md). Also $`v_{P_c}`$ is the [polynomial vector](../definitions/grh_poly_vector.md), and $`I_V`$ is the [integrated archimedean action](../definitions/grh_integrated.md).

We first show that the datum $`f_\Psi`$ is fixed by the target archimedean unitary group. Let $`y=(y_\tau)_{\tau\in\Phi}`$ be any family of unitary matrices on $`\mathbb C^n`$. In [the archimedean polynomial-action formula](grh_real_pair_weil_poly_vector.md), take both sign functions to be constantly $`+1`$, both weights to be $`-c`$, and the source matrix $`x`$ to be the identity. The block-diagonal hypotheses hold because the sign matrices are identities. There are no negative-sign coordinates. Thus the scalar in that formula is

```math
\prod_{\tau\in\Phi}\det(y_\tau)^{-c(\tau)},
```

and its substitution on the polynomial sends $`X_\tau`$ to $`y_\tau^{\mathsf T}X_\tau`$. Determinant multiplicativity, valid also for matrices of polynomial entries, gives

```math
\det(y_\tau^{\mathsf T}X_\tau)^{c(\tau)}
=\det(y_\tau)^{c(\tau)}\det(X_\tau)^{c(\tau)}.
```

Consequently the substituted polynomial is $`\bigl(\prod_\tau\det(y_\tau)^{c(\tau)}\bigr)P_c`$. The polynomial-vector map is complex-linear, and every $`\det(y_\tau)`$ is nonzero. Its scalar therefore cancels the preceding scalar exactly, proving

```math
\omega^\infty_{-c,-c}(1,y)v_{P_c}=v_{P_c}.
```

Apply [factorization of the integrated Weil action](grh_pair_weil_integrated_all.md) with finite components both equal to the identity. Both weight hypotheses are the given weight hypothesis for $`\alpha`$. The finite operator is the identity, so the last equality implies

```math
\omega((1,1),(y,1))f_\Psi=f_\Psi.\qquad\text{(1)}
```

Write $`\gamma_\infty=(\Phi_\tau(\gamma))_\tau`$ and $`\gamma_{\mathbb A}=(\gamma_\infty,\gamma_f)`$. The identity $`\gamma^*\gamma=1`$ implies that $`\gamma_\infty`$ is a family of complex unitary matrices and that $`\gamma_{\mathbb A}`$ is a rational point in the target group of the [pair theta kernel](../definitions/grh_pair_theta_ker.md). In the target adelic group,

```math
(1,\gamma_f g)=\gamma_{\mathbb A}(\gamma_\infty^{-1},g).
```

Rational left invariance, which is part of that theta kernel's defining properties, therefore gives

```math
\theta_V\bigl(\omega((1,1),(1,\gamma_f g))f_\Psi\bigr)
=\theta_V\bigl(\omega((1,1),(\gamma_\infty^{-1},g))f_\Psi\bigr).
```

The archimedean and finite components commute, and $`\omega`$ is a representation. The right-hand side equals

```math
\theta_V\bigl(\omega((1,1),(1,g))\,
\omega((1,1),(\gamma_\infty^{-1},1))f_\Psi\bigr)
=\theta_V\bigl(\omega((1,1),(1,g))f_\Psi\bigr)
```

by (1). This is precisely the required equality. If $`n`$ is empty, all the determinants above equal $`1`$, all matrix groups on $`n`$ are trivial, and the same argument applies. $`\square`$

## Formalization

```lean
lemma detKernel_embFin_mul [h : α.HasWeight (-c ·) ψ] Ψ γ g : detKernel n α c 𝔪 Ψ (stdEmbFin γ * g)
  = detKernel n α c 𝔪 Ψ g
```
