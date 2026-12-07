---
type: lemma
title: "A generator of the finite part with integral vacuum values and Galois-conjugate jets"
status: draft
source:
  kind: note
depends_on: [grh_lattice_module_cm_curve, grh_omega0_mem_cm_curve_lattice, grh_norm_a1_le_one, grh_gal_conjugate, grh_monomial_section_mem, grh_exists_finite_part_of_is_tight_frame, grh_data_inner_rho_of_vac_elem, grh_space_theta_u3f1, grh_is_locally_constant_rho_fin_vec, grh_exists_finite_image_approx, grh_rho_fin_vec_mem_finite_part, grh_proj_real_of_mem_finite_part, grh_norm_map_psi0, grh_card_infinite_place_e, grh_gap_norm_gal_vacuum_root, grh_phi_algebra_map, lib_strong_approximation, grh_complex_multiplication_theta, grh_cm_lattice_chowla_selberg, grh_is_algebraic_of_padic, grh_is_compact_range_norm_theta_shift, grh_is_tight_frame_zeta_pow, grh_heis_rep_right_rho, grh_space_smul_apply, grh_star_zeta]
uses_definitions: [grh_parameters_2, grh_parameters_k, grh_parameters_n1, grh_parameters_e, grh_space_2, grh_space_is_std, grh_vac_elem, grh_fin_vec_2, grh_space_finite_part, grh_space_theta, grh_space_u3f1, grh_big_omega, grh_is_jet_conjugate, grh_place_perm, grh_jet_scale, grh_af, grh_num_inf_places, grh_adelic_heis, grh_adelic_sum, grh_area_scale, grh_cm_lattice_sections, grh_cm_lattice_theta, grh_data_inner, grh_fin_heis_op, grh_fin_vac, grh_is_appell_humbert, grh_is_tight_frame, grh_jet_series, grh_linear_series, grh_monomial_section, grh_multiplier, grh_parameters_cm_curve, grh_parameters_omega_0, grh_period_factor, grh_proj_real, grh_theta_shift, grh_theta_space, grh_twisted_translate, grh_vacuum_fn, grh_vacuum_root, lib_normalized_sigma_function, grh_padic_place]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.exists_isJetConjugate_generator"
  module: "New.Curve.ConjugateGenerator"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugateGenerator.lean"
  lines: "26-85"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), $`K=K(P)=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ the [attached imaginary quadratic field](../definitions/grh_parameters_k.md), and $`\mathrm{Gal}(\mathbb C/K)`$ the group of field automorphisms of $`\mathbb C`$ fixing $`K`$. For $`s\in\mathbb N`$ let $`N_1=N_1(s)`$ be the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$ and $`E_s`$ the [cyclotomic field attached](../definitions/grh_parameters_e.md) to $`P`$ and $`s`$. Then there is $`C\in\mathbb N`$ such that for every $`s\in\mathbb N`$ there is a map $`B\colon\mathrm{Gal}(\mathbb C/K)\to\mathbb A_{E_s,f}`$ with the following property.

For every finite index set $`n`$, every sign vector $`\varepsilon\colon n\to\mathbb Z^\times`$ and every [standard](../definitions/grh_space_is_std.md) [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ over $`E_s`$ with index set $`n`$ and signs $`\varepsilon`$, write $`\varphi^\circ_V`$ for its [vacuum element](../definitions/grh_vac_elem.md), $`\widetilde{\varphi^\circ_V}(y)=\theta_V(\varrho_V(y)\varphi^\circ_V)`$ for its theta-evaluation realization on $`\mathbb A_{E_s}^n`$ (where $`\theta_V`$ is the [theta functional](../definitions/grh_space_theta.md) and $`\varrho_V`$ are the [Heisenberg operators](../definitions/grh_space_u3f1.md)), and $`\lambda_f(x)`$ for the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) of $`x\in\mathbb A_{E_s,f}^n`$. Then:

1. there is $`c\in\mathbb C`$, $`c\ne0`$, such that $`|\iota_p(c\,\theta_V(\varrho_V(\lambda_f(x))\varphi^\circ_V))|\le1`$ for every prime $`p`$, every $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$ and every $`x\in\mathbb A_{E_s,f}^n`$, and

   $`\displaystyle \bigl|\sigma\bigl(c\,\theta_V(\varrho_V(\lambda_f(x))\varphi^\circ_V)\bigr)\bigr|\le\exp\bigl(C\,N_1^2\bigr)^{|n|}`$

   for every $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$ and every $`x\in\mathbb A_{E_s,f}^n`$;

2. there is $`F`$ in the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$ with $`\theta_V(F)=1`$, where $`\theta_V`$ is the [theta functional](../definitions/grh_space_theta.md), such that

```math
\mathcal W_f(V)\subseteq\mathrm{span}_{\mathbb C}\{\varrho_V(\lambda_f(x))F: x\in\mathbb A_{E_s,f}^n\},
```

with $`\varrho_V`$ the [Heisenberg operators](../definitions/grh_space_u3f1.md), and such that for every $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$ there are $`t\in\mathbb C`$ and $`F'\in\mathcal W_f(V)`$ with $`|t|^2=\Omega_{\mathrm{arch}}(P,s)^{-1}`$, the [constant](../definitions/grh_big_omega.md) $`\Omega_{\mathrm{arch}}`$, for which, for every $`x\in\mathbb A_{E_s,f}^n`$, the pairs $`(\varrho_V(\lambda_f(x))F,\mathrm{per}_P(s))`$ and $`(\varrho_V(\lambda_f(B(\sigma)x))F',t)`$ are [jet conjugate](../definitions/grh_is_jet_conjugate.md) under $`(\sigma,v\mapsto\sigma\cdot v)`$. Here $`v\mapsto\sigma\cdot v`$ is the [action](../definitions/grh_place_perm.md) of $`\sigma`$ on the infinite places of $`E_s`$, $`\mathrm{per}_P(s)`$ is the [Taylor expansion scale](../definitions/grh_jet_scale.md), and $`B(\sigma)x`$ is the componentwise product.

## Proof

Throughout, $`G=\mathrm{Gal}(\mathbb C/K)`$, $`\mathcal O_K`$ is the ring of integers of $`K`$, $`\iota_f`$ denotes a diagonal embedding into finite adeles, and for $`\gamma\in E_s^n`$ we write $`c_f(\gamma)=\alpha^{-1}\iota_f(\gamma)\in\mathbb A_{E_s,f}^n`$ (componentwise), with $`\alpha`$ the finite idele of the Weil datum. We write $`\varrho(u)`$ for $`\varrho_V(\lambda_f(u))`$ when $`u\in\mathbb A_{E_s,f}^n`$, and $`v_0=\varphi^\circ_V`$.

**Step 0: two routine facts about the model.**

(a) *Composition law.* By the [formula](../definitions/grh_space_u3f1.md) for $`\varrho_V`$, for $`y,y'\in\mathbb A_E^n`$ and $`c\in\mathcal S(V)`$,
```math
(\varrho_V(y)\varrho_V(y')c)(x)=\beta(y,x)\beta(y',x-y)c(x-y-y')=\beta(y',y)^{-1}(\varrho_V(y+y')c)(x),
```
using that $`\beta`$ is multiplicative in each variable. Since $`\beta(y+y',y+y')=\beta(y,y)=\beta(y',y')=1`$, we have $`\beta(y',y)^{-1}=\beta(y,y')`$. For $`y=\lambda_f(a)`$, $`y'=\lambda_f(b)`$ the archimedean components vanish and the finite part of $`J_{\varepsilon,\mathbb A}`$ is the identity, so by the [definition](../definitions/grh_adelic_heis.md) of $`\beta`$
```math
\varrho(a)\varrho(b)=\psi_0\Bigl(\tfrac12\textstyle\sum_{i\in n}\overline{b_i}a_i\Bigr)\,\varrho(a+b),\qquad \psi_0(z)=\psi_f(j\alpha\overline\alpha z).
```
In particular $`\varrho(0)=\mathrm{id}`$ (as $`\beta(0,\cdot)=1`$), and by [unit norm](grh_norm_map_psi0.md) of $`\psi_0`$-values, $`|\phi(\psi_0(z))|=1`$ for every $`z\in\mathbb A_{E_s,f}`$ and every $`\phi\in G`$ or $`\phi=\iota_p`$ a ring homomorphism $`\mathbb C\to\mathbb C_p`$.

