---
type: lemma
title: "Siegel's formula at a finite set of places"
status: draft
source:
  kind: note
depends_on: [grh_class_sum_norm_eq, grh_class_sum_eq_sum, grh_enorm_integral_codifferent, grh_md_eval_places_rpow_half, grh_ideal_zeta_int_adeles_pow_le, grh_incl_h_fin_mem_bessel_h, grh_principal_level_eq_unitary_level, grh_mem_unitary_level_iff, grh_gram_bessel_lattice_basis, grh_gap_is_disintegration_floor_volume, lib_finite_adele_character_annihilator_inverse_different, grh_mass_near_quadric_off_places_le]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_filling_2, grh_filling_is_admissible, grh_g_idele, grh_lat_basis, grh_is_filling_level, grh_level_2, grh_filling_classes, grh_siegel_const, grh_tail_vector, grh_split_gram, grh_lat_middle, grh_shape_k, grh_shape_top, grh_shape_n, grh_place_2, grh_integral_place, grh_integral_place_r, grh_class_sum, grh_floor_volume, grh_is_disintegration, grh_incl_h_fin, grh_bessel_lattice_basis, grh_ideal_zeta, grh_volud4, grh_formalization_conventions, grh_is_level_2, grh_rat_to_places]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.IsFillingLevel.siegel_sum_le_lintegral_quadric"
  module: "New.Filling.FiniteSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FiniteSystem.lean"
  lines: "47-148"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md), and let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) for $`E`$ and a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, with prime $`N`$, real number $`b`$, [class set](../definitions/grh_filling_classes.md) $`\mathcal C_S`$, [Siegel constant](../definitions/grh_siegel_const.md) $`c_*`$ and $`k=|\kappa|`$ ([number of indices](../definitions/grh_shape_k.md)). For a class $`\gamma`$ let $`r_\gamma`$ be its chosen representative in the finite adelic unitary group of the standard form on $`\mathbb A_{E,f}^\kappa`$, and let $`\bar\pi\in\mathbb A_{E,f}^\times`$ be the conjugate generator of the split prime of $`S`$. Let $`T`$ be a finite set of finite places of $`E`$, stable under conjugation, such that the [idele](../definitions/grh_g_idele.md) $`g^{-1}`$ lies in the ring $`\mathbb A_{E,f}^{\mathrm{int},T}`$ of finite adeles integral away from $`T`$, the [lattice basis](../definitions/grh_lat_basis.md) lies in $`\mathrm{GL}(\mathbb A_{E,f}^{\mathrm{int},T})`$, and $`N^{-1}`$ is integral away from $`T`$. Let $`A=\prod_{w\in T}E_w`$ with a fixed [integral place](../definitions/grh_integral_place.md) structure, let $`\iota_T\colon E\to A`$ be the diagonal map and $`\mathrm{ev}_T\colon\mathbb A_{E,f}\to A`$ the evaluation at $`T`$. Let $`F`$ be a [level](../definitions/grh_level_2.md) over $`A`$ that is a [filling level](../definitions/grh_is_filling_level.md) for $`S`$ on $`T`$, with principal congruence subgroup $`K(g)`$, Bessel middle subgroup $`\mathsf H`$ of the unitary group of $`J=J_{T^{\mathrm{lat}}_{S,A}}`$ (the [split Gram matrix](../definitions/grh_split_gram.md) of the [lattice middle Gram matrix](../definitions/grh_lat_middle.md)), and floor quadric measure $`\mathsf q_\varrho`$ at the [top index](../definitions/grh_shape_top.md) $`\varrho`$ on $`A^I`$, $`I`$ the Bessel index set.

Write $`z_{\mathrm{fr}}`$ for the last frame vector and its index in $`I`$. Let $`f\colon A^I\to[0,\infty]`$, let $`s`$ be a finite set of pairs $`z=(\gamma,\omega)`$ with $`\gamma\in\mathcal C_S`$ and $`\omega\in E^\kappa`$, let $`t\in E`$ with $`N^2<|\Phi_v(t)|^2`$ for every infinite place $`v`$, and let $`c\colon s\to[0,\infty)`$. For $`z=(\gamma,\omega)`$ put $`x(z)=r_\gamma^{-1}\omega_f\in\mathbb A_{E,f}^\kappa`$, where $`\omega_f`$ is the image of $`\omega`$, and let $`\tau(z)=B^{\mathrm{lat}}(\bar\pi)^{-1}\bigl(x(z)-(\bar\pi\overline{\bar\pi})^{-1}t\,z_{\mathrm{fr}}\bigr)`$ be the [tail vector](../definitions/grh_tail_vector.md). Assume that for every $`z=(\gamma,\omega)\in s`$:

- $`N\sum_{j\in\kappa}\overline{\omega_j}\,\omega_j=t\bar t-N^2`$ in $`E`$, and every entry of $`x(z)`$ is integral away from $`T`$;
- for all $`e\in A^I`$ in some neighbourhood of $`\mathrm{ev}_T\circ\tau(z)`$, all $`h\in\mathsf H\cap K(g)`$ and all $`y\in A^I`$ with $`hy=e`$, one has $`c(z)\le f(y)`$.

