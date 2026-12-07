---
type: lemma
title: "Action of a Levi element on the zero term"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_zero_term_omega_eq_smul, grh_gap_exists_is_adapted_and_frame_eq, grh_gap_mixed_term_omega_vac_elem, grh_gap_tsum_enorm_mixed_term_le, grh_integral_form_eq_mul_model_inner, grh_data_inner_rho, grh_data_inner_omega, grh_data_inner_vac_elem_vac_elem, grh_gap_data_inner_omega_of_vac_elem, grh_space_omega_u3f1, grh_weil_multiplier_from_blocks, grh_gl_multiplier_star_inv_mul, grh_is_ortho_integral_hyp_space, grh_data_ext, grh_apply_vec_at_point_add, lib_adele_fundamental_domain_volume, lib_module_gln_adeles]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_splitting_levi, grh_splitting_zero_term, grh_space_omega, grh_chi_adelic, grh_g_mat, grh_g_of_mat, grh_k_adelic, grh_i_adelic, grh_std_form_2, grh_to_adele_2, grh_adelic_heis, grh_std_add_char, grh_heis_rep, grh_raw_theta, grh_data_inner, grh_vac_elem, grh_vacuum_fn, grh_weil_multiplier, grh_fin_multiplier, grh_gl_multiplier, grh_saturating_elem, grh_chi_fin, grh_frame_at, grh_is_ortho_integral, grh_hyp_space, grh_hyp_signs]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.zeroTerm_omega_levi"
  module: "Lib.Weil.MixedModel.ZeroTermLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTermLaw.lean"
  lines: "70-95"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$, with [Levi homomorphism](../definitions/grh_splitting_levi.md) $`m_D\colon\mathrm{GL}_p(\mathbb A_E)\times G(E,s_0)\to G(E,s)`$, where $`G(E,s)`$, $`G(E,s_0)`$ are the [adelic unitary groups](../definitions/grh_g.md).

Let $`a\in\mathrm{GL}_p(\mathbb A_E)`$ and $`g_0\in G(E,s_0)`$, and regard $`\det a`$ as an idele. Then for every $`f\in\mathcal S(V)`$,

```math
Z_D\bigl(\omega_V(m_D(a,g_0))f\bigr)=\chi_{\mathbb A}(\det a)^{-1}\,\omega_{V_0}(g_0)\,Z_D(f),
```

where $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md), $`\omega_V`$ and $`\omega_{V_0}`$ are the [adelic Weil representations](../definitions/grh_space_omega.md), and $`\chi_{\mathbb A}`$ is the [normalized adelic splitting character](../definitions/grh_chi_adelic.md).

## Proof

**Notation.** Let $`X\in\mathrm{GL}_n(\mathbb A_E)`$ and $`X_0\in\mathrm{GL}_{n_0}(\mathbb A_E)`$ be the adelic points of $`V`$ and $`V_0`$, and let $`J,J_0`$ be their Gram matrices, so $`X^*J_{\mathbb A}X=J_{s,\mathbb A}`$ and $`X_0^*J_{0,\mathbb A}X_0=J_{s_0,\mathbb A}`$. Here $`M_{\mathbb A}`$ is the entrywise image under the [diagonal embedding](../definitions/grh_to_adele_2.md), and $`*`$ is the conjugate transpose (written $`H`$ in the definition of the Levi homomorphism). Since conjugation on $`E`$ corresponds to the involution of $`\mathbb A_E`$, we have $`(M^*)_{\mathbb A}=(M_{\mathbb A})^*`$. Let $`k,\ell,\iota`$ be the matrices of $`D`$, with $`k^*Jk=\ell^*J\ell=0`$, $`\ell^*Jk=I_p`$, $`\iota^*J\iota=J_0`$, $`\iota^*Jk=\iota^*J\ell=0`$. Put $`\tilde k=X^{-1}k_{\mathbb A}`$ (the [adelic isotropic frame](../definitions/grh_k_adelic.md)), $`\tilde\iota=X^{-1}\iota_{\mathbb A}X_0`$ (the [adelic embedding](../definitions/grh_i_adelic.md)) and $`\tilde\ell=X^{-1}\ell_{\mathbb A}`$. Write $`J_s=J_{s,\mathbb A}`$ and $`J_{s_0}=J_{s_0,\mathbb A}`$ for the [standard forms](../definitions/grh_std_form_2.md). They are Hermitian with $`J_s^2=1`$ and $`J_{s_0}^2=1`$, since their entries are $`\pm1`$ at the infinite places and $`1`$ at the finite places. Put

```math
C_k=\tilde\ell^*J_s,\qquad C_i=J_{s_0}\tilde\iota^*J_s,\qquad C_\ell=\tilde k^*J_s .
```

For an element $`h`$ of an adelic unitary group we write $`h`$ also for its [adelic matrix](../definitions/grh_g_mat.md). The matrix map is an injective group homomorphism onto the unitary group of the standard form ([element with a given matrix](../definitions/grh_g_of_mat.md)), so the matrix of $`hh'`$ is the product of the matrices and the matrix of $`h^{-1}`$ is the inverse matrix.