(b) *Constant terms of jets.* For a multi-index $`\alpha=0`$, the Fock vector $`v_\alpha(y)=\exp(-\sum|y_\lambda|^2/2)`$ of the [scaled jet series](../definitions/grh_jet_series.md) is the Gaussian vacuum, so $`I_V(v_\alpha)`$ for $`\alpha=0`$ is the [real vacuum projection](../definitions/grh_proj_real.md) $`P^\infty_V`$ and $`[z^0]T_{V,a}g=\theta_V(P^\infty_Vg)`$ for every $`a`$. If $`g\in\mathcal W_f(V)`$, then $`P^\infty_Vg=g`$ by [the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md), so $`[z^0]T_{V,a}g=\theta_V(g)`$.

**Step 1: setup.** Since $`16\mid18480\mid N_0`$, write $`2(d+1)=qN_0`$; $`q`$ is odd because $`N_0\nmid d+1`$, so $`d+1=q\,(N_0/2)`$ with $`8\mid N_0/2`$, hence $`d\equiv7\pmod8`$. In particular $`-d\equiv1\pmod4`$, so $`\mathcal O_K=\mathbb Z+\mathbb Z\omega`$ with $`\omega=(1+i\sqrt d)/2`$, whose fundamental parallelogram has area $`|\mathrm{Im}\omega|=\sqrt d/2`$. Let $`C_P`$ be the [chosen CM datum](../definitions/grh_parameters_cm_curve.md) and $`\Omega_0`$ the [chosen period](../definitions/grh_parameters_omega_0.md). By [the period lattice of the chosen CM datum](grh_lattice_module_cm_curve.md), $`\Lambda_{C_P}=\Omega_0\mathcal O_K`$, so $`\mathrm{area}(C_P)=|\Omega_0|^2\sqrt d/2`$ (the area is the covolume of $`\Lambda_{C_P}`$, independent of the basis), and $`\Omega_0\in\Lambda_{C_P}`$ by [the chosen period lies in the lattice](grh_omega0_mem_cm_curve_lattice.md). For each $`\sigma\in G`$ apply [complex multiplication for translated CM theta functions](grh_complex_multiplication_theta.md) to $`(C_P,\sigma,\Omega_0)`$: this gives $`\Omega_\sigma\in\mathbb C^\times`$, $`e_\sigma\in\mathbb Z_{>0}`$, $`\beta_\sigma\in\mathbb A_{K,f}`$ and $`a_\sigma`$ with $`\mathrm{area}(C_P^\sigma)=|\Omega_\sigma|^2\sqrt d/2`$, $`\Omega_\sigma e_\sigma\in\Lambda_{C_P^\sigma}`$, the cluster property, and the Taylor identity.