Then for all sufficiently small sets $`L\subseteq A`$ around $`0`$ (eventually along the small sets of the neighbourhood filter of $`0`$), if $`L`$ is open and closed, put $`D_L=\{e\in A^I:(Je)_{z_{\mathrm{fr}}}-\iota_T(t)\in L\}`$. Then
```math
\Bigl(\sum_{z\in s}c(z)\Bigr)\mathrm{vol}(L)\le\max\Bigl\{(1+b^{-6})\,|\mathcal C_S|\,c_*\Bigl(\prod_v\bigl(|\Phi_v(t)|^2-N^2\bigr)\Bigr)^{k-1},0\Bigr\}\int_{A^I}^{-}(\mathbf 1_{D_L} f)(e)\,d\mathsf q_\varrho(e)
```
in $`[0,\infty]`$. Here $`\mathbf 1_{D_L} f`$ equals $`f`$ on $`D_L`$ and $`0`$ outside it, and $`\int^{-}`$ is the lower nonnegative Lebesgue integral, the supremum of integrals of nonnegative measurable pointwise minorants.

## Proof

**Step 0 (notation and standing facts).** Write $`P`$ for the [integral place structure](../definitions/grh_integral_place.md) on $`A`$. Its [distinguished subring](../definitions/grh_integral_place_r.md) is $`R=\prod_{w\in T}\mathcal O_w`$, the compact open subring of the semilocal field $`A`$. Write $`\delta`$ for its skew unit, $`\mathrm{vol}_{A^-}`$ for its Haar measure on the skew elements $`A^-`$, $`\mathrm{mod}_P`$ for its modulus, and $`\mathrm{vol}_A`$ for its Haar measure (with $`\mathrm{vol}_A(R)=1`$; product measures on $`A^\kappa`$, $`A^I`$). Write $`a\mapsto a_T`$ for evaluation $`\mathbb A_{E,f}\to A`$, also entrywise, so that $`\iota_T(t)=t_T`$. Since $`T`$ is stable under conjugation, this is a ring homomorphism commuting with the involution. Write $`\hat a\in\mathbb A_{E,f}`$ for the extension by zero of $`a\in A`$, and $`\mathbb A^{T}=\mathbb A_{E,f}^{\mathrm{int},T}`$. Put $`f_\infty`$ for the number of infinite places of $`E`$, $`n_{\mathrm{fr}}=\varrho+1`$ (the [number of frame vectors](../definitions/grh_shape_n.md)) and

```math
p=\bar\pi_T\in A^\times,\qquad t'=t_T,\qquad \beta=\frac{tt^*-N^2}{N}\in E .
```

Then $`\beta^*=\beta`$. Since every embedding of the CM field $`E`$ commutes with complex conjugation, $`\Phi_v(\beta)=(|\Phi_v(t)|^2-N^2)/N`$, which is real and $`>0`$ by hypothesis.

(a) *The norm of $`p`$.* The [filling datum](../definitions/grh_filling_2.md) gives $`\bar\pi\bar\pi^*=N`$ in $`\mathbb A_{E,f}`$. Evaluating at $`T`$ gives $`pp^*=N`$ in $`A`$, so $`N`$ is a self-adjoint unit of $`A`$.

(b) *The tail vector.* In vectors and coordinate subscripts, write $`z`$ for $`z_{\mathrm{fr}}`$. For $`\sigma\in A`$ and $`y\in A^\kappa`$ put $`\mathcal T(\sigma,y)=B^{\mathrm{lat}}(p)^{-1}\bigl(y-(pp^*)^{-1}\sigma z\bigr)\in A^I`$, the [tail vector](../definitions/grh_tail_vector.md). It is $`B^{\mathrm{lat}}(p)^{-1}`$ applied to the vector $`w(\sigma,y)`$ with zero outer blocks, entries $`y`$ on $`\kappa`$ and $`-(pp^*)^{-1}\sigma`$ at $`z`$. Hence $`\mathcal T`$ is additive in the pair: $`\mathcal T(\sigma+\sigma',y+y')=\mathcal T(\sigma,y)+\mathcal T(\sigma',y')`$. It is continuous, and its outer blocks vanish.

(c) *Form identity.* Let $`T_N=\mathrm{diag}(I_\kappa,-N)`$. By [the Gram identity of the Bessel lattice basis](grh_gram_bessel_lattice_basis.md) (with $`pp^*=N`$), $`B^{\mathrm H}J_{T_N}B=J`$ for $`B=B^{\mathrm{lat}}(p)`$; this $`J`$ is the [split Gram matrix](../definitions/grh_split_gram.md) of the [lattice middle Gram matrix](../definitions/grh_lat_middle.md). With $`e=\mathcal T(\sigma,y)`$ and $`Be=w=w(\sigma,y)`$, we get

```math
e^{\mathrm H}Je=w^{\mathrm H}J_{T_N}w=y^{\mathrm H}y-N(pp^*)^{-2}\sigma\sigma^*=y^{\mathrm H}y-(pp^*)^{-1}\sigma\sigma^* .
```

The column of $`B`$ at $`z`$ is the standard vector $`z`$ ([Bessel lattice basis](../definitions/grh_bessel_lattice_basis.md)). So $`(Je)_z=(B^{\mathrm H}J_{T_N}w)_z=(J_{T_N}w)_z=-N\cdot(-(pp^*)^{-1}\sigma)=\sigma`$. The index $`z`$ is the [top](../definitions/grh_shape_top.md) frame index $`\varrho`$, the last frame vector.

(d) *Evaluation.* By the definition, the entries of $`B^{\mathrm{lat}}(\bar\pi)^{-1}(x-(\bar\pi\bar\pi^*)^{-1}t\,z)`$ are: $`0`$ on the outer blocks, $`x_i`$ at $`i\ne k_0`$, $`\bar\pi^*x_{k_0}`$ at $`k_0`$, and $`-\bar\pi^{-1}x_{k_0}-(\bar\pi\bar\pi^*)^{-1}t`$ at $`z`$. Evaluation at $`T`$ respects sums, products, units, inverses and the involution. Hence for $`z=(\gamma,\omega)\in s`$ the point $`P_z:=\mathrm{ev}_T\circ\tau(z)`$ of the statement satisfies