Let $`\beta`$, $`\beta_0`$ be the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md) on $`\mathbb A_E^n`$, $`\mathbb A_E^{n_0}`$, so $`\beta(u,v)=\psi_E\bigl((j/2)\,v^*J_su\bigr)`$, with $`\psi_E`$ the [standard additive character](../definitions/grh_std_add_char.md). Write $`\varrho=\varrho_V`$, $`\varrho_0=\varrho_{V_0}`$ for the [Heisenberg representations](../definitions/grh_heis_rep.md), $`\omega=\omega_V`$, $`\omega_0=\omega_{V_0}`$, and $`\langle\cdot,\cdot\rangle`$, $`\langle\cdot,\cdot\rangle_0`$ for the [pairings](../definitions/grh_data_inner.md) of $`\mathcal S(V)`$, $`\mathcal S(V_0)`$ (conjugate-linear in the first variable). Let $`\varphi^\circ_V`$, $`\varphi^\circ_{V_0}`$ be the [vacuum elements](../definitions/grh_vac_elem.md), and let $`\varphi^\circ_{\mathbb A}`$ be the [vacuum function](../definitions/grh_vacuum_fn.md) on $`\mathbb A_E^p`$ (all signs $`1`$). For a model vector $`f`$ and an adelic vector $`z`$, $`f(z)=\theta^{\mathrm{raw}}(\varrho(z)f)`$ is evaluation through the [raw theta functional](../definitions/grh_raw_theta.md), as in the definition of the [zero term](../definitions/grh_splitting_zero_term.md). Write $`\Delta_{\mathbb A}`$ for the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md), $`\Delta_{\mathrm{GL}}`$ for the [multiplier of an invertible finite adelic matrix](../definitions/grh_gl_multiplier.md), and $`\chi_f`$ for the [character of the finite ideles](../definitions/grh_chi_fin.md), $`\chi_f(y)=\chi_{\mathbb A}(\tilde y)`$, where $`\tilde y`$ is $`y`$ extended by $`1`$ at the infinite places. Thus $`\Delta_{\mathrm{GL}}(b)=\chi_f(\det u_b)`$ with $`u_b`$ the [chosen saturating matrix](../definitions/grh_saturating_elem.md), and the finite factor of $`\Delta_{\mathbb A}(h)`$ is $`\Delta_{\mathrm{GL}}`$ of the finite matrix of $`h`$ (the [finite multiplier](../definitions/grh_fin_multiplier.md)). Write $`|\cdot|_{\mathbb A}`$ for the idele norm of the definition of $`\chi_{\mathbb A}`$. Since $`E`$ is a CM field, all its infinite places are complex, and the factors $`|y_\tau|^2`$ and $`\|y_w\|_w`$ are the normalized absolute values of the completions. So $`|\cdot|_{\mathbb A}`$ is the standard idele norm $`\prod_v|\cdot|_v`$.

Put $`g=m_D(a,g_0)`$. Fix a Haar measure $`\lambda`$ on $`\mathbb A_E^p`$. For $`x\in\mathbb A_E^p`$ let $`Z_D(x)=Z_D\circ\varrho(\tilde\ell x)\colon\mathcal S(V)\to\mathcal S(V_0)`$ be the mixed-model term. It is bounded, with $`\|Z_D(x)\|\le\|Z_D\|`$, because $`\varrho(\tilde\ell x)`$ preserves norms.

**Claim 1 (Gram relations).** We have

```math
\tilde k^*J_s\tilde k=0,\quad \tilde\ell^*J_s\tilde\ell=0,\quad \tilde\ell^*J_s\tilde k=I_p=\tilde k^*J_s\tilde\ell,\quad \tilde\iota^*J_s\tilde\iota=J_{s_0},
```

and all of $`\tilde\iota^*J_s\tilde k`$, $`\tilde\iota^*J_s\tilde\ell`$, $`\tilde k^*J_s\tilde\iota`$, $`\tilde\ell^*J_s\tilde\iota`$ vanish.

*Proof.* From $`X^*J_{\mathbb A}X=J_s`$ we get $`(X^{-1})^*J_sX^{-1}=J_{\mathbb A}`$. Hence $`\tilde\ell^*J_s\tilde k=\ell_{\mathbb A}^*(X^{-1})^*J_sX^{-1}k_{\mathbb A}=(\ell^*Jk)_{\mathbb A}=I_p`$. In the same way $`\tilde k^*J_s\tilde k=(k^*Jk)_{\mathbb A}=0`$ and $`\tilde\ell^*J_s\tilde\ell=0`$. Next, $`\tilde\iota^*J_s\tilde\iota=X_0^*(\iota^*J\iota)_{\mathbb A}X_0=X_0^*J_{0,\mathbb A}X_0=J_{s_0}`$, while $`\tilde\iota^*J_s\tilde k=X_0^*(\iota^*Jk)_{\mathbb A}=0`$ and $`\tilde\iota^*J_s\tilde\ell=X_0^*(\iota^*J\ell)_{\mathbb A}=0`$. The remaining relations are conjugate transposes of these, because $`J_s^*=J_s`$. $`\square`$

**Claim 2 (the Levi element on the frames).** We have

```math
g\tilde k=\tilde ka,\qquad g\tilde\iota=\tilde\iota g_0,\qquad g\tilde\ell=\tilde\ell(a^{-1})^*,\qquad C_ig\tilde\iota=g_0,\qquad g^{-1}\tilde\ell=\tilde\ell a^* .
```

*Proof.* By the [definition of the Levi homomorphism](../definitions/grh_splitting_levi.md), the matrix of $`g`$ is $`M=\tilde kaC_k+\tilde\iota g_0C_i+\tilde\ell(a^{-1})^*C_\ell`$. Claim 1 gives the nine products
$`C_k\tilde k=I`$, $`C_k\tilde\iota=0`$, $`C_k\tilde\ell=0`$; $`C_i\tilde k=0`$, $`C_i\tilde\iota=J_{s_0}^2=I`$, $`C_i\tilde\ell=0`$; $`C_\ell\tilde k=0`$, $`C_\ell\tilde\iota=0`$, $`C_\ell\tilde\ell=I`$.
Hence $`M\tilde k=\tilde ka`$, $`M\tilde\iota=\tilde\iota g_0`$ and $`M\tilde\ell=\tilde\ell(a^{-1})^*`$. Then $`C_ig\tilde\iota=C_i\tilde\iota g_0=g_0`$. Finally, $`(a^{-1})^*a^*=(aa^{-1})^*=I`$, so $`g\tilde\ell a^*=\tilde\ell`$, that is, $`\tilde\ell a^*=g^{-1}\tilde\ell`$. $`\square`$

**Claim 3 (Heisenberg identities).** For adelic vectors $`u,v,z`$ of $`V`$ and $`f\in\mathcal S(V)`$, and likewise for $`V_0`$:
(i) $`|\beta(u,v)|=1`$ and $`\varrho(u)\varrho(v)=\beta(u,v)\varrho(u+v)`$; each $`\varrho(u)`$ preserves norms, and $`(u,f)\mapsto\varrho(u)f`$ is jointly continuous;
(ii) $`(\varrho(u)f)(z)=\beta(z,u)\,f(z+u)`$;
(iii) $`\beta(u,v)=1`$ whenever $`v^*J_su=0`$.