**Step 2: the constant $`C`$ (independent of $`s`$).** By [integrality](grh_norm_a1_le_one.md) of $`a_1`$ with $`p=2`$ and $`\iota_2=j_\iota`$ for each ring isomorphism $`\iota\colon\mathbb C\to\overline{\mathbb Q}_2`$, the hypothesis of [algebraicity from a 2-adic bound](grh_is_algebraic_of_padic.md) holds with bound $`1`$, so $`a_1(C_P)`$ is algebraic: there is $`0\ne q\in\mathbb Q[X]`$ with $`q(a_1(C_P))=0`$. Let $`R`$ be the (finite) set of complex roots $`\rho`$ of $`q`$ for which some CM lattice $`D`$ for $`d`$ has $`a_1(D)=\rho`$, and for $`\rho\in R`$ let $`D_\rho`$ be the CM lattice chosen for the proposition "$`\exists D,\ a_1(D)=\rho`$".

By [Galois conjugates of CM lattices](grh_gal_conjugate.md), $`C_P^\sigma`$ is the CM lattice chosen for the proposition "$`\exists C',\ a_1(C')=\sigma(a_1(C_P))`$"; this proposition depends on $`\sigma`$ only through the value $`\sigma(a_1(C_P))`$, so the choice does too. Since $`\sigma`$ fixes $`\mathbb Q`$, $`q(\sigma(a_1(C_P)))=\sigma(q(a_1(C_P)))=0`$, and $`C_P^\sigma`$ witnesses the existence, so $`\rho_\sigma:=\sigma(a_1(C_P))\in R`$ and $`C_P^\sigma=D_{\rho_\sigma}`$.

Fix $`\rho\in R`$ and write $`D=D_\rho`$, with lattice $`\Lambda_D`$ of basis $`\omega_1,\omega_2`$, area $`A`$, Hermitian form $`H(u,v)=(\pi/A)\overline uv`$ and [multiplier](../definitions/grh_multiplier.md) $`\chi_D(\ell)=\varepsilon_L(\ell)\exp(2\pi iE_H(\ell,t_D))`$, $`t_D`$ the marked point of $`D`$. By [the theta monomial is a section](grh_monomial_section_mem.md) with $`(a,b,c)=(1,0,0)`$, $`\theta_D=M_{1,0,0}\in\Theta_D(1)`$, which by [definition](../definitions/grh_cm_lattice_sections.md) is the [theta space](../definitions/grh_theta_space.md) $`\Theta_{\Lambda_D}(H,\chi_D)`$. The pair $`(H,\chi_D)`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`\Lambda_D`$: $`\mathrm{Re}H(u,v)=(\pi/A)\mathrm{Re}(\overline uv)`$ is symmetric; the Riemann form is $`E_H(u,v)=\mathrm{Im}(\overline uv)/A`$, which is real, so $`|\chi_D(\ell)|=1`$; and for $`\ell=a\omega_1+b\omega_2`$, $`m=a'\omega_1+b'\omega_2`$ we have $`E_H(m,\ell)=\pm(a'b-ab')\in\mathbb Z`$ and $`\varepsilon_L(\ell)=(-1)^{a+b+ab}`$ (it is $`1`$ exactly when $`a,b`$ are even), so $`\varepsilon_L(\ell+m)=\varepsilon_L(\ell)\varepsilon_L(m)(-1)^{ab'+a'b}=\varepsilon_L(\ell)\varepsilon_L(m)\exp(\pi iE_H(m,\ell))`$, while $`\exp(2\pi iE_H(\cdot,t_D))`$ is additive-to-multiplicative; this is the semicharacter identity. $`\Lambda_D`$ is discrete and spans $`\mathbb C`$ over $`\mathbb R`$. The [theta shift](../definitions/grh_theta_shift.md) for $`B=H`$ is $`(\mathrm{sh}^H_yf)(z)=\exp(-(\pi/A)(\overline yz+|y|^2/2))f(z+y)=(\mathrm{sh}^{(1)}_yf)(z)`$. Hence [compactness of the theta-shift norms](grh_is_compact_range_norm_theta_shift.md) shows that $`\{|(\mathrm{sh}^{(1)}_y\theta_{D_\rho})(0)|:y\in\mathbb C\}`$ is compact, hence bounded. As $`R`$ is finite, choose $`M\ge0`$ bounding all these sets, and put $`C:=\lceil M\rceil+4\in\mathbb N`$. Then
```math
|(\mathrm{sh}^{(1)}_y\theta_{C_P^\sigma})(0)|\le M\le e^M\qquad(\sigma\in G,\ y\in\mathbb C).\qquad\text{(2.1)}
```