```math
P_z=\mathcal T\bigl(t',x(z)_T\bigr).
```

(e) *Recovering $`y`$.* If $`e=\mathcal T(\sigma,y)`$, then $`Be=w(\sigma,y)`$, so $`y_i=(B^{\mathrm{lat}}(p)e)_i`$ for $`i\in\kappa`$.

(f) *Modulus of $`p`$.* $`N\in E^\times`$ is integral everywhere and $`N^{-1}`$ is integral off $`T`$ by hypothesis. By [the modulus lemma](grh_md_eval_places_rpow_half.md), $`\mathrm{mod}_P(N_T)^{1/2}=(\prod_v|\Phi_v(N)|)^{-1}=N^{-f_\infty}`$. The modulus is multiplicative with $`\mathrm{mod}_P(x^*)=\mathrm{mod}_P(x)`$ ([place structure](../definitions/grh_place_2.md)), and $`N_T=pp^*`$. Hence $`\mathrm{mod}_P(p)^2=N^{-2f_\infty}`$, so $`\mathrm{mod}_P(p)=N^{-f_\infty}\in(0,\infty)`$.

(g) *Topological facts.* $`\widehat{\mathcal O}_E`$ is a compact open subring of $`\mathbb A_{E,f}`$. The sets $`M\widehat{\mathcal O}_E`$, $`M\in\mathbb N_{\ge1}`$, form a neighbourhood basis of $`0`$: a basic neighbourhood of $`0`$ in the restricted product contains $`\prod_{w\in S'}\mathfrak p_w^{e_w}\times\prod_{w\notin S'}\mathcal O_w`$ for a finite $`S'`$, and this contains $`M\widehat{\mathcal O}_E`$ for $`M`$ divisible by a high power of every residue characteristic of $`S'`$. The subring $`\mathbb A^T\supseteq\widehat{\mathcal O}_E`$ is open, hence clopen (an open subgroup). For $`x\in\mathbb A_{E,f}`$ one has $`x-\widehat{x_T}\in\widehat{\mathcal O}_E`$ iff $`x\in\mathbb A^T`$: the components of $`x-\widehat{x_T}`$ vanish in $`T`$ and equal $`x_w`$ outside $`T`$. The character $`\psi_f`$ is trivial on $`\widehat{\mathcal O}_E`$ and continuous. The units of $`A`$ are dense in $`A`$: they have full $`\mathrm{vol}_A`$-measure ([place structure](../definitions/grh_place_2.md)), and nonempty open sets have positive Haar measure. Finally, $`R^I`$ is a compact open additive subgroup of $`A^I`$ preserved by $`\mathrm{GL}_I(R)`$.

**Claim 1 (step function).** There is $`\Psi\colon A^I\to[0,\infty)`$ with compact support and an open neighbourhood $`V_\Psi`$ of $`0`$ such that the following hold. (i) $`\Psi(e+v)=\Psi(e)`$ for $`v\in V_\Psi`$; in particular $`\Psi`$ is locally constant, hence continuous. (ii) $`\Psi(he)=\Psi(e)`$ for $`h\in\mathsf H\cap K(g)`$. (iii) $`\Psi\le f`$. (iv) $`c(z)\le\Psi(P_z)`$ for $`z\in s`$.

*Proof.* Write $`H=\mathsf H\cap K(g)`$, a group of matrices in $`\mathrm{GL}_I(R)`$, since $`K(g)`$ consists of integral matrices with integral inverses. For $`z\in s`$ let $`\mathcal G_z`$ be the set of $`e`$ such that $`c(z)\le f(y)`$ for every $`h\in H`$ and every $`y`$ with $`hy=e`$. By hypothesis $`\mathcal G_z`$ is a neighbourhood of $`P_z`$. Consider the continuous map $`(b,r)\mapsto(P_z+br,\ b(P_z+br))`$ on $`A\times R^I`$. At $`b=0`$ it takes the value $`(P_z,0)`$, which lies in the neighbourhood $`\mathcal G_z\times R^I`$. Since $`R^I`$ is compact, the tube lemma gives a neighbourhood $`Y_z`$ of $`0`$ in $`A`$ such that $`P_z+br\in\mathcal G_z`$ and $`b(P_z+br)\in R^I`$ for all $`b\in Y_z`$ and $`r\in R^I`$. By density of units (Step 0(g)) pick a unit $`u\in\bigcap_{z\in s}Y_z`$. Define

```math
\Psi(e)=\max\bigl(\{0\}\cup\{c(z):z\in s,\ \exists h\in H,\ u^{-1}(he-P_z)\in R^I\}\bigr).
```

(iv): take $`h=1`$. (ii): if $`h'\in H`$, then $`h\mapsto hh'`$ is a bijection of $`H`$, so the defining sets for $`h'e`$ and $`e`$ coincide. (i): put $`V_\Psi=uR^I`$, an open neighbourhood of $`0`$ (since $`u`$ is a unit). For $`v=ur`$ with $`r\in R^I`$, $`u^{-1}(h(e+v)-P_z)=u^{-1}(he-P_z)+hr`$ with $`hr\in R^I`$, and $`R^I`$ is a group. Compact support: if $`\Psi(e)\ne0`$, there are $`z`$, $`h`$ and $`r\in R^I`$ with $`he=P_z+ur`$. Then $`u\,he\in R^I`$ by the choice of $`u`$, so $`ue=h^{-1}(u\,he)\in R^I`$. Thus the support lies in the compact set $`u^{-1}R^I`$. (iii): if $`c(z)`$ occurs in the maximum, then $`he=P_z+ur\in\mathcal G_z`$ with $`h\in H`$. Applying the definition of $`\mathcal G_z`$ with $`y=e`$ gives $`c(z)\le f(e)`$. Also $`0\le f(e)`$. $`\square`$