*Proof.* (i) $`\psi_E`$ takes values in the unit circle, and the rest is stated in the definition of the Heisenberg representation. (ii) $`(\varrho(u)f)(z)=\theta^{\mathrm{raw}}(\varrho(z)\varrho(u)f)=\beta(z,u)\,\theta^{\mathrm{raw}}(\varrho(z+u)f)=\beta(z,u)f(z+u)`$, by (i) and linearity of $`\theta^{\mathrm{raw}}`$. (iii) $`\beta(u,v)=\psi_E(0)=1`$. $`\square`$

**Claim 4 (the zero term along $`\tilde\iota`$ and $`\tilde k`$).** For $`f\in\mathcal S(V)`$, $`w\in\mathbb A_E^{n_0}`$ and $`b\in\mathbb A_E^p`$: (a) $`Z_D(\varrho(\tilde\iota w)f)=\varrho_0(w)\,Z_Df`$; (b) $`Z_D(\varrho(\tilde kb)f)=Z_Df`$.

*Proof.* (This is Claim 4 of the proof of [the scalar intertwining lemma](grh_gap_exists_zero_term_omega_eq_smul.md), repeated here.) Let $`Q=\mathbb A_E^p/E^p`$, with Haar probability measure $`\mu_Q`$ and representatives $`r(q)`$ as in the definition of the zero term. Fix $`y\in\mathbb A_E^{n_0}`$. By [extensionality by theta evaluation](grh_data_ext.md) for $`V_0`$, it suffices to compare evaluations at $`y`$.

(a) For $`u\in\mathbb A_E^p`$, Claim 3(ii) gives $`(\varrho(\tilde\iota w)f)(\tilde\iota y+\tilde ku)=\beta(\tilde\iota y+\tilde ku,\tilde\iota w)\,f(\tilde\iota(y+w)+\tilde ku)`$. By Claim 1, $`(\tilde\iota w)^*J_s(\tilde\iota y+\tilde ku)=w^*J_{s_0}y`$, so the factor equals $`\beta_0(y,w)`$, which does not depend on $`u`$ and has modulus $`1`$. So integrability of the two integrands is equivalent and the factor comes out of the integral, also under the zero convention. Hence

```math
(Z_D\varrho(\tilde\iota w)f)(y)=\beta_0(y,w)\int_Qf\bigl(\tilde\iota(y+w)+\tilde kr(q)\bigr)\,d\mu_Q(q)=\beta_0(y,w)\,(Z_Df)(y+w)=(\varrho_0(w)Z_Df)(y),
```

the last step by Claim 3(ii) for $`V_0`$.

(b) Put $`F(u)=f(\tilde\iota y+\tilde ku)`$ for $`u\in\mathbb A_E^p`$. By Claim 3(ii), $`(\varrho(\tilde kb)f)(\tilde\iota y+\tilde ku)=\beta(\tilde\iota y+\tilde ku,\tilde kb)F(u+b)`$, and the factor is $`1`$ by Claim 3(iii), because $`(\tilde kb)^*J_s(\tilde\iota y+\tilde ku)=0`$ by Claim 1. So $`(Z_D\varrho(\tilde kb)f)(y)=\int_QF(r(q)+b)\,d\mu_Q(q)`$, and it remains to show that this equals $`\int_QF(r(q))\,d\mu_Q(q)=(Z_Df)(y)`$. The function $`F`$ is $`E^p`$-periodic: for $`\gamma\in E^p`$ put $`a_\gamma=\tilde k\gamma_{\mathbb A}=X^{-1}(k\gamma)_{\mathbb A}`$ with $`k\gamma\in E^n`$. By [periodicity of evaluations](grh_apply_vec_at_point_add.md), $`\beta(a_\gamma,x)f(a_\gamma+x)=f(x)`$ for every $`x`$. For $`x=\tilde\iota y+\tilde ku`$ we have $`\beta(a_\gamma,x)=1`$ by Claim 3(iii), since $`x^*J_s\tilde k\gamma_{\mathbb A}=0`$ by Claim 1. Hence $`F(\gamma_{\mathbb A}+u)=F(u)`$. For each $`q`$, the vectors $`r(q)+b`$ and $`r(q+[b])`$ lie in the same coset of $`E^p`$, so $`F(r(q)+b)=F(r(q+[b]))`$. Translation by $`[b]`$ is a homeomorphism of the compact group $`Q`$ preserving $`\mu_Q`$. So $`\int_QF(r(q+[b]))\,d\mu_Q=\int_QF(r(q))\,d\mu_Q`$, and either both integrands are integrable or neither is, so the identity holds under the zero convention too. $`\square`$