**Step 3: the map $`B`$.** For $`s\in\mathbb N`$ let $`\mathrm{inc}\colon\mathbb A_{K,f}\to\mathbb A_{E_s,f}`$ be the inclusion of finite adeles (componentwise $`K_v\to(E_s)_w`$ for $`w\mid v`$), a continuous ring homomorphism with $`\mathrm{inc}(\iota_f(a))=\iota_f(a)`$ for $`a\in K`$. Put $`B(\sigma)=\mathrm{inc}(\beta_\sigma)`$. Now fix $`s`$, $`n`$, $`\varepsilon`$ and a standard $`V`$; put $`N=N_1(s)\ge1`$, $`E=E_s`$, $`\Sigma=\mathrm{Inf}(E)`$ and $`f=|\Sigma|`$.

**Step 4: the frame vectors.** By [the tight frame of powers](grh_is_tight_frame_zeta_pow.md) of $`\zeta`$ with $`k=N`$, $`(\zeta^h)_{0\le h< N}`$ with multiplicity $`N`$ is a tight frame of length $`N^2`$. On $`I=\{(h,h'):0\le h,h'< N\}`$ put $`w_{(h,h')}=\zeta^h`$ and multiplicity $`1`$: condition 1 of a [tight frame](../definitions/grh_is_tight_frame.md) is unchanged and the sums in condition 2 are the same (each $`h`$ occurs $`N`$ times), so $`(w,1)`$ is a tight frame of length $`N^2`$. Take the exponent $`(1,0,0)`$ at every $`(j,k)\in I\times n`$; its weighted degree is $`1=m_j`$, and $`M_{1,0,0}=\theta`$. Apply [an integral finite theta vector from a tight frame](grh_exists_finite_part_of_is_tight_frame.md) twice:

(a) with lemma parameters $`M_{\rm lem}=N^2`$, $`N_{\rm lem}=N^2`$, $`\delta=N\in\mathcal O_K`$ (so $`\delta\overline\delta=N^2`$), the CM lattice $`C_P`$ and $`a=\Omega_0\in\Lambda_{C_P}`$; the area hypothesis $`\frac{|\Omega_0|^2}{N^2}N^2\frac{\sqrt d}2=\mathrm{area}(C_P)`$ is Step 1. Call the vector $`F`$;

(b) for each $`\sigma\in G`$, with $`M_{\rm lem}=N^2`$, $`N_{\rm lem}=(Ne_\sigma)^2`$, $`\delta=Ne_\sigma`$, the CM lattice $`C_P^\sigma`$ and $`a=\Omega_\sigma e_\sigma\in\Lambda_{C_P^\sigma}`$; the area hypothesis $`\frac{|\Omega_\sigma e_\sigma|^2}{(Ne_\sigma)^2}N^2\frac{\sqrt d}2=\mathrm{area}(C_P^\sigma)`$ is Step 1. Call the vector $`F'_\sigma`$.

Both lie in $`\mathcal W_f(V)`$. We record from (a): (i) $`|\iota_p(\theta_V(\varrho(u)F))|\le1`$ for all $`p,\iota_p,u`$ (by [adelic evaluation by the theta functional](grh_space_theta_u3f1.md), the evaluation realization $`\widetilde F(\lambda_f(u))`$ bounded in the frame lemma equals the theta coefficient $`\theta_V(\varrho(u)F)`$); (ii) a vacuum expansion $`(J,(u_h)_{h\in J},b_0)`$ of $`F`$ with $`J\ne\emptyset`$ and $`|J|=(N^2)^{2f|n|}=N^{4f|n|}`$.