**Claim 2 (adelic test function).** Define $`n\colon\mathbb A_{E,f}^\kappa\to[0,\infty)`$ by $`n(x)=\mathbf 1[x\in(\mathbb A^T)^\kappa]\,\Psi(\mathcal T(t',x_T))`$. Then $`n`$ is locally constant, has compact support, and $`n(kx)=n(x)`$ for $`k`$ in the column level $`K_c`$ and all $`x`$.

*Proof.* Local constancy: the indicator of the clopen set $`(\mathbb A^T)^\kappa`$ is locally constant. The map $`x\mapsto\mathcal T(t',x_T)`$ is continuous and $`\Psi`$ is locally constant, so the composite is locally constant.

Compact support: let $`C_\Psi`$ be the compact closure of the support of $`\Psi`$, and $`\lambda(e)=\bigl(\widehat{(B^{\mathrm{lat}}(p)e)_i}\bigr)_{i\in\kappa}`$, a continuous map $`A^I\to\mathbb A_{E,f}^\kappa`$. If $`n(x)\ne0`$, then $`x\in(\mathbb A^T)^\kappa`$ and $`e=\mathcal T(t',x_T)\in C_\Psi`$. By Step 0(e), $`x_T=(B^{\mathrm{lat}}(p)e)|_\kappa`$, so $`x=\lambda(e)+(x-\widehat{x_T})\in\lambda(C_\Psi)+\widehat{\mathcal O}_E^\kappa`$ by Step 0(g). This is a sum of two compact sets, hence compact.

Invariance: let $`k\in K_c`$. The filling datum makes $`K_c`$ a [level subgroup](../definitions/grh_is_level_2.md), so $`K_c\subseteq\mathrm{GL}_\kappa(\widehat{\mathcal O}_E)\subseteq\mathrm{GL}_\kappa(\mathbb A^T)`$. Hence $`kx\in(\mathbb A^T)^\kappa`$ iff $`x\in(\mathbb A^T)^\kappa`$. Next, let $`D(k)=\mathrm{diag}(I_\varrho,k,1,I_\varrho)`$ and let $`\iota(k)=B^{\mathrm{lat}}(\bar\pi)^{-1}D(k)B^{\mathrm{lat}}(\bar\pi)`$ be the [finite adelic inclusion](../definitions/grh_incl_h_fin.md), with $`h:=\iota(k)_T`$. Note $`(B^{\mathrm{lat}}(\bar\pi))_T=B^{\mathrm{lat}}(p)`$. We have $`w(t',k_Ty)=D(k)_Tw(t',y)`$, hence

```math
\mathcal T(t',(kx)_T)=B^{\mathrm{lat}}(p)^{-1}D(k)_TB^{\mathrm{lat}}(p)\,\mathcal T(t',x_T)=h\,\mathcal T(t',x_T).
```

We show $`h\in\mathsf H\cap K(g)`$; then Claim 1(ii) gives $`n(kx)=n(x)`$.
- *$`h\in\mathsf H`$.* $`\iota(k)`$ is unitary for the lattice Gram matrix over $`\mathbb A_{E,f}`$, and by [the Bessel-subgroup lemma](grh_incl_h_fin_mem_bessel_h.md) it fixes all $`e_a,e_a^*`$ and $`z`$. Evaluation at $`T`$ maps the lattice Gram matrix over $`\mathbb A_{E,f}`$ to $`J`$ and preserves these identities. So $`h\in U(J)`$ fixes $`e_a,e_a^*,z`$, that is, $`h\in\mathsf H`$.
- *$`h\in K(g)`$.* By [admissibility](../definitions/grh_filling_is_admissible.md), $`K_c=\iota^{-1}(K(g))`$, so $`\iota(k)`$ lies in the principal congruence subgroup of $`S`$. By [the principal-level lemma](grh_principal_level_eq_unitary_level.md), that subgroup is the congruence subgroup of $`U(J_{\mathbb A_{E,f}})`$ modulo the [idele](../definitions/grh_g_idele.md) $`g`$ with respect to $`\widehat{\mathcal O}_E`$. Since $`g^{-1}\in\mathbb A^T`$, [the local criterion](grh_mem_unitary_level_iff.md) gives that $`\iota(k)_T`$ is in the congruence subgroup of $`U(J)`$ modulo $`g_T`$ with respect to $`R=\prod_{w\in T}\mathcal O_w`$. As $`F`$ is a [filling level](../definitions/grh_is_filling_level.md), $`g_T=g_F`$, and this subgroup is the principal congruence subgroup $`K(g)`$ of the [level](../definitions/grh_level_2.md) $`F`$. $`\square`$