**Claim 5 (adapted element and block form).** There are $`k\in G(E,s)`$ and $`g_1\in G(E,s_p^\pm)`$ with the following properties, where $`s_p^\pm`$ are the [hyperbolic signs](../definitions/grh_hyp_signs.md):
(a) $`k`$ is adapted to $`1`$, that is, the [frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(k,1)`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md);
(b) $`F=[\tilde\ell\mid\tilde k\mid\tilde\iota]`$, with columns indexed by $`(p\sqcup p)\sqcup n_0`$, is invertible; hence every $`y\in\mathbb A_E^n`$ can be written $`y=\tilde\ell a'+\tilde kb'+\tilde\iota w`$ with $`a',b'\in\mathbb A_E^p`$, $`w\in\mathbb A_E^{n_0}`$;
(c) the matrix of $`g_1`$ is $`m_1=x_{\mathbb H}^{-1}\mathrm{diag}((a^{-1})^*,a)\,x_{\mathbb H}`$, where $`x_{\mathbb H}`$ is the adelic point of the [hyperbolic space](../definitions/grh_hyp_space.md) $`\mathbb H_p`$;
(d) with $`h=k^{-1}gk`$, we have $`\Delta_{\mathbb A}(h)=\Delta_{\mathbb A}(g_1)\Delta_{\mathbb A}(g_0)`$.

*Proof.* By [the existence of adapted elements](grh_gap_exists_is_adapted_and_frame_eq.md) with $`t=1`$ there are $`k\in G(E,s)`$ adapted to $`1`$ and a bijection $`e\colon(p\sqcup p)\sqcup n_0\to n`$ with $`s\circ e=s_p^\pm\sqcup s_0`$ and $`\mathrm{fr}_D(1,1)\hat X=K`$. Here $`\hat X=\mathrm{diag}(x_{\mathbb H},I_{n_0})`$ and $`K_{i\kappa}=k_{i,e(\kappa)}`$. Since the matrix of $`1`$ is $`I`$ and $`(1^{-1})^*=I`$, $`\mathrm{fr}_D(1,1)=F`$. Let $`P`$ be the permutation matrix $`P_{j\kappa}=[j=e(\kappa)]`$. Then $`K=kP`$, and $`P`$ is invertible with $`P^{-1}=P^{\mathsf T}`$. So $`F=kP\hat X^{-1}`$ is invertible, which gives (b) with $`(a',b',w)=F^{-1}y`$.

For (c): let $`J_{\mathbb H}=\begin{pmatrix}0&I\\I&0\end{pmatrix}`$ be the Gram matrix of $`\mathbb H_p`$ and $`J_\pm`$ the standard form of $`s_p^\pm`$, so $`x_{\mathbb H}^*J_{\mathbb H,\mathbb A}x_{\mathbb H}=J_\pm`$, that is, $`(x_{\mathbb H}^{-1})^*J_\pm x_{\mathbb H}^{-1}=J_{\mathbb H,\mathbb A}`$. With $`\Lambda=\mathrm{diag}((a^{-1})^*,a)`$ we have $`\Lambda^*J_{\mathbb H,\mathbb A}\Lambda=\begin{pmatrix}0&a^{-1}a\\a^*(a^{-1})^*&0\end{pmatrix}=J_{\mathbb H,\mathbb A}`$. Hence $`m_1^*J_\pm m_1=x_{\mathbb H}^*\Lambda^*J_{\mathbb H,\mathbb A}\Lambda x_{\mathbb H}=J_\pm`$, and $`m_1`$ is the matrix of an element $`g_1\in G(E,s_p^\pm)`$.

For (d): by Claim 2, $`gF=[\tilde\ell(a^{-1})^*\mid\tilde ka\mid\tilde\iota g_0]=F\mathrm{diag}((a^{-1})^*,a,g_0)`$. Therefore

```math
P^{\mathsf T}hP=P^{-1}k^{-1}gkP=K^{-1}gK=\hat X^{-1}F^{-1}gF\hat X=\hat X^{-1}\mathrm{diag}(\Lambda,g_0)\hat X=\mathrm{diag}(m_1,g_0).
```

Since $`(P^{\mathsf T}hP)_{\alpha\beta}=h_{e(\alpha),e(\beta)}`$, the matrix of $`h`$ reindexed along $`e`$ is $`\mathrm{diag}(m_1,g_0)`$, and $`s\circ e=s_p^\pm\sqcup s_0`$. So [multiplicativity of the Weil multiplier on blocks](grh_weil_multiplier_from_blocks.md), with $`n_1=p\sqcup p`$, $`s_1=s_p^\pm`$, $`n_2=n_0`$, $`s_2=s_0`$, gives (d). $`\square`$

**Claim 6 (translation law of the mixed terms).** Let $`y\in\mathbb A_E^n`$ and write $`y=\tilde\ell a'+\tilde kb'+\tilde\iota w`$ as in Claim 5(b). For every $`x\in\mathbb A_E^p`$ there is $`\zeta\in\mathbb C`$ with $`|\zeta|=1`$, depending only on $`x`$ and $`y`$, such that $`Z_D(x)(\varrho(y)f)=\zeta\,\varrho_0(w)\,Z_D(x+a')f`$ for every $`f`$. Consequently

```math
\bigl\langle Z_D(x)\varrho(y)f,\,Z_D(x)\varrho(y)f'\bigr\rangle_0=\bigl\langle Z_D(x+a')f,\,Z_D(x+a')f'\bigr\rangle_0 .
```

*Proof.* Put $`z=\tilde\iota w+\tilde\ell(x+a')`$, so $`\tilde\ell x+y=\tilde kb'+z`$. By Claim 3(i), applied three times,
$`\varrho(\tilde\ell x)\varrho(y)=\beta(\tilde\ell x,y)\varrho(\tilde kb'+z)`$, $`\varrho(\tilde kb')\varrho(z)=\beta(\tilde kb',z)\varrho(\tilde kb'+z)`$ and $`\varrho(\tilde\iota w)\varrho(\tilde\ell(x+a'))=\beta(\tilde\iota w,\tilde\ell(x+a'))\varrho(z)`$. Hence $`\varrho(\tilde\ell x)\varrho(y)f=\zeta\,\varrho(\tilde kb')\varrho(\tilde\iota w)\varrho(\tilde\ell(x+a'))f`$ with $`\zeta=\beta(\tilde\ell x,y)\beta(\tilde kb',z)^{-1}\beta(\tilde\iota w,\tilde\ell(x+a'))^{-1}`$, of modulus $`1`$. Apply $`Z_D`$ and Claim 4(b), then Claim 4(a): $`Z_D(x)\varrho(y)f=\zeta\,\varrho_0(w)Z_D(\varrho(\tilde\ell(x+a'))f)=\zeta\,\varrho_0(w)Z_D(x+a')f`$. The displayed identity follows from $`|\zeta|^2=1`$ and [invariance of the pairing under Heisenberg operators](grh_data_inner_rho.md) for $`V_0`$. $`\square`$

**Claim 7 (continuity and integrability of mixed terms).** For $`f\in\mathcal S(V)`$ the map $`x\mapsto Z_D(x)f`$ is continuous from $`\mathbb A_E^p`$ to $`\mathcal S(V_0)`$, and $`\int_{\mathbb A_E^p}\|Z_D(x)f\|\,d\lambda(x)<\infty`$.

*Proof.* Continuity follows from Claim 3(i) and the continuity of $`x\mapsto\tilde\ell x`$ and of $`Z_D`$. By [the fundamental domain theorem](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md) there is a Borel set $`D_E=D_\infty\times\prod_{\mathfrak p}\mathcal O_{\mathfrak p}\subseteq\mathbb A_E`$, with $`D_\infty`$ a bounded fundamental parallelotope, such that every adele is uniquely $`\xi_{\mathbb A}+y`$ with $`\xi\in E`$ and $`y\in D_E`$. Coordinatewise, $`\mathbb A_E^p`$ is the disjoint union of the translates $`\xi_{\mathbb A}+D_E^p`$ over the countable set $`\xi\in E^p`$. Since $`D_E^p`$ is relatively compact, $`\lambda(D_E^p)<\infty`$. By translation invariance of $`\lambda`$ and monotone convergence,

```math
\int_{\mathbb A_E^p}\|Z_D(x)f\|\,d\lambda(x)=\sum_{\xi\in E^p}\int_{D_E^p}\|Z_D(\xi_{\mathbb A}+y)f\|\,d\lambda(y)=\int_{D_E^p}\sum_{\xi\in E^p}\|Z_D(\xi_{\mathbb A}+y)f\|\,d\lambda(y).
```

For fixed $`y`$, Claim 3(i) gives $`\varrho(\tilde\ell\xi_{\mathbb A})\varrho(\tilde\ell y)=\beta(\tilde\ell\xi_{\mathbb A},\tilde\ell y)\varrho(\tilde\ell(\xi_{\mathbb A}+y))`$, and the factor is $`1`$ by Claim 3(iii), since $`\tilde\ell^*J_s\tilde\ell=0`$. So $`Z_D(\xi_{\mathbb A}+y)f=Z_D(\xi_{\mathbb A})(\varrho(\tilde\ell y)f)`$. By [the summation bound for mixed terms](grh_gap_tsum_enorm_mixed_term_le.md) there is $`M\ge0`$, independent of $`y`$, with $`\sum_\xi\|Z_D(\xi_{\mathbb A})\varrho(\tilde\ell y)f\|\le M\|\varrho(\tilde\ell y)f\|=M\|f\|`$. Hence the integral is at most $`\lambda(D_E^p)M\|f\|<\infty`$. $`\square`$

**Claim 8 (the integral identity).** There is $`C\in\mathbb C`$ such that for all $`f,f'\in\mathcal S(V)`$ the function $`x\mapsto\langle Z_D(x)f,Z_D(x)f'\rangle_0`$ is $`\lambda`$-integrable and

```math
\int_{\mathbb A_E^p}\langle Z_D(x)f,Z_D(x)f'\rangle_0\,d\lambda(x)=C\,\langle f,f'\rangle .
```

*Proof.* Put $`B_x(f,f')=\langle Z_D(x)f,Z_D(x)f'\rangle_0`$. It is conjugate-linear in $`f`$ and linear in $`f'`$. By the estimate $`|\langle c,c'\rangle_0|\le\|c\|\|c'\|`$ of the pairing, $`|B_x(f,f')|\le\|Z_D\|^2\|f\|\|f'\|`$, so $`B_x`$ is bounded. Also $`|B_x(f,f')|\le\|Z_D\|\|f\|\,\|Z_D(x)f'\|`$, which is integrable by Claim 7. The map $`x\mapsto B_x(f,f')`$ is continuous, hence measurable, by Claim 7 and the continuity of the bounded form $`\langle\cdot,\cdot\rangle_0`$. So $`x\mapsto B_x(f,f')`$ is integrable. For $`y\in\mathbb A_E^n`$ with $`a'`$ as in Claim 6, Claim 6 and the invariance of $`\lambda`$ under $`x\mapsto x+a'`$ give

```math
\int B_x(\varrho(y)f,\varrho(y)f')\,d\lambda(x)=\int B_{x+a'}(f,f')\,d\lambda(x)=\int B_x(f,f')\,d\lambda(x).
```

Now $`\mathcal S(V)`$ is the vacuum model of $`\mathsf H_{\mathbb A,s}`$ on the locally compact second-countable group $`W=\mathbb A_E^n`$, with vacuum $`\varphi^\circ_V`$ and model form $`\langle\cdot,\cdot\rangle`$. So [the identification of invariant sesquilinear integrals](grh_integral_form_eq_mul_model_inner.md), with $`Z=\mathbb A_E^p`$ and $`\nu=\lambda`$, gives the claim with $`C=\int B_x(\varphi^\circ_V,\varphi^\circ_V)\,d\lambda(x)`$. $`\square`$

**Claim 9 (nonvanishing).** For every finite index set $`I`$, sign vector $`t`$ on $`I`$ and $`h\in G(E,t)`$, $`\Delta_{\mathbb A}(h)\ne0`$. Also $`|\upsilon(y)|=1`$ and $`\chi_f(y)\ne0`$ for all ideles, respectively finite ideles, $`y`$.

*Proof.* $`\upsilon`$ takes values in the unit circle and the idele norm is positive, so every value $`\upsilon(y)\sqrt{|y|_{\mathbb A}}^{-1}`$, in particular the finite factor of $`\Delta_{\mathbb A}(h)`$ and every value of $`\chi_f`$, is nonzero. Let $`\tau`$ be an infinite place and write the component $`h_\tau\in U(\mathrm{diag}(t))`$ in blocks for the positive indices $`I_+`$ and the negative indices $`I_-`$, with $`d_\tau=(h_\tau)_{I_-I_-}`$ and $`c_\tau=(h_\tau)_{I_+I_-}`$. The $`(I_-,I_-)`$ block of $`h_\tau^*\mathrm{diag}(t)h_\tau=\mathrm{diag}(t)`$ reads $`c_\tau^*c_\tau-d_\tau^*d_\tau=-I`$. So $`d_\tau^*d_\tau=I+c_\tau^*c_\tau`$ is positive definite and $`|\det d_\tau|^2=\det(d_\tau^*d_\tau)>0`$; for $`I_-=\varnothing`$, $`\det d_\tau=1`$. Hence $`\Delta_{\mathbb A}(h)=\bigl(\prod_\tau\overline{\det d_\tau}\bigr)\cdot(\text{finite factor})\ne0`$. $`\square`$

**Claim 10 (saturating matrices).** Let $`S=\mathrm{Mat}(\widehat{\mathcal O}_E)`$, with matrix sizes understood from context.
(a) Let $`b\in\mathrm{GL}(\mathbb A_{E,f})`$. If $`u'\in\mathrm{GL}(\mathbb A_{E,f})`$ satisfies $`u'\in S`$, $`bu'\in S`$ and $`u'^{-1}=l'+m'b`$ with $`l',m'\in S`$, then $`\Delta_{\mathrm{GL}}(b)=\chi_f(\det u')`$.
(b) If $`\kappa,\kappa'\in\mathrm{GL}(\mathbb A_{E,f})`$ and $`\kappa,\kappa^{-1},\kappa',\kappa'^{-1}\in S`$, then $`\Delta_{\mathrm{GL}}(\kappa b\kappa')=\Delta_{\mathrm{GL}}(b)`$.
(c) $`\Delta_{\mathrm{GL}}(\mathrm{diag}(b,b'))=\Delta_{\mathrm{GL}}(b)\Delta_{\mathrm{GL}}(b')`$.

*Proof.* First, $`\chi_f`$ is multiplicative, because $`y\mapsto\tilde y`$ is multiplicative and $`\chi_{\mathbb A}`$ is a monoid homomorphism. Also $`\chi_f(\epsilon)=1`$ for $`\epsilon\in\widehat{\mathcal O}_E^\times`$: the finite component of $`\tilde\epsilon`$ lies in $`\widehat{\mathcal O}_E^\times`$, so $`\upsilon(\tilde\epsilon)=\prod_\tau1/|1|=1`$ by the property of the splitting character in the Weil datum. And $`|\tilde\epsilon|_{\mathbb A}=\prod_w\|\epsilon_w\|_w=1`$, as every $`\epsilon_w`$ is a unit of the valuation ring.

(a) Let $`u=u_b`$, with $`u^{-1}=l+mb`$, $`l,m\in S`$. Then $`u^{-1}u'=lu'+m(bu')\in S`$ and $`u'^{-1}u=l'u+m'(bu)\in S`$. These are mutually inverse, so $`\epsilon=\det(u^{-1}u')`$ and $`\epsilon^{-1}`$ both lie in $`\widehat{\mathcal O}_E`$, that is, $`\epsilon\in\widehat{\mathcal O}_E^\times`$. Hence $`\chi_f(\det u')=\chi_f(\det u)\chi_f(\epsilon)=\Delta_{\mathrm{GL}}(b)`$.

(b) With $`u=u_b`$, $`u^{-1}=l+mb`$, put $`u'=\kappa'^{-1}u`$. Then $`u'\in S`$, $`(\kappa b\kappa')u'=\kappa(bu)\in S`$, and $`u'^{-1}=u^{-1}\kappa'=l\kappa'+(m\kappa^{-1})(\kappa b\kappa')`$ with $`l\kappa',m\kappa^{-1}\in S`$. By (a), $`\Delta_{\mathrm{GL}}(\kappa b\kappa')=\chi_f(\det\kappa'^{-1}\det u)=\chi_f(\det\kappa'^{-1})\Delta_{\mathrm{GL}}(b)`$, and $`\det\kappa'^{-1}\in\widehat{\mathcal O}_E^\times`$ (its inverse is $`\det\kappa'\in\widehat{\mathcal O}_E`$), so $`\chi_f(\det\kappa'^{-1})=1`$.

(c) With $`u_b^{-1}=l+mb`$ and $`u_{b'}^{-1}=l'+m'b'`$, the matrix $`u''=\mathrm{diag}(u_b,u_{b'})`$ satisfies $`u''\in S`$, $`\mathrm{diag}(b,b')u''=\mathrm{diag}(bu_b,b'u_{b'})\in S`$ and $`u''^{-1}=\mathrm{diag}(l,l')+\mathrm{diag}(m,m')\mathrm{diag}(b,b')`$. By (a), $`\Delta_{\mathrm{GL}}(\mathrm{diag}(b,b'))=\chi_f(\det u_b\det u_{b'})=\Delta_{\mathrm{GL}}(b)\Delta_{\mathrm{GL}}(b')`$. $`\square`$

**Claim 11 (the multiplier of the hyperbolic block).** $`\Delta_{\mathbb A}(g_1)\,\upsilon(\det a)`$ is a positive real number.

*Proof.* Write $`a_\tau\in\mathrm{GL}_p(\mathbb C)`$ for the component of $`a`$ at the infinite place $`\tau`$ and $`b\in\mathrm{GL}_p(\mathbb A_{E,f})`$ for its finite component. Ring operations and the involution act componentwise, so $`(\det a)_\tau=\det a_\tau`$, $`(\det a)_f=\det b`$, $`((a^{-1})^*)_\tau=(a_\tau^*)^{-1}`$ and $`((a^{-1})^*)_f=(b^{-1})^*`$.

*Infinite factors.* By the definition of $`\mathbb H_p`$, $`x_{\mathbb H,\tau}=\tfrac1{\sqrt2}\begin{pmatrix}I&-I\\I&I\end{pmatrix}`$ and $`x_{\mathbb H,\tau}^{-1}=\tfrac1{\sqrt2}\begin{pmatrix}I&I\\-I&I\end{pmatrix}`$. With $`A=(a_\tau^*)^{-1}`$ and $`B=a_\tau`$,

```math
(m_1)_\tau=x_{\mathbb H,\tau}^{-1}\begin{pmatrix}A&0\\0&B\end{pmatrix}x_{\mathbb H,\tau}=\frac12\begin{pmatrix}I&I\\-I&I\end{pmatrix}\begin{pmatrix}A&-A\\B&B\end{pmatrix}=\frac12\begin{pmatrix}A+B&B-A\\B-A&A+B\end{pmatrix}.
```

The negative indices of $`s_p^\pm`$ form the second copy of $`p`$, so $`d_\tau=\tfrac12(A+B)=\tfrac12(a_\tau^*)^{-1}(I+a_\tau^*a_\tau)`$. The matrix $`I+a_\tau^*a_\tau`$ is Hermitian with eigenvalues $`\ge1`$, so $`r_\tau=\det(I+a_\tau^*a_\tau)`$ is real and $`\ge1`$. Then $`\det d_\tau=2^{-|p|}\,\overline{\det a_\tau}^{\,-1}r_\tau`$ and $`\overline{\det d_\tau}=2^{-|p|}(\det a_\tau)^{-1}r_\tau`$.

*Finite factor.* The finite factor of $`\Delta_{\mathbb A}(g_1)`$ is $`\Delta_{\mathrm{GL}}((m_1)_f)`$ with $`(m_1)_f=x_{\mathbb H,f}^{-1}\mathrm{diag}((b^{-1})^*,b)\,x_{\mathbb H,f}`$. By [integrality of the hyperbolic frame](grh_is_ortho_integral_hyp_space.md), $`x_{\mathbb H,f}`$ and $`x_{\mathbb H,f}^{-1}`$ lie in $`S`$. So Claim 10(b) (with $`\kappa=x_{\mathbb H,f}^{-1}`$, $`\kappa'=x_{\mathbb H,f}`$), Claim 10(c) and [the star-inverse identity](grh_gl_multiplier_star_inv_mul.md) give

```math
\Delta_{\mathrm{GL}}((m_1)_f)=\Delta_{\mathrm{GL}}((b^{-1})^*)\,\Delta_{\mathrm{GL}}(b)=|\Delta_{\mathrm{GL}}(b)|^2\,\overline{\chi_f(\det b)} .
```

*The character.* Write $`\det a=y_\infty y_f`$ with $`y_\infty=((\det a_\tau)_\tau,1)`$ and $`y_f=\widetilde{\det b}`$. Since the finite component of $`y_\infty`$ is $`1\in\widehat{\mathcal O}_E^\times`$, the Weil datum gives $`\upsilon(y_\infty)=\prod_\tau\det a_\tau/|\det a_\tau|`$. Moreover $`\chi_f(\det b)=\upsilon(y_f)|y_f|_{\mathbb A}^{-1/2}`$, so $`\overline{\chi_f(\det b)}\,\upsilon(y_f)=|\upsilon(y_f)|^2|y_f|_{\mathbb A}^{-1/2}=|y_f|_{\mathbb A}^{-1/2}`$ by Claim 9.

Multiplying, with $`\Delta_{\mathbb A}(g_1)=\bigl(\prod_\tau\overline{\det d_\tau}\bigr)\Delta_{\mathrm{GL}}((m_1)_f)`$ and $`\upsilon(\det a)=\upsilon(y_\infty)\upsilon(y_f)`$:

```math
\Delta_{\mathbb A}(g_1)\upsilon(\det a)=\prod_\tau\Bigl(2^{-|p|}\frac{r_\tau}{\det a_\tau}\cdot\frac{\det a_\tau}{|\det a_\tau|}\Bigr)\cdot|\Delta_{\mathrm{GL}}(b)|^2\,|y_f|_{\mathbb A}^{-1/2}=\prod_\tau\frac{r_\tau}{2^{|p|}|\det a_\tau|}\cdot|\Delta_{\mathrm{GL}}(b)|^2\,|y_f|_{\mathbb A}^{-1/2}.
```

Every factor is positive, using $`\Delta_{\mathrm{GL}}(b)=\chi_f(\det u_b)\ne0`$ (Claim 9). $`\square`$

**Claim 12 (the idele norm and conjugation).** For every idele $`y`$, $`|\bar y|_{\mathbb A}=|y|_{\mathbb A}`$.

*Proof.* At the infinite places, $`|\bar z|^2=|z|^2`$. CM conjugation is a field automorphism of $`E`$. It sends each finite place $`w`$ to a finite place $`\bar w`$ and extends to an isomorphism of topological fields $`E_w\to E_{\bar w}`$, $`t\mapsto\bar t`$. The induced involution of $`\mathbb A_{E,f}`$ is $`(\bar y)_{\bar w}=\overline{y_w}`$. This isomorphism maps the valuation ring and maximal ideal of $`E_w`$ onto those of $`E_{\bar w}`$, so the residue fields have the same size and the normalized absolute values agree: $`\|\bar t\|_{\bar w}=\|t\|_w`$. Reindexing the finite product by the bijection $`w\mapsto\bar w`$ gives $`\prod_w\|(\bar y)_w\|_w=\prod_w\|(\bar y)_{\bar w}\|_{\bar w}=\prod_w\|y_w\|_w`$. $`\square`$

**Claim 13 (the scalar and the mixed terms of $`\omega(g)f`$).** There is $`c\in\mathbb C`$ with $`Z_D(\omega(g)f)=c\,\omega_0(g_0)Z_D(f)`$ for all $`f\in\mathcal S(V)`$. For all $`x\in\mathbb A_E^p`$ and $`f`$,

```math
Z_D(x)\bigl(\omega(g)f\bigr)=c\,\omega_0(g_0)\,Z_D(a^*x)f .
```

*Proof.* By Claim 2, $`C_ig\tilde\iota=g_0`$ and $`g\tilde k=\tilde ka`$, so [the scalar intertwining lemma](grh_gap_exists_zero_term_omega_eq_smul.md) gives $`c`$. By [the intertwining of Heisenberg operators](grh_space_omega_u3f1.md) and Claim 2, $`\omega(g)\varrho(\tilde\ell a^*x)f=\varrho(g\tilde\ell a^*x)\omega(g)f=\varrho(\tilde\ell x)\omega(g)f`$. Hence $`Z_D(x)\omega(g)f=Z_D(\omega(g)\varrho(\tilde\ell a^*x)f)=c\,\omega_0(g_0)Z_D(\varrho(\tilde\ell a^*x)f)=c\,\omega_0(g_0)Z_D(a^*x)f`$. $`\square`$

**Conclusion.** Let $`k`$, $`g_1`$, $`h=k^{-1}gk`$ be as in Claim 5, $`c`$ as in Claim 13, $`C`$ as in Claim 8, and put $`u=\omega(k)\varphi^\circ_V`$. Since $`k`$ is adapted to $`1`$ and $`1^*x=x`$, [the mixed model of a translated vacuum](grh_gap_mixed_term_omega_vac_elem.md) gives $`c'\in\mathbb C`$, $`c'\ne0`$, with $`Z_D(x)u=c'\,e(x)\,\varphi^\circ_{V_0}`$ for all $`x`$, where $`e(x)=|\varphi^\circ_{\mathbb A}(x)|^2\ge0`$. By Claim 13, $`Z_D(x)\omega(g)u=cc'\,e(a^*x)\,\omega_0(g_0)\varphi^\circ_{V_0}`$.

We use these pairings. By [the vacuum norm](grh_data_inner_vac_elem_vac_elem.md) and [unitarity](grh_data_inner_omega.md), $`\langle\varphi^\circ_{V_0},\varphi^\circ_{V_0}\rangle_0=\langle\omega_0(g_0)\varphi^\circ_{V_0},\omega_0(g_0)\varphi^\circ_{V_0}\rangle_0=1`$ and $`\langle u,u\rangle=\langle\omega(g)u,\omega(g)u\rangle=1`$. By [the vacuum coefficient](grh_gap_data_inner_omega_of_vac_elem.md), $`\langle\varphi^\circ_{V_0},\omega_0(g_0)\varphi^\circ_{V_0}\rangle_0=\overline{\Delta_{\mathbb A}(g_0)}^{-1}`$. Since $`\omega(g)\omega(k)=\omega(gk)=\omega(kh)=\omega(k)\omega(h)`$, unitarity of $`\omega(k)`$ gives $`\langle u,\omega(g)u\rangle=\langle\varphi^\circ_V,\omega(h)\varphi^\circ_V\rangle=\overline{\Delta_{\mathbb A}(h)}^{-1}`$. All these multipliers are nonzero by Claim 9, so the inverses are ordinary inverses.

*(α) The pair $`(u,u)`$.* Here $`\langle Z_D(x)u,Z_D(x)u\rangle_0=|c'|^2e(x)^2`$. By Claim 8 this is integrable, so, as $`c'\ne0`$, $`I=\int e(x)^2\,d\lambda(x)<\infty`$ and $`C=|c'|^2I`$. Moreover $`I>0`$. Let $`U`$ be the set of $`x\in\mathbb A_E^p`$ with $`\alpha^{-1}x_{i,f}\in\widehat{\mathcal O}_E`$ and $`|x_{i,\tau}|<1`$ for all $`i,\tau`$. It is open, because $`\widehat{\mathcal O}_E`$ is open in $`\mathbb A_{E,f}`$, and it contains $`0`$. On $`U`$ the formula for $`\varphi^\circ_{\mathbb A}`$ and $`|\psi_f|=1`$ give $`|\varphi^\circ_{\mathbb A}(x)|\ge\delta=\exp(-\pi|p|\sum_\tau\mathrm{Im}\Phi_\tau(j))>0`$. So $`I\ge\delta^4\lambda(U)>0`$, since a Haar measure is positive on nonempty open sets.

*(β) The pair $`(\omega(g)u,\omega(g)u)`$.* Here $`\langle Z_D(x)\omega(g)u,Z_D(x)\omega(g)u\rangle_0=|c|^2|c'|^2e(a^*x)^2`$, and $`C\langle\omega(g)u,\omega(g)u\rangle=C`$. The matrix $`a^*\in\mathrm{GL}_p(\mathbb A_E)`$ has inverse $`(a^{-1})^*`$ and $`\det a^*=\overline{\det a}`$. By [the module](../library/weil_basic_number_theory/assets/lib_module_gln_adeles.md) of $`\mathrm{GL}_p`$ of the adeles and Claim 12, $`\int e(a^*x)^2\,d\lambda(x)=|\overline{\det a}|_{\mathbb A}^{-1}I=|\det a|_{\mathbb A}^{-1}I`$. So $`|c'|^2I=C=|c|^2|c'|^2|\det a|_{\mathbb A}^{-1}I`$, and since $`c'\ne0`$ and $`I>0`$,

```math
|c|^2=|\det a|_{\mathbb A}.
```

*(γ) The pair $`(u,\omega(g)u)`$.* Here $`\langle Z_D(x)u,Z_D(x)\omega(g)u\rangle_0=\overline{c'}\,cc'\,e(x)e(a^*x)\,\overline{\Delta_{\mathbb A}(g_0)}^{-1}`$. The function $`e(x)e(a^*x)`$ is nonnegative and bounded by $`\tfrac12(e(x)^2+e(a^*x)^2)`$, which is integrable by (α) and (β). So $`J=\int e(x)e(a^*x)\,d\lambda(x)\in[0,\infty)`$. Claim 8 gives $`C\,\overline{\Delta_{\mathbb A}(h)}^{-1}=c|c'|^2J\,\overline{\Delta_{\mathbb A}(g_0)}^{-1}`$. Insert $`C=|c'|^2I`$ and $`\Delta_{\mathbb A}(h)=\Delta_{\mathbb A}(g_1)\Delta_{\mathbb A}(g_0)`$ (Claim 5(d)), and cancel the nonzero factors $`|c'|^2`$ and $`\overline{\Delta_{\mathbb A}(g_0)}^{-1}`$:

```math
I\,\overline{\Delta_{\mathbb A}(g_1)}^{-1}=c\,J .
```

The left side is nonzero, so $`J>0`$ and $`c=IJ^{-1}\,\overline{\Delta_{\mathbb A}(g_1)}^{-1}`$.

*The value of $`c`$.* By Claim 11, $`r=\Delta_{\mathbb A}(g_1)\upsilon(\det a)>0`$, so $`\Delta_{\mathbb A}(g_1)=r\,\upsilon(\det a)^{-1}`$. Since $`|\upsilon(\det a)|=1`$, $`\overline{\upsilon(\det a)}^{-1}=\upsilon(\det a)`$, so $`\overline{\Delta_{\mathbb A}(g_1)}=r\,\upsilon(\det a)`$. Hence $`c=\rho\,\upsilon(\det a)^{-1}`$ with $`\rho=I/(Jr)>0`$, and $`|c|=\rho`$. By (β), $`\rho=|\det a|_{\mathbb A}^{1/2}`$. Therefore

```math
c=\sqrt{|\det a|_{\mathbb A}}\,\upsilon(\det a)^{-1}=\Bigl(\upsilon(\det a)\sqrt{|\det a|_{\mathbb A}}^{\,-1}\Bigr)^{-1}=\chi_{\mathbb A}(\det a)^{-1}.
```

Inserting this into Claim 13 gives, for every $`f\in\mathcal S(V)`$, $`Z_D(\omega_V(m_D(a,g_0))f)=\chi_{\mathbb A}(\det a)^{-1}\,\omega_{V_0}(g_0)\,Z_D(f)`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTermLaw.lean#L70-L95)

```lean
lemma zeroTerm_omega_levi f : D.zeroTerm (V.ω (D.levi (a, g₀)) f) =
  (chiAdelic a.det)⁻¹ • V₀.ω g₀ (D.zeroTerm f) := by
```