**Step 5: translation points and linear forms.** The embeddings $`\Phi_\tau`$ ($`\tau\in\Sigma`$) are $`K`$-embeddings by [the place embeddings restrict to the inclusion](grh_phi_algebra_map.md) of $`K`$; they are pairwise distinct (they induce the distinct places $`\tau`$), and $`E\supseteq K`$ is totally complex, so $`f=[E:\mathbb Q]/2=[E:K]`$, the number of $`K`$-embeddings $`E\to\mathbb C`$. Hence $`\{\Phi_\tau\}`$ is the set of all $`K`$-embeddings and $`\sum_\tau\Phi_\tau(z)=\mathrm{Tr}_{E/K}(z)`$ for $`z\in E`$. Since $`\Phi_\tau(\zeta)`$ is a root of unity, $`\overline{\Phi_\tau(\zeta^h)}=\Phi_\tau(\zeta^{-h})`$. For $`\gamma\in E^n`$ and $`i=((h,h'),k)\in I\times n`$ put
```math
\lambda_i(\gamma)=-\tfrac1N\mathrm{Tr}_{E/K}(\gamma_k\zeta^{-h})\in K,
```
so $`\lambda_i(a\gamma)=a\lambda_i(\gamma)`$ for $`a\in K`$. In the frame lemma, $`y_i(\gamma)=-\frac a{\overline\delta}\sum_\tau\Phi_\tau(\gamma_k\zeta^{-h})`$, which equals $`\Omega_0\lambda_i(\gamma)`$ in case (a) and $`\frac{\Omega_\sigma e_\sigma}{Ne_\sigma}N\lambda_i(\gamma)=\Omega_\sigma\lambda_i(\gamma)`$ in case (b). With $`m_j=1`$, $`A_C`$ the area of the lattice used and $`f_i=M_{1,0,0}=\theta`$ for that lattice, the function $`G_i`$ of the lemma is the [twisted translate](../definitions/grh_twisted_translate.md) $`\mathrm{sh}^{(1)}_{y_i(\gamma)}\theta`$. Thus, with $`r=\sqrt{2\pi/\sqrt d}`$ the [area scale](../definitions/grh_area_scale.md), for all $`\gamma`$ and $`c\in\mathbb C`$:
```math
\theta_V(\varrho(c_f\gamma)F)=\prod_{i}(\mathrm{sh}^{(1)}_{\Omega_0\lambda_i(\gamma)}\theta_{C_P})(0),\qquad
T_{V,c}(\varrho(c_f\gamma)F)=\prod_i\mathrm{Tay}_0(\mathrm{sh}^{(1)}_{\Omega_0\lambda_i(\gamma)}\theta_{C_P})\Bigl[\tfrac{\Omega_0c}{Nr}\textstyle\sum_\tau\Phi_\tau(\zeta^{-h})Z_{\tau,k}\Bigr],
```
and the same for $`F'_\sigma`$ with $`(C_P,\Omega_0)`$ replaced by $`(C_P^\sigma,\Omega_\sigma)`$ (the scalar $`\frac a{\overline\delta r}c`$ is $`\frac{\Omega_\sigma c}{Nr}`$).

**Step 6: $`\theta_V(F)=1`$.** At $`\gamma=0`$: $`c_f(0)=0`$, $`\varrho(0)=\mathrm{id}`$ and all $`\lambda_i(0)=0`$, so $`\theta_V(F)=\prod_i\theta_{C_P}(0)`$. By the [definition](../definitions/grh_cm_lattice_theta.md) of $`\theta_{C_P}`$, $`\theta_{C_P}(0)=1`$ provided $`\sigma_L(t)\ne0`$; this holds because the [normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) vanishes exactly on $`\Lambda_{C_P}`$ and the marked point of $`C_P`$ is not in $`\Lambda_{C_P}`$. Hence $`\theta_V(F)=1`$ (also for $`n=\emptyset`$, an empty product).

**Step 7: the jet identity at rational points.** Fix $`\sigma`$, let $`\pi_\sigma`$ be the [place permutation](../definitions/grh_place_perm.md), let $`u_0`$ be the element chosen for $`C_P`$ by [the Chowla–Selberg normalization](grh_cm_lattice_chowla_selberg.md) (the $`u_0`$ of the [jet scale](../definitions/grh_jet_scale.md)), $`v_s`$ the [vacuum root](../definitions/grh_vacuum_root.md) and $`\varpi_s=v_s/u_0`$ the [period factor](../definitions/grh_period_factor.md), so $`\mathrm{per}_P(s)=\varpi_sr/\Omega_0`$. Since $`|\iota_p(u_0)|=1`$, $`u_0\ne0`$ and $`\sigma(u_0)\ne0`$. Put
```math
t=\sigma(\varpi_s)\,r/\Omega_\sigma .
```
*Claim:* for every $`\gamma\in E^n`$, $`(\varrho(c_f\gamma)F,\mathrm{per}_P(s))`$ and $`(\varrho(B(\sigma)c_f\gamma)F'_\sigma,t)`$ are jet conjugate under $`(\sigma,\pi_\sigma)`$.