**Step 3 (Siegel's formula).** The filling bounds give $`k\ge1000(2\varrho+2)\ge3`$. The column level is open and contained in $`G_f\cap\mathrm{GL}_\kappa(\widehat{\mathcal O}_E)`$. By Claim 2, $`n`$ satisfies the hypotheses of [Siegel's formula](grh_class_sum_norm_eq.md) with $`K=K_c`$, $`\Phi_0=n`$, and $`\alpha=\beta`$ ($`\beta^*=\beta`$, $`\mathrm{Re}\Phi_v(\beta)>0`$ by Step 0). Use the Haar normalizations of that formula. The measure of $`\widehat{\mathcal O}_E`$ is $`\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ ([the integral-adele volume](../definitions/grh_volud4.md)), and the subgroup of $`\mathbb A^+=\{z\in\mathbb A_{E,f}:z^*=z\}`$ annihilating $`\widehat{\mathcal O}_E`$ under $`(z,x)\mapsto\psi_f(zx)`$ has measure $`1`$. With

```math
F(z)=\int\psi_f\bigl(\tfrac12z(x^{\mathrm H}x-\beta)\bigr)\,n(x)\,dx,\qquad I_0=\int_{\mathbb A^+}F(z)\,dz,
```

and $`\sigma_h`$ as there, the sums $`\sum_x\sigma_h(x)`$ converge. By [the class-sum lemma](grh_class_sum_eq_sum.md) (the [class sum](../definitions/grh_class_sum.md) over $`\mathcal C_S`$ is unweighted), we get

```math
\sum_{\gamma\in\mathcal C_S}\sum_{x\in E^\kappa}\sigma_{r_\gamma}(x)=C\,I_0,\qquad C=|\mathcal C_S|\,|D_E|^{1/4}\prod_v\frac{\pi^k}{(k-1)!}\Bigl(\frac{|\Phi_v(t)|^2-N^2}{N}\Bigr)^{k-1}>0 .
```

Here $`r_\gamma`$ is the chosen representative. Let $`z=(\gamma,\omega)\in s`$. Dividing the norm equation by $`N\ne0`$ gives $`\omega^{\mathrm H}\omega=\beta`$, so $`\sigma_{r_\gamma}(\omega)=n(r_\gamma^{-1}\omega_f)=n(x(z))`$. Since $`x(z)\in(\mathbb A^T)^\kappa`$, Step 0(d) gives $`n(x(z))=\Psi(P_z)\ge c(z)`$ by Claim 1(iv). The elements of $`s`$ are distinct pairs and all terms are $`\ge0`$. Hence

```math
\sum_{z\in s}c(z)\le\sum_{(\gamma,\omega)\in s}\sigma_{r_\gamma}(\omega)\le C\,I_0=C|I_0| .
```

If $`\sum_zc(z)=0`$, the conclusion holds trivially (its left side is $`0`$) for every $`L`$. Assume from now on that $`\Sigma:=\sum_zc(z)>0`$, and put $`r=(1+b^{-6})/(1+2^{-n_{\mathrm{fr}}})`$. The filling bound $`2^{-\varrho}\le b^{-6}`$ gives $`2^{-n_{\mathrm{fr}}}<2^{-\varrho}\le b^{-6}`$, so $`r>1`$. Hence

```math
\Sigma< r\,\Sigma\le r\,C\,|I_0| .
```

In particular $`I_0\ne0`$. Since $`I_0`$ is a Bochner integral, this implies that $`F`$ is integrable by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

**Step 4 (localisation near the quadric).** For $`M\in\mathbb A_{E,f}`$ let $`C_M=\{z\in\mathbb A^+:\psi_f(Mzx)=1\ \forall x\in\widehat{\mathcal O}_E\}`$. It is a subgroup containing the open set $`\{z:Mz\in\widehat{\mathcal O}_E\}`$, hence open and measurable. For $`\sigma\in A`$ put $`b(\sigma)=(pp^*)^{-1}\sigma\sigma^*-N-\beta_T\in A`$ and

```math
G(M,\sigma)=\int_{\mathbb A^+}\mathbf 1_{C_M}(z)\,F(z)\,\psi_f\bigl(-\tfrac12z\,\widehat{b(\sigma)}\bigr)\,dz .
```

We claim that $`G(M,\sigma)\to I_0`$ as $`(M,\sigma)\to(0,t')`$ in $`\mathbb A_{E,f}\times A`$. The integrands are almost everywhere strongly measurable, since $`F`$ is integrable, the character factor is continuous in $`z`$, and $`C_M`$ is Borel. They are bounded by the integrable function $`|F|`$. Fix $`z`$. For $`M`$ in the open neighbourhood $`\{M:Mz\in\widehat{\mathcal O}_E\}`$ of $`0`$ we have $`z\in C_M`$, since $`\psi_f`$ is trivial on $`\widehat{\mathcal O}_E`$. The map $`\sigma\mapsto\psi_f(-\frac12z\widehat{b(\sigma)})`$ is continuous. From $`tt^*=N(\beta+N)`$ in $`E`$ and $`pp^*=N`$ we get $`t't'^*=pp^*(\beta_T+N)`$, that is $`b(t')=0`$, so this map takes the value $`\psi_f(0)=1`$ at $`t'`$. So the integrand tends to $`F(z)`$ pointwise. Dominated convergence (along a countable neighbourhood basis of $`(0,t')`$) proves the claim. Since $`rC|I_0|>\Sigma`$, there are open neighbourhoods $`U_a`$ of $`0`$ in $`\mathbb A_{E,f}`$ and $`U_b`$ of $`t'`$ in $`A`$ with

```math
\Sigma< r\,C\,|G(M,\sigma)|\qquad(M\in U_a,\ \sigma\in U_b). \qquad\text{(1)}
```

The element $`\beta_\sigma=\beta+\widehat{b(\sigma)}`$ is self-adjoint, because $`b(\sigma)^*=b(\sigma)`$ and extension by zero commutes with the involution. As $`\psi_f`$ is additive, pulling the constant into the $`x`$-integral gives

