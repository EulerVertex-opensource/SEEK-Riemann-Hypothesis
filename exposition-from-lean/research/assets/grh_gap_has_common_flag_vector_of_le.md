---
type: lemma
title: "Common flag vectors propagate to higher indices"
status: draft
source:
  kind: note
depends_on: [grh_star_mul_last_eq_of_frame_image_eq, grh_exists_mem_bessel_u_eq_eichler_map, lib_strong_approximation, lib_finite_adele_character_annihilator_inverse_different]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_g_2, grh_chars_agree, grh_has_common_flag_vector, grh_frame_image, grh_bessel_lattice_basis, grh_unipotent_char, grh_rat_middle, grh_trace_one_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.hasCommonFlagVector_of_le"
  module: "New.Filling.CrudeEnergy"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeEnergy.lean"
  lines: "46-61"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, and let $`S`$ be [filling data](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, with prime $`N`$. Let $`\gamma\in G_S(E)`$ (the [unitary group of the filling form](../definitions/grh_filling_g_2.md)) be such that the Bessel character $`\chi_S`$ is $`\gamma`$-invariant [↗](../definitions/grh_chars_agree.md). Let $`a\in\{0,\ldots,\varrho\}`$ and $`c,c'\in E`$, and suppose that $`\gamma`$ [has a common flag vector](../definitions/grh_has_common_flag_vector.md) at $`a`$ with coefficients $`(c,c')`$. Then $`c\bar c=c'\bar c'`$, and $`\gamma`$ has a common flag vector at $`b`$ with coefficients $`(c,c')`$ for every $`b\in\{0,\ldots,\varrho\}`$ with $`b\ge a`$.

## Proof

Write $`J`$ for the split Gram matrix of $`G_S(E)`$, $`h(w,w')=w^*Jw'`$, $`F(B)=B[\ast,f]`$ for the [frame image](../definitions/grh_frame_image.md), $`f_0,\ldots,f_\varrho=e_0,\ldots,e_{\varrho-1},z`$ for the frame indices, and $`E_p`$ for the standard basis vectors. We argue by descending induction on $`a`$.

**The case $`a=\varrho`$.** Let $`x,y`$ be the coefficient vectors of the common flag vector, so $`F(1)x=F(\gamma)y`$, $`x_\varrho=c`$ and $`y_\varrho=c'`$. By [the self-pairing of a common frame vector](grh_star_mul_last_eq_of_frame_image_eq.md), $`c\bar c=c'\bar c'`$. The only $`b\ge\varrho`$ is $`b=\varrho`$, where the claim is the hypothesis.

**The step from $`a+1`$ to $`a`$, for $`a<\varrho`$.** Let $`x,y`$ be coefficient vectors at $`a`$: $`F(1)x=F(\gamma)y`$, $`x_a=c`$, $`y_a=c'`$, and $`x_b=y_b=0`$ for $`b>a`$. It suffices to show that $`\gamma`$ has a common flag vector at $`a+1`$ with coefficients $`(c,c')`$. The induction hypothesis then gives $`c\bar c=c'\bar c'`$ and the claim for all $`b\ge a+1`$, and the claim at $`b=a`$ is the hypothesis.

Let $`X,Y\in E^{\{0,\ldots,\varrho\}}`$ be the shifted vectors $`X_0=Y_0=0`$, $`X_{b+1}=x_b`$, $`Y_{b+1}=y_b`$ for $`b<\varrho`$. Then $`X_{a+1}=c`$, $`Y_{a+1}=c'`$, and $`X_b=Y_b=0`$ for $`b>a+1`$. We use the following linear-algebra fact.

*Claim.* Let $`P,P'\in E^{I\times D}`$, $`s\subseteq D`$ and $`X,Y\in E^D`$. Suppose that $`(\ell P)\cdot X=(\ell P')\cdot Y`$ for every row vector $`\ell\in E^I`$ with $`(\ell P)_b=(\ell P')_b=0`$ for all $`b\in s`$. Then there are $`x',y'\in E^D`$ with $`Px'=P'y'`$ and $`x'_b=X_b`$, $`y'_b=Y_b`$ for $`b\notin s`$.

*Proof of the claim.* Let $`W=\{P'u-Pv\}`$, with $`u`$ and $`v`$ ranging over vectors supported in $`s`$. If $`d=PX-P'Y`$ were not in $`W`$, there would be a linear form $`\ell`$ vanishing on $`W`$ with $`\ell d=1`$. Vanishing on $`W`$ means $`(\ell P)_b=(\ell P')_b=0`$ for $`b\in s`$, so the hypothesis gives $`\ell d=(\ell P)\cdot X-(\ell P')\cdot Y=0`$, a contradiction. Hence $`PX-P'Y=P'u-Pv`$ for some such $`u,v`$, and $`x'=X+v`$, $`y'=Y+u`$ work.

Apply the claim with $`D=\{0,\ldots,\varrho\}`$, $`P=F(1)`$, $`P'=F(\gamma)`$ and $`s=\{b:b\le a\}`$. It yields $`x',y'`$ with $`F(1)x'=F(\gamma)y'`$, $`x'_{a+1}=c`$, $`y'_{a+1}=c'`$ and $`x'_b=y'_b=0`$ for $`b>a+1`$. This is a common flag vector at $`a+1`$ with coefficients $`(c,c')`$. It remains to verify the hypothesis of the claim.

So let $`\ell\in E^I`$ satisfy $`\ell_{f_b}=0`$ and $`(\ell\gamma)_{f_b}=0`$ for all $`b\le a`$, and put

```math
L=(\ell F(1))\cdot X=\sum_{b<\varrho}x_b\,\ell_{f_{b+1}},\qquad R=(\ell F(\gamma))\cdot Y=\sum_{b<\varrho}y_b\,(\ell\gamma)_{f_{b+1}}.
```

We show $`L=R`$. Fix $`t\in E`$ and put $`r=g\varpi(-t)\in E`$, where $`g\in E^\times`$ is the product of the two level primes and $`\varpi`$ is the element of $`S`$. The [middle Gram matrix](../definitions/grh_rat_middle.md) $`\mathrm{diag}(I_\kappa,-N)`$ is Hermitian and invertible over $`E`$ since $`N`$ is a nonzero rational integer. Its orthogonal sum with the hyperbolic planes is therefore a Hermitian unit $`J`$. Hence there is $`v\in E^I`$ with $`v^*J=\ell\gamma`$; then $`(\gamma v)^*J=v^*\gamma^*J=v^*J\gamma^{-1}=\ell`$. For both applications take $`\tau=\tfrac12\in\mathbb Q\subset E`$ as the [trace-one element](../definitions/grh_trace_one_2.md). The CM involution fixes $`\mathbb Q`$, so $`\tau+\bar\tau=\tfrac12+\tfrac12=1`$. Apply [the Bessel unipotent element realizing an Eichler matrix](grh_exists_mem_bessel_u_eq_eichler_map.md) twice, with the index $`a+1`$ and the scalar $`r`$:

- to the vector $`\gamma v`$, the row $`m=\ell`$ and the coefficients $`j=x`$. The hypotheses hold because $`x_b=0`$ for $`b\ge a+1`$ and $`\ell_{f_b}=0`$ for $`b< a+1`$. This gives $`u\in U_S`$ with matrix $`1+\tilde x\,\ell-(\gamma v+s\tilde x)\,\tilde x^*J`$ and simple-root sum $`r\sum_{b<\varrho}x_b\ell_{f_{b+1}}=rL`$, where $`\tilde x=rF(1)x`$ and $`s=\tau h(\gamma v,\gamma v)`$;
- to the vector $`v`$, the row $`m=\ell\gamma`$ and the coefficients $`j=y`$. Here $`y_b=0`$ for $`b\ge a+1`$ and $`(\ell\gamma)_{f_b}=0`$ for $`b< a+1`$. This gives $`u'\in U_S`$ with matrix $`1+\tilde y\,\ell\gamma-(v+s\tilde y)\,\tilde y^*J`$ and simple-root sum $`rR`$, where $`\tilde y=rF(1)y`$ and $`h(v,v)=h(\gamma v,\gamma v)`$ gives the same $`s`$.

Since $`F(1)x=F(\gamma)y=\gamma F(1)y`$, we have $`\tilde x=\gamma\tilde y`$, hence $`\tilde x^*J\gamma=\tilde y^*\gamma^*J\gamma=\tilde y^*J`$. Therefore

```math
u\gamma=\gamma+\tilde x\,\ell\gamma-(\gamma v+s\tilde x)\,\tilde y^*J=\gamma u'.
```

Since $`\chi_S`$ is $`\gamma`$-invariant, $`\chi_S(u_f)=\chi_S(u'_f)`$. The [change to the lattice basis](../definitions/grh_bessel_lattice_basis.md) leaves the columns $`e_b`$ and $`z`$ and the rows $`e_b`$ unchanged, so the simple-root sum of $`u_f`$ is the diagonal image of that of $`u`$, and likewise for $`u'`$. By the definition of the [Bessel character](../definitions/grh_unipotent_char.md),

```math
\chi_S(u_f)=\psi_f\bigl(-(g\varpi)^{-1}rL\bigr)=\psi_f(tL),\qquad \chi_S(u'_f)=\psi_f(tR).
```

Thus $`\psi_f(t(L-R))=1`$ for every $`t\in E`$. Both sides are continuous in $`t\in\mathbb A_{E,f}`$, and $`E`$ is dense in $`\mathbb A_{E,f}`$ by [strong approximation](../library/cassels_global_fields/assets/lib_strong_approximation.md), so $`\psi_f(t(L-R))=1`$ for every $`t\in\mathbb A_{E,f}`$. If $`L\ne R`$, then $`L-R`$ is a unit of $`\mathbb A_{E,f}`$ and $`t(L-R)`$ runs over all of $`\mathbb A_{E,f}`$, so $`\psi_f`$ would be trivial. By [the annihilator](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md) of $`\psi_f`$, every finite adele would then lie in $`\widehat{\mathfrak D}^{-1}`$, which is false. Hence $`L=R`$, which completes the step.

## Formalization

```lean
lemma Filling.hasCommonFlagVector_of_le {γ} (hr : S.CharsAgree γ) a c c' (h : HasCommonFlagVector γ
  c c' a) : c * star c = c' * star c' ∧ ∀ b ≥ a, HasCommonFlagVector γ c c' b :=
```