(a) *Replacing $`B(\sigma)`$ by an element of $`K`$.* By [local constancy](grh_is_locally_constant_rho_fin_vec.md), $`u\mapsto\varrho(u)F'_\sigma`$ is constant on a neighbourhood $`W`$ of $`B(\sigma)c_f(\gamma)`$. The map $`b\mapsto\mathrm{inc}(b)c_f(\gamma)`$ is continuous $`\mathbb A_{K,f}\to\mathbb A_{E,f}^n`$ and sends $`\beta_\sigma`$ to $`B(\sigma)c_f(\gamma)`$, so the preimage of $`W`$ is a neighbourhood $`U`$ of $`\beta_\sigma`$. By the cluster property choose a finite $`S\subseteq K`$ containing all $`\lambda_i(\gamma)`$ with $`\iota_f(a_\sigma(S))\in U`$, and put $`a=a_\sigma(S)\in K`$. Since $`\mathrm{inc}(\iota_f(a))c_f(\gamma)=\alpha^{-1}\iota_f(a\gamma)=c_f(a\gamma)`$,
```math
\varrho(B(\sigma)c_f\gamma)F'_\sigma=\varrho(c_f(a\gamma))F'_\sigma .
```

(b) *Factors.* By Step 5, $`T_{V,t}(\varrho(c_f(a\gamma))F'_\sigma)=\prod_i\mathrm{Tay}_0(\mathrm{sh}^{(1)}_{\lambda_i(\gamma)\Omega_\sigma a}\theta_{C_P^\sigma})[L'_i]`$, using $`\lambda_i(a\gamma)=a\lambda_i(\gamma)`$, with $`L'_i=\frac{\sigma(\varpi_s)}N\sum_\tau\Phi_\tau(\zeta^{-h})Z_{\tau,k}`$ since $`\Omega_\sigma t/(Nr)=\sigma(\varpi_s)/N`$. On the other side $`T_{V,\mathrm{per}}(\varrho(c_f\gamma)F)=\prod_i\mathrm{Tay}_0(\mathrm{sh}^{(1)}_{\lambda_i(\gamma)\Omega_0}\theta_{C_P})[L_i]`$ with $`L_i=\frac{\varpi_s}N\sum_\tau\Phi_\tau(\zeta^{-h})Z_{\tau,k}`$, since $`\Omega_0\mathrm{per}_P(s)/(Nr)=\varpi_s/N`$. As $`\lambda_i(\gamma)\in S`$, Step 1 gives $`\sigma_*\mathrm{Tay}_0(\mathrm{sh}^{(1)}_{\lambda_i(\gamma)\Omega_0}\theta_{C_P})=\mathrm{Tay}_0(\mathrm{sh}^{(1)}_{\lambda_i(\gamma)\Omega_\sigma a}\theta_{C_P^\sigma})`$.

(c) *Linear forms.* The definition of $`\pi_\sigma`$ gives $`\sigma\circ\Phi_\tau=\Phi_{\pi_\sigma(\tau)}`$: with $`\iota=\Phi_1`$ and $`\Phi_v=\iota\circ\sigma_v`$ as in the definition, $`\sigma\circ\iota`$ is a $`K`$-embedding of the Galois extension $`E/K`$, so $`\sigma\circ\iota=\iota\circ g`$ for some $`g\in\mathrm{Gal}(E/K)`$; then $`a_\sigma=v_{\iota\circ g}`$ corresponds to $`g`$, so $`\sigma_{a_\sigma v}=g\sigma_v`$ and $`\Phi_{\pi_\sigma(v)}=\iota\circ g\circ\sigma_v=\sigma\circ\Phi_v`$. Hence $`\sigma_*L_i=\frac{\sigma(\varpi_s)}N\sum_\tau\Phi_{\pi_\sigma(\tau)}(\zeta^{-h})Z_{\tau,k}`$, and the renaming $`\mathrm{ren}_*\colon Z_{p,k}\mapsto Z_{\pi_\sigma^{-1}(p),k}`$ gives $`\mathrm{ren}_*L'_i=\frac{\sigma(\varpi_s)}N\sum_p\Phi_p(\zeta^{-h})Z_{\pi_\sigma^{-1}(p),k}=\sigma_*L_i`$ (substitute $`p=\pi_\sigma(\tau)`$). The forms have no constant term, so each coefficient of a substituted series or of a finite product of such is a finite polynomial expression in the coefficients; therefore $`\sigma_*`$ and the ring homomorphism $`\mathrm{ren}_*`$ commute with substitution and products. Thus
```math
\sigma_*T_{V,\mathrm{per}}(\varrho(c_f\gamma)F)=\prod_i\bigl(\sigma_*\mathrm{Tay}_0(\cdots)\bigr)[\sigma_*L_i]=\prod_i\mathrm{Tay}_0(\mathrm{sh}^{(1)}_{\lambda_i(\gamma)\Omega_\sigma a}\theta_{C_P^\sigma})[\mathrm{ren}_*L'_i]=\mathrm{ren}_*T_{V,t}(\varrho(c_f(a\gamma))F'_\sigma),
```
which with (a) is the claim, by the [definition of jet conjugacy](../definitions/grh_is_jet_conjugate.md).