```math
G(M,\sigma)=\int_{C_M}\int\psi_f\bigl(\tfrac12z(x^{\mathrm H}x-\beta_\sigma)\bigr)\,n(x)\,dx\,dz . \qquad\text{(2)}
```

**Step 5 (choice of the small sets and reduction).** Choose an open neighbourhood $`W`$ of $`0`$ in $`A`$ with $`t'+W\subseteq U_b`$ and $`\mathcal T(\tau,0)\in V_\Psi`$ for $`\tau\in W`$; this is possible because $`\tau\mapsto\mathcal T(\tau,0)`$ is continuous and vanishes at $`0`$. We prove the inequality for every clopen $`L\subseteq W`$, which is the asserted eventual statement along the small sets of the neighbourhood filter of $`0`$. Fix such an $`L`$ and put

```math
\Phi(e)=\mathbf 1_L\bigl((Je)_z-t'\bigr)\,\Psi(e),\qquad Q=\int^{-}\Phi\,d\mathsf q_\varrho,\qquad K=r\,C\,(1+2^{-n_{\mathrm{fr}}})\mathrm{vol}_{\widehat{\mathcal O}}(E)^k\mathrm{mod}_P(p).
```

$`\Phi`$ is continuous, since $`L`$ is clopen and $`\Psi`$ is continuous. It has compact support inside that of $`\Psi`$, and $`\Phi\le\mathbf 1_L((Je)_z-t')f`$ by Claim 1(iii). Also $`0< K<\infty`$ by Step 0(f). We show $`\Sigma\mathrm{vol}_A(L)\le KQ`$. If $`Q=\infty`$ this is clear, since $`K>0`$. Otherwise it suffices to show $`\Sigma\mathrm{vol}_A(L)\le a'c'`$ for all reals $`a'>K`$ and $`c'>Q`$, and let $`a'\downarrow K`$, $`c'\downarrow Q`$. Fix such $`a',c'`$.

**Claim 3 (local mass near the quadric).** There is an open neighbourhood $`V`$ of $`0`$ in $`A`$ such that every measurable $`S\subseteq V`$ satisfies

```math
I(S):=\int_A\int_{\{y\in A^\kappa:\ y^{\mathrm H}y-((pp^*)^{-1}\sigma\sigma^*-N)\in S\}}\Phi(\mathcal T(\sigma,y))\,dy\,d\sigma\le\mathrm{mod}_P(p)\,\mathrm{vol}_{A^-}\{\Gamma\in A^-:\delta^{-1}\Gamma\in S\}\,c' .
```

*Proof.* Write $`F_{\mathrm{lev}}`$ for the level in the statement. Let $`J_{zz}=-N`$ and $`\beta_0=\delta J_{zz}=-\delta N\in A^-`$. By the definition of a [level](../definitions/grh_level_2.md), $`\mathsf q_\varrho=\ell_{\beta_0}`$, where $`\ell_b=(v\mapsto B_{F_{\mathrm{lev}},\varrho}v)_*\delta_{J_{\mathcal Q_{\varrho,m},I_\iota},b}`$. By [the floor disintegration](grh_gap_is_disintegration_floor_volume.md) (with floor $`\varrho`$; $`J`$ is a Hermitian unit since $`F_{\mathrm{lev}}`$ is a level), $`(\ell_b)_{b\in A^-}`$ is a [disintegration](../definitions/grh_is_disintegration.md) of the [floor volume](../definitions/grh_floor_volume.md) $`\mathrm{vol}_{\ge\varrho}`$ along $`q_J(e)=e^{\mathrm H}Je`$. The indices of floor $`\ge\varrho`$ are exactly those of $`\kappa\sqcup\{z\}`$. So $`\mathrm{vol}_{\ge\varrho}=(E_\varrho)_*\mathrm{vol}_{\kappa\sqcup\{z\}}`$, with $`E_\varrho`$ the extension by zero, and $`q_J(E_\varrho w)=w^{\mathrm H}T^{\mathrm{lat}}w`$.

*Choice of $`V`$.* By property 1 of a disintegration, $`b\mapsto\int\Phi\,d\ell_b`$ is continuous on $`A^-`$. Since $`\int\Phi\,d\ell_{\beta_0}=Q< c'`$, the set $`O=\{b\in A^-:\int\Phi\,d\ell_b< c'\}`$ is open in $`A^-`$ and contains $`\beta_0`$; write $`O=A^-\cap U'`$ with $`U'\subseteq A`$ open. The map $`a\mapsto\delta(a-N)`$ is continuous with value $`\beta_0`$ at $`0`$; let $`V`$ be the preimage of $`U'`$. If $`S\subseteq V`$, $`b\in A^-`$ and $`a:=\delta^{-1}b+N\in S`$, then $`\delta(a-N)=b\in U'\cap A^-`$, so $`\int\Phi\,d\ell_b< c'`$.