**Step 8: the jet identity for all $`x`$.** Let $`x\in\mathbb A_{E,f}^n`$. By local constancy applied to $`F`$ and to $`F'_\sigma`$ (composed with the continuous map $`x\mapsto B(\sigma)x`$), there is a neighbourhood $`W`$ of $`x`$ on which both $`\varrho(x')F`$ and $`\varrho(B(\sigma)x')F'_\sigma`$ are constant. By [strong approximation](../library/cassels_global_fields/assets/lib_strong_approximation.md) with $`w_0`$ an infinite place, $`E`$ is dense in $`\mathbb A_{E,f}`$; multiplication by $`\alpha^{-1}`$ is a homeomorphism, so $`c_f(E^n)`$ is dense in $`\mathbb A_{E,f}^n`$. Choose $`\gamma`$ with $`c_f(\gamma)\in W`$; jet conjugacy depends only on the two vectors and scalars, so Step 7 at $`\gamma`$ gives it at $`x`$. Take $`F'=F'_\sigma`$.

**Step 9: $`|t|^2=\Omega_{\mathrm{arch}}(P,s)^{-1}`$.** By the Chowla–Selberg normalization and Step 1, $`|\Omega_\sigma|^2\frac{\sqrt d}2|\sigma(u_0)|^2=\frac{2\pi^2e^\kappa}{\sqrt d}`$ with $`\kappa=C_{\mathrm{CS}}(d)`$, i.e. $`|\Omega_\sigma|^2|\sigma(u_0)|^2=4\pi^2e^\kappa/d`$. By [the Galois conjugates of the vacuum root](grh_gap_norm_gal_vacuum_root.md), $`|\sigma(v_s)|^2=\mathrm{rd}(E)/\sqrt d`$. Since $`\sigma(\varpi_s)=\sigma(v_s)/\sigma(u_0)`$ and $`r^2=2\pi/\sqrt d`$,
```math
|t|^2=\frac{(\mathrm{rd}(E)/\sqrt d)(2\pi/\sqrt d)}{4\pi^2e^\kappa/d}=\frac{\mathrm{rd}(E)}{2\pi e^\kappa}=\Omega_{\mathrm{arch}}(P,s)^{-1}
```
by the [definition](../definitions/grh_big_omega.md) of $`\Omega_{\mathrm{arch}}`$.

**Step 10: conjugates of theta coefficients of $`F`$.** Let $`u\in\mathbb A_{E,f}^n`$ and $`\sigma\in G`$, and set $`g=\varrho(u)F`$, $`g'=\varrho(B(\sigma)u)F'_\sigma`$; both lie in $`\mathcal W_f(V)`$ by [stability of the finite part](grh_rho_fin_vec_mem_finite_part.md). Comparing constant coefficients in Step 8 (renaming does not change the constant coefficient) and using Step 0(b) gives $`\sigma(\theta_V(\varrho(u)F))=\sigma(\theta_V(g))=\theta_V(g')`$. By [rational approximation](grh_exists_finite_image_approx.md) there is $`\gamma'\in E^n`$ with $`g'=\varrho(c_f\gamma')F'_\sigma`$, so by Step 5 and (2.1), as $`|I\times n|=N^2|n|`$,

```math
|\sigma(\theta_V(\varrho(u)F))|=|\theta_V(g')|=\prod_i|(\mathrm{sh}^{(1)}_{\Omega_\sigma\lambda_i(\gamma')}\theta_{C_P^\sigma})(0)|\le e^{MN^2|n|}.\qquad\text{(10.1)}
```

**Step 11: the constant $`c`$.** By [the vacuum matrix coefficient](grh_data_inner_rho_of_vac_elem.md) at $`y=0`$, $`\langle v_0,v_0\rangle=\varphi^\circ_{\mathbb A}(0)=1`$. Apply the vacuum expansion with $`\ell=\theta_V`$ and use $`\theta_V(F)=1`$: $`\sum_hb_0\theta_V(\varrho(u_h)v_0)\varrho(-u_h)F=|J|v_0`$. Pairing with $`\langle v_0,\cdot\rangle`$ (linear in the second variable) gives $`\sum_hb_0\theta_V(\varrho(u_h)v_0)\langle v_0,\varrho(-u_h)F\rangle=|J|\ne0`$. Hence $`b_0\ne0`$ and there is $`h_0`$ with $`\langle v_0,\varrho(-u_{h_0})F\rangle\ne0`$. Apply the expansion again with the linear form $`\ell(w)=\langle v_0,\varrho(-u_{h_0})w\rangle`$ and divide by $`b_0`$:
```math
\sum_{h\in J}d_h\,\varrho(-u_h)F=c\,v_0,\qquad d_h=\langle v_0,\varrho(-u_{h_0})\varrho(u_h)v_0\rangle,\qquad c=\frac{|J|}{b_0}\langle v_0,\varrho(-u_{h_0})F\rangle\ne0.\qquad\text{(11.1)}
```
By Step 0(a) and the vacuum matrix coefficient, $`d_h=\psi_0(\cdot)\,\varphi^\circ_{\mathbb A}(\lambda_f(u_h-u_{h_0}))`$. At a vector with zero archimedean part, the Gaussian factor of the [vacuum function](../definitions/grh_vacuum_fn.md) is $`1`$, and the finite factor is $`0`$ or $`\psi_f\bigl(\frac{c_0j}2\sum_i\overline{\alpha y_i}\alpha y_i\bigr)=\psi_0\bigl(\frac{c_0}2\sum_i\overline{y_i}y_i\bigr)`$ with $`y=u_h-u_{h_0}`$. So $`|\phi(d_h)|\in\{0,1\}`$ for $`\phi\in G`$ and for $`\phi=\iota_p`$, by Step 0(a).