*Change of variables.* Let $`\mathsf W`$ be the middle block of $`B^{\mathrm{lat}}(p)^{-1}`$ and $`\Lambda(y,\sigma)=\mathsf W\bigl(y\oplus(-(pp^*)^{-1}\sigma)\bigr)`$, a linear map of $`A^{\kappa\sqcup\{z\}}`$. Then $`\mathcal T(\sigma,y)=E_\varrho\Lambda(y,\sigma)`$. By the [Bessel lattice basis](../definitions/grh_bessel_lattice_basis.md), $`\mathsf W`$ is block lower triangular with diagonal blocks $`\mathrm{diag}_{k_0}(p^*)`$ and $`1`$, so $`\det\mathsf W=p^*`$. Hence $`\det\Lambda=-p^*(pp^*)^{-1}=-p^{-1}`$, a unit, with $`\mathrm{mod}_P(-p^{-1})=\mathrm{mod}_P(p)^{-1}`$. The place axiom for linear maps gives $`\Lambda_*\mathrm{vol}=\mathrm{mod}_P(p)\mathrm{vol}`$. Take $`S\subseteq V`$ measurable. By Tonelli and Step 0(c), $`q_J(\mathcal T(\sigma,y))+N=y^{\mathrm H}y-((pp^*)^{-1}\sigma\sigma^*-N)`$. Hence, with the measurable function $`g(w)=\mathbf 1_S(w^{\mathrm H}T^{\mathrm{lat}}w+N)\,\Phi(E_\varrho w)`$,

```math
I(S)=\int g(\Lambda(y,\sigma))\,d(y,\sigma)=\mathrm{mod}_P(p)\int g\,d\mathrm{vol}=\mathrm{mod}_P(p)\int\mathbf 1_S(q_J(e)+N)\,\Phi(e)\,d\mathrm{vol}_{\ge\varrho}(e).
```

Property 2 of the disintegration, applied to the measurable $`(a,e)\mapsto\mathbf 1_S(a+N)\Phi(e)`$, turns the last integral into $`\int_{A^-}\mathbf 1_S(\delta^{-1}b+N)\int\Phi\,d\ell_b\,db`$. By the choice of $`V`$, this is at most $`c'\mathrm{vol}_{A^-}\{b:\delta^{-1}b+N\in S\}`$. Finally, $`\delta N\in A^-`$ (since $`\delta^*=-\delta`$ and $`N^*=N`$), and $`\{b:\delta^{-1}b+N\in S\}=\{\Gamma:\delta^{-1}\Gamma\in S\}-\delta N`$. Translation invariance of $`\mathrm{vol}_{A^-}`$ gives the claim. $`\square`$

**Step 7 (choice of $`M`$ and the local constants).** By Step 0(g), choose $`M\in\mathbb N_{\ge1}`$ with $`M\widehat{\mathcal O}_E\subseteq U_a\cap\{a:a_T\in V\}`$. Then $`M\in U_a`$. Put $`m=M^{-1}\in\mathbb A_{E,f}`$, so $`Mm=1`$, and $`S=\{a\in A:m_Ta\in R\}`$, a measurable set. We have $`S\subseteq V`$: if $`m_Ta\in R`$, then $`\widehat{m_Ta}\in\widehat{\mathcal O}_E`$, so $`(M\widehat{m_Ta})_T=a`$ lies in $`V`$.

$`C_M`$ is compact. It is an open, hence closed, subgroup of the closed subgroup $`\mathbb A^+`$. If $`z\in C_M`$, then $`\psi_f(xMz)=1`$ for all $`x\in\widehat{\mathcal O}_E`$, so $`dMz\in\widehat{\mathcal O}_E`$ for $`d`$ in the different by [the annihilator](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md) of $`\psi_f`$. Taking $`d\in\mathbb N_{\ge1}`$ in the different (its norm), $`C_M\subseteq(dM)^{-1}\widehat{\mathcal O}_E`$, which is compact. Hence $`\mathrm{vol}(C_M)<\infty`$.

Let $`\mu=3\varrho+5=n_{\mathrm{fr}}+2\varrho+4`$. The filling bound $`n_{\mathrm{fr}}[E:\mathbb Q]\le2^{2\varrho}`$ gives $`1\cdot[E:\mathbb Q]\le2^{2\varrho}`$. So [the ideal zeta bound](grh_ideal_zeta_int_adeles_pow_le.md) (with $`u=n_{\mathrm{fr}}`$, $`v=2\varrho`$ and exponent $`1`$) gives $`\zeta_{\widehat{\mathcal O}_E}(\mu)\le1+2^{-n_{\mathrm{fr}}}\le2`$ ([ideal zeta sum](../definitions/grh_ideal_zeta.md)). Also $`2(\mu+1)=6\varrho+12\le1000(2\varrho+2)\le k`$. [The mass-transfer lemma](grh_mass_near_quadric_off_places_le.md) applies with $`s`$ the image of $`M`$ in the finite adeles and $`m=M^{-1}`$, so $`sm=1`$. The element $`\beta`$ is self-adjoint, $`T`$ is stable under conjugation and carries the integral place structure $`P`$ on its product of completions, and $`\mathrm{vol}(C_M)<\infty`$ by compactness. With the zeta and rank bounds just checked, the lemma gives $`v\in[0,\infty)`$ with

```math
\mathrm{vol}(C_M)\mathrm{vol}_{A^-}\{\Gamma:m_T\delta^{-1}\Gamma\in R\}\,v\le(1+2^{-n_{\mathrm{fr}}})\mathrm{vol}_{\widehat{\mathcal O}}(E)^k, \qquad\text{(3)}
```

and the transfer identity for all $`a\in A`$ and measurable $`f'\ge0`$ on $`A^\kappa`$.

**Step 8 (assembly).** Let $`\tau\in L`$ and $`\sigma=t'+\tau\in U_b`$. The measure $`n(x)\,dx`$ is finite, because $`n`$ is bounded with compact support. By (1), (2), [Fourier inversion](grh_enorm_integral_codifferent.md) over $`C_M`$ (with $`\beta_\sigma`$), and the transfer identity with $`a=b(\sigma)`$ and the continuous $`f'=\Psi(\mathcal T(t',\cdot))`$:

```math
\Sigma< rC\mathrm{vol}(C_M)\int_{\{m(x^{\mathrm H}x-\beta_\sigma)\in\widehat{\mathcal O}_E\}}\mathbf 1[x\in(\mathbb A^T)^\kappa]\,\Psi(\mathcal T(t',x_T))\,dx
=rC\mathrm{vol}(C_M)\,v\int_{\{m_T(y^{\mathrm H}y-(\beta_T+b(\sigma)))\in R\}}\Psi(\mathcal T(t',y))\,dy .
```

Here $`\beta_T+b(\sigma)=(pp^*)^{-1}\sigma\sigma^*-N`$, so the domain is $`\{y:y^{\mathrm H}y-((pp^*)^{-1}\sigma\sigma^*-N)\in S\}`$. Moreover $`\Psi(\mathcal T(t',y))=\Phi(\mathcal T(\sigma,y))`$ for every $`y`$. Indeed, $`\mathcal T(\sigma,y)=\mathcal T(t',y)+\mathcal T(\tau,0)`$ by Step 0(b) with $`\mathcal T(\tau,0)\in V_\Psi`$, and $`(J\mathcal T(\sigma,y))_z-t'=\tau\in L`$ by Step 0(c). Writing $`h(\sigma)`$ for the inner integral of $`I(S)`$, we get $`\Sigma\le rC\mathrm{vol}(C_M)\,v\,h(t'+\tau)`$ for $`\tau\in L`$. The function $`h`$ is measurable by Tonelli. Integrate over $`L`$, enlarge to $`A`$, translate by $`t'`$ (Haar invariance) and apply Claim 3 to $`S\subseteq V`$:

```math
\Sigma\mathrm{vol}_A(L)\le rC\mathrm{vol}(C_M)\,v\int_Ah(\sigma)\,d\sigma\le rC\mathrm{mod}_P(p)\,c'\,\mathrm{vol}(C_M)\mathrm{vol}_{A^-}\{\Gamma:\delta^{-1}\Gamma\in S\}\,v .
```

Since $`\{\delta^{-1}\Gamma\in S\}=\{m_T\delta^{-1}\Gamma\in R\}`$, (3) bounds the right side by $`Kc'\le a'c'`$. This proves $`\Sigma\mathrm{vol}_A(L)\le KQ`$.

**Step 9 (the constant).** By Step 0(f), $`\mathrm{mod}_P(p)=N^{-f_\infty}`$, and $`\prod_v`$ has $`f_\infty`$ factors. Therefore

```math
K=\frac{1+b^{-6}}{1+2^{-n_{\mathrm{fr}}}}\,|\mathcal C_S|\,|D_E|^{1/4}\Bigl(\frac{\pi^k}{(k-1)!}\Bigr)^{f_\infty}\frac{\prod_v(|\Phi_v(t)|^2-N^2)^{k-1}}{N^{f_\infty(k-1)}}\,(1+2^{-n_{\mathrm{fr}}})\mathrm{vol}_{\widehat{\mathcal O}}(E)^k\,N^{-f_\infty}
=(1+b^{-6})\,|\mathcal C_S|\,c_*\Bigl(\prod_v(|\Phi_v(t)|^2-N^2)\Bigr)^{k-1},
```

by the definition of the [Siegel constant](../definitions/grh_siegel_const.md) $`c_*=(\pi^k/((k-1)!N^k))^{f_\infty}|D_E|^{1/4}\mathrm{vol}_{\widehat{\mathcal O}}(E)^k`$. This value is positive, so it equals the maximum with $`0`$ in the statement. Finally, Step 5 gives the continuous nonnegative pointwise minorant $`\Phi\le\mathbf 1_{D_L}f`$. Every nonnegative measurable simple function bounded above by $`\Phi`$ is also bounded above by $`\mathbf 1_{D_L}f`$. Taking the two suprema over such minorants gives the lower-integral comparison for arbitrary $`f`$.
```math
Q\le\int_{A^I}^{-}(\mathbf 1_{D_L}f)(e)\,d\mathsf q_\varrho(e).
```
With Step 8 this gives the asserted inequality for every clopen $`L\subseteq W`$. $`\blacksquare`$

## Formalization

```lean
lemma siegel_sum_le_lintegral_quadric {f s} {t : E} (ht : ∀ v, S.N ^ 2 < ‖Φ v t‖ ^ 2) {c :
  _ → ℝ≥0} : let x (z : S.Classes × _) := z.1.out⁻¹.1.1 *ᵥ (↑) ∘ z.2
  (∀ z ∈ s, (S.N * star z.2 ⬝ᵥ z.2 = t * star t - S.N ^ 2 ∧ ∀ i, x z i ∈ integralOff T) ∧ ∀ᶠ e in 𝓝
    (evalPlaces T ∘ tailVector S.piBar t (x z)), ∀ k ∈ besselH ⊓ F.congGroup, ∀ y, k *ᵥ y = e →
    ↑(c z) ≤ f y) → ∀ᶠ L in (𝓝 0).smallSets, IsClopen L → (∑ z ∈ s, ↑(c z)) * volume L ≤ .ofReal
    ((1 + S.b⁻¹ ^ 6) * Fintype.card S.Classes * S.siegelConst * (∏ v,
    (‖Φ v t‖ ^ 2 - S.N ^ 2)) ^ (𝔰.k - 1)) * ∫⁻ e,
    {e | ((S.latMiddle _).splitGram *ᵥ e) (𝔰.besselFrame 𝔰.top) - ratToPlaces T t ∈ L}.indicator f e
    ∂F.floorQuadric 𝔰.top
```