**Step 12: part 1.** Apply $`\varrho(x)`$ and then $`\theta_V`$ to (11.1). By linearity of $`\varrho(x)`$ and $`\theta_V`$ together with Step 0(a),

```math
c\,\theta_V(\varrho(x)v_0)=\theta_V(\varrho(x)\,cv_0)=\sum_{h\in J}d_h\,\psi_0(z_h)\,\theta_V(\varrho(x-u_h)F)
```

for some $`z_h\in\mathbb A_{E,f}`$. For a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, the ultrametric inequality, Step 4(i), and the bounds on the character factors give $`|\iota_p(c\,\theta_V(\varrho(x)v_0))|\le1`$. For $`\sigma\in G`$, the triangle inequality and (10.1) give $`|\sigma(c\,\theta_V(\varrho(x)v_0))|\le|J|e^{MN^2|n|}`$. By [the number of infinite places](grh_card_infinite_place_e.md), $`f=t_s\varphi(N_0)\le t_sN_0=N`$, and $`0\le\log N\le N`$, so $`|J|=N^{4f|n|}=e^{4f|n|\log N}\le e^{4N^2|n|}`$. Therefore

```math
|\sigma(c\,\theta_V(\varrho(x)v_0))|\le e^{(M+4)N^2|n|}\le\exp\bigl(CN_1^2\bigr)^{|n|}.
```

**Step 13: the span.** By (11.1), $`v_0\in\mathcal U:=\mathrm{span}_{\mathbb C}\{\varrho(x)F:x\in\mathbb A_{E,f}^n\}`$. For $`y\in\mathbb A_{E,f}^n`$ the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) is $`\varrho_f(y)=\mathrm{sc}(y)\varrho(y)`$, and by Step 0(a) each $`\varrho(y)\varrho(-u_h)F`$ is a scalar multiple of $`\varrho(y-u_h)F`$. Hence $`\varrho_f(y)v_0\in\mathcal U`$ for every $`y`$, and since $`\mathcal U`$ is a subspace, $`\mathcal W_f(V)\subseteq\mathcal U`$.

**Conclusion.** $`C`$ (Step 2) depends only on $`P`$, and $`B`$ (Step 3) only on $`P`$ and $`s`$, both fixed before $`n,\varepsilon,V`$. Part 1 holds with $`c`$ from Step 11 by Step 12. Part 2 holds with $`F`$ from Step 4, $`\theta_V(F)=1`$ (Step 6), the span inclusion (Step 13), and for each $`\sigma`$ the scalar $`t`$ (Steps 7, 9) and $`F'=F'_\sigma`$ (Steps 4, 8). For $`n=\emptyset`$ all products are empty and $`|J|=1`$; nothing changes. $`\blacksquare`$

## Formalization

```lean
lemma exists_isJetConjugate_generator P : ∃ C : ℕ, ∀ s, ∃ B : _ → 𝔸f (P.E s), ∀ {n} [Fintype n] {ε}
  (V : Space _ n ε) [V.IsStd], (∃ c ≠ 0, (∀ p [Fact p.Prime] [PadicPlace p] x, ‖ιₚ (c * V.vacElem
  (finVec x))‖ ≤ 1) ∧ ∀ (σ : Gal(ℂ/K P)) x, ‖σ (c * V.vacElem (finVec x))‖ ≤ rexp (C * P.N₁ s ^ 2) ^
  card n) ∧ ∃ F ∈ V.finitePart, V.θ F = 1 ∧ V.finitePart ≤ span ℂ (.range fun x ↦ V.ϱ (finVec x)
  F) ∧ ∀ σ : Gal(ℂ/K P), ∃ t, ∃ F' ∈ V.finitePart, ‖t‖ ^ 2 = (P.bigOmega s)⁻¹ ∧ ∀ x, IsJetConjugate
  σ (placePerm s σ) (P.jetScale s) t (V.ϱ (finVec x) F) (V.ϱ (finVec (B σ • x)) F') :=
```
