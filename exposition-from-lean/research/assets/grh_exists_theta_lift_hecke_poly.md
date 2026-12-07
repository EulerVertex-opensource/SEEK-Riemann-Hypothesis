---
type: lemma
title: "Nonzero theta lift to larger rank with twisted Hecke polynomials gaining a string"
status: draft
source:
  kind: note
depends_on: [grh_rallis_inner_product_euler, grh_is_spherical_with_form_lift, grh_params_correspond_iff, grh_is_edge_joint_harmonic, grh_is_hc_param_hc_parameter, grh_to_alg_form_form_rep, grh_is_spherical_with_to_alg_form_iff, grh_is_spherical_with_of_hecke_split, grh_exists_hecke_split_eq_smul, grh_eval_hecke_poly, grh_form_rep_form_lift, grh_char_unramified_at, grh_pair_weil_eq_smul_of_proj_on_eq, grh_pair_weil_apply, grh_on_hom_fin, grh_space_omega_u3f1, grh_omega_vac_elem, grh_proj_on_vac_elem, grh_data_inner_proj_on, grh_map_proj_on_eq_const, grh_proj_on_fin_heis_op, grh_fin_heis_op_fin_heis_op, grh_fin_heis_op_vac_elem, grh_data_inner_vac_elem_vac_elem, grh_proj_on_integrated, grh_gap_mem_rapid_functions, grh_pair_weil_integrated, grh_exists_level_pair_weil, grh_lift_mul_right, grh_pair_weil_integrated_fin]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_aut_char, grh_has_weight, grh_has_weight_to_algebraic, grh_alg_form, grh_space_forms, grh_std_space_2, grh_has_hecke_poly_at, grh_hecke_split, grh_uniformizer_2, grh_space_hom, grh_fin_heis_op, grh_proj_on, grh_data_inner, grh_integrated, grh_space_omega, lib_unitary_group_hermitian_adelic, grh_vacuum_measure, grh_semichar, grh_pair_weil, grh_weil_matrix_coeff, grh_std_level_index, grh_norm_neg_one, grh_is_sharp, grh_space_finite_part, grh_local_level, grh_is_clean, grh_is_hc_param_2, grh_params_correspond, grh_is_edge_2, grh_hc_parameter, grh_is_lift_weight, grh_pair_theta_ker, grh_form_lift, grh_is_arrow, grh_is_half_edge, grh_space_lift, grh_to_alg_form, grh_is_spherical_with, grh_hecke_gl, grh_trivial_hecke, grh_frob_value, grh_right_regular]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_theta_lift_heckePoly"
  module: "Lib.GaloisRep.EvenRank.ThetaLift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/EvenRank/ThetaLift.lean"
  lines: "26-91"
---

## Statement

Let $`E`$ be a CM number field with a [CM type](../definitions/grh_cm_type_2.md) $`v\mapsto\Phi_v`$ (a chosen complex embedding inducing each infinite place $`v`$) and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a nonempty finite index set and put $`d=|n|`$. Let $`\kappa,\kappa'`$ assign a natural number $`\kappa(v,h)`$, $`\kappa'(v,h)`$ to each infinite place $`v`$ and each $`h\in\mathbb N`$, let $`e,c`$ be integer-valued functions on the infinite places, and let $`s\in\mathbb N`$. Let $`b`$ be a [continuous circle-valued character of the norm-one adeles](../definitions/grh_aut_char.md) of $`E`$, trivial on the diagonal points of $`E`$, that [has weight](../definitions/grh_has_weight.md) $`c`$ with trivial tame residue characters ($`\psi_w=1`$ for every finite place $`w`$). Assume

1. $`c(v)\le e(v)`$ for every infinite place $`v`$;
2. for every infinite place $`v`$ and every $`h\in\mathbb N`$,

   $`\displaystyle \kappa'(v,h)=\begin{cases}\kappa(v,h),&h< d,\\ \max(e(v)-c(v),0),&h=d,\\ 0,&h>d;\end{cases}`$

3. $`f`$ is an [algebraic form of weight](../definitions/grh_alg_form.md) $`(\kappa,e)`$ on the standard definite space $`I_n`$, and $`f\ne0`$;
4. $`d< s`$.

For integers $`k,j`$ let $`b^{\mathrm{alg}}_{k,j}`$ be the [algebraic Hecke character attached](../definitions/grh_has_weight_to_algebraic.md) to $`b`$ and $`(k,j)`$, with finite-idele character $`\theta_{k,j}`$, and for a finite place $`w`$ put $`h_{k,j}(w)=\theta_{k,j}([\varpi_w]_w)`$, where $`\varpi_w`$ is the [chosen uniformizer](../definitions/grh_uniformizer_2.md) of $`E_w`$ and $`[\varpi_w]_w`$ is the finite idele with component $`\varpi_w`$ at $`w`$ and $`1`$ elsewhere. For a polynomial $`Q=\sum_i a_iX^i\in\mathbb C[X]`$ of degree $`D`$ and $`z\in\mathbb C`$, write $`Q^{[z]}=\sum_i a_iz^{D-i}X^i`$ for the polynomial with roots scaled by $`z`$ (with $`0^{[z]}=0`$).

Then there is a nonzero [form](../definitions/grh_space_forms.md) $`F`$ of weight $`(\kappa',0)`$ on the [standard definite hermitian space](../definitions/grh_std_space_2.md) $`I_{d+s}`$, indexed by $`\{0,1,\dots,d+s-1\}`$, with the following property for every finite place $`w`$ of $`E`$. If $`f`$ is right invariant under the subgroup $`K_w`$ of the standard lattice stabilizer on $`I_n`$ whose components outside $`\{w,\bar w\}`$ are the identity, then $`F`$ is right invariant under the analogous subgroup $`K'_w`$ of the standard lattice stabilizer on $`I_{d+s}`$, and, if moreover $`\bar w\ne w`$, for every $`P\in\mathbb C[X]`$ such that $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`P`$ at $`w`$ there is $`Q\in\mathbb C[X]`$ such that $`F`$ has Hecke polynomial $`Q`$ at $`w`$ and

```math
Q^{[h_{s,s}(w)]}=P\cdot\prod_{l=0}^{s-1}\bigl(X-h_{d+s,\,s-l}(w)\bigr).
```

## Proof

**Step 0 (notation and elementary facts).** Put $`d=|n|\ge1`$ and $`m=\{0,\dots,d+s-1\}`$, and write $`S=I_n`$ and $`S'=I_{d+s}`$ for the [standard definite spaces](../definitions/grh_std_space_2.md): Gram matrix $`1`$, adelic point $`1`$, all signs $`+1`$. Let $`V=\mathrm{Hom}(S,S')`$ be the [Hom space](../definitions/grh_space_hom.md). Its coordinates are indexed by $`m\times n`$, all its signs are $`+1`$, and its Gram matrix and adelic point are the identity. We identify finite adelic vectors for $`V`$ with $`m\times n`$ matrices over $`\mathbb A_{E,f}`$. Then $`\sum_{(i,j)}\overline{Y_{ij}}X_{ij}=\mathrm{tr}(Y^*X)`$, and the standard lattice is $`\Lambda=M_{m\times n}(\widehat{\mathcal O}_E)`$. On the adelic Weil model $`\mathcal S(V)`$, write $`\varphi^\circ`$ for the vacuum, $`\varrho_f(u)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), $`P^A`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md) of a set $`A`$ of finite places, $`\langle\cdot,\cdot\rangle`$ for the [pairing](../definitions/grh_data_inner.md) (conjugate-linear on the left), $`I(v)`$ for the [integrated archimedean action](../definitions/grh_integrated.md), and $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md). Let $`\Sigma_f`$ be the set of all finite places.

Write $`G_f=G_f(E,n)`$ and $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ ([integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md)). For a finite place $`w`$, write $`K_w`$ for the subgroup of $`K_0`$ of elements whose components outside $`\{w,\bar w\}`$ are the identity. In particular $`K_w=K_{\bar w}`$. Write $`K'_0`$ and $`K'_w`$ for the analogous groups in $`G_f(E,m)`$. Let $`|\cdot|_w`$ be the normalized absolute value of $`E_w`$, so that $`\mathcal O_w=\{|\cdot|_w\le1\}`$ and $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$. CM conjugation maps $`E_w`$ isometrically onto $`E_{\bar w}`$ and preserves $`\widehat{\mathcal O}_E`$. For a set $`A`$ of places, $`e_A\in\mathbb A_{E,f}`$ is the idempotent with component $`1`$ on $`A`$ and $`0`$ elsewhere. If $`A`$ is conjugation closed, then $`\overline{e_A}=e_A`$.

Let $`H=\{k\in G_f: f(gk)=f(g)\ \forall g\}`$ be the right stabiliser of $`f`$. By the definition of [algebraic forms](../definitions/grh_alg_form.md), $`H`$ is an open subgroup of $`G_f`$. The function $`f`$ is spherical at $`w`$ exactly when $`K_w\le H`$.

*Claim A (cutting).* Let $`A`$ be a conjugation-closed set of finite places, and put $`c_A(h)=e_Ah+(1-e_A)\cdot1`$ for $`h\in G_f`$. Then $`c_A(h)\in G_f`$, and $`c_A`$ is a group homomorphism. The component of $`c_A(h)`$ at $`w`$ is $`h_w`$ for $`w\in A`$ and $`1`$ otherwise. If $`h\in K_0`$, then $`c_A(h)\in K_0`$.

*Proof.* Since $`e_A`$ is a self-conjugate idempotent with $`e_A(1-e_A)=0`$, we get $`c_A(h)^*c_A(h)=e_Ah^*h+(1-e_A)=1`$ and $`c_A(h)c_A(h')=e_Ahh'+(1-e_A)=c_A(hh')`$. The components can be read off directly, and integrality of entries is preserved. $`\square`$

*Claim B (unitarity).* For $`u\in\mathbb A_{E,f}^{m\times n}`$ and $`c,c'\in\mathcal S(V)`$, we have $`\langle\varrho_f(u)c,\varrho_f(u)c'\rangle=\langle c,c'\rangle`$. Moreover $`\varrho_f(0)=\mathrm{id}`$.

*Proof.* By definition, $`(\varrho_f(u)c)(Z)=\mathrm{sc}(u)\beta(\lambda,Z)c(Z-\lambda)`$ with $`\lambda=\lambda_f(u)`$. Here $`\mathrm{sc}(u)`$ and $`\beta(\lambda,Z)`$ are values of unitary additive characters, so they have modulus $`1`$. Hence $`\overline{(\varrho_f(u)c)(Z)}(\varrho_f(u)c')(Z)=\overline{c(Z-\lambda)}c'(Z-\lambda)`$. Integrating against the translation-invariant [vacuum Haar measure](../definitions/grh_vacuum_measure.md) gives the first identity. For $`u=0`$ we have $`\mathrm{sc}(0)=1`$, $`\lambda=0`$ and $`\beta(0,Z)=1`$. $`\square`$

*Claim C (equivariance).* For $`k\in G_f(E,m\times n)`$, $`u\in\mathbb A_{E,f}^{m\times n}`$ and $`c\in\mathcal S(V)`$, we have $`\omega_V(1,k)\varrho_f(u)c=\varrho_f(ku)\omega_V(1,k)c`$.

*Proof.* [The Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md): $`\omega_V(g)\varrho_V(X)=\varrho_V(gX)\omega_V(g)`$. For $`g=(1,k)`$ we get $`g\lambda_f(u)=(0,k\alpha u)=\lambda_f(ku)`$, because $`\alpha`$ is a scalar. Also $`(ku)^*(ku)=u^*k^*ku=u^*u`$, so the [semicharacter](../definitions/grh_semichar.md) satisfies $`\mathrm{sc}(ku)=\mathrm{sc}(u)`$. Multiply by this scalar. $`\square`$

*Claim D.* The trivial character $`1`$ has weight $`0`$ with trivial tame characters. For $`g\in K_0`$ we have $`b(\det_fg)=1`$, where $`\det_fg`$ is the norm-one adele with archimedean components $`1`$ and finite component $`\det g`$.

*Proof.* The first assertion is immediate from the definition of [having weight](../definitions/grh_has_weight.md). For the second, $`\det g\in\widehat{\mathcal O}_E`$ and $`\det g\cdot\overline{\det g}=\det(g^*g)=1`$. So $`\det_fg`$ is a norm-one adele with integral finite part. Since $`b`$ has weight $`c`$ and every $`\psi_v`$ is trivial, $`b(\det_fg)=\prod_\tau1^{c(\tau)}=1`$. $`\square`$

*The Weil action of $`G_f`$ on $`V`$.* For $`g\in G_f`$, let $`k_g\in G_f(E,m\times n)`$ act by $`X\mapsto Xg^{-1}`$. By [evaluation of the pair Weil representation](grh_pair_weil_apply.md) and [finiteness of the Hom action](grh_on_hom_fin.md), the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) satisfies

```math
\omega(g):=\omega_{1,b}((1,g),1)=b(\det_fg)^{-1}\,\omega_V(1,k_g).
```

The map $`g\mapsto\omega(g)`$ is multiplicative, and $`\omega(1)=\mathrm{id}`$. The [matrix coefficient](../definitions/grh_weil_matrix_coeff.md) is $`c^b_{F,F}((1,g))=\langle F,\omega(g)F\rangle`$.

**Step 1 (level data).** *Claim 1: there is an integer $`N\ge1`$ such that $`K(N):=\{g\in K_0:g-1\in N\,M_n(\widehat{\mathcal O}_E)\}\subseteq H`$.*

*Proof.* $`G_f`$ carries the subspace topology of $`\mathrm{GL}_n(\mathbb A_{E,f})`$. A neighbourhood of $`1`$ there contains a set $`\{g:g-1,\ g^{-1}-1\in M_n(\mathcal U)\}`$ for some neighbourhood $`\mathcal U`$ of $`0`$ in $`\mathbb A_{E,f}`$. Since $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$ is open with the product topology, $`\mathcal U`$ contains $`\prod_{w\in R}\varpi_w^{r_w}\mathcal O_w\times\prod_{w\notin R}\mathcal O_w`$ for a finite set $`R`$ and integers $`r_w\ge0`$. Let $`p_w`$ be the rational prime below $`w`$ and put $`N=\prod_{w\in R}p_w^{r_w}`$. Then $`|p_w|_w<1`$ gives $`N\widehat{\mathcal O}_E\subseteq\mathcal U`$. For $`g\in K(N)`$, we have $`g-1\in M_n(N\widehat{\mathcal O}_E)`$. Also $`g^{-1}-1=-g^{-1}(g-1)\in M_n(N\widehat{\mathcal O}_E)`$, because $`g^{-1}`$ is integral. Apply this to the open neighbourhood $`H`$ of $`1`$. $`\square`$

*Claim 2: let $`B=\{w:\ w\mid N,\ K_w\not\le H\}`$. Then (i) $`B`$ is finite and conjugation closed; (ii) if $`K_w\le H`$, then $`w\notin B`$; (iii) every $`g\in K_0`$ with $`g_w=1`$ for all $`w\in B`$ lies in $`H`$.*

*Proof.* (i) There are finitely many $`w\mid N`$. Since $`N\in\mathbb Z`$ is fixed by conjugation, $`w\mid N`$ if and only if $`\bar w\mid N`$, and $`K_w=K_{\bar w}`$. (ii) This holds by definition. (iii) Let $`R=\{w\mid N: K_w\le H\}`$, which is conjugation closed. First, if $`g'\in K_0`$ has $`g'_w=1`$ for all $`w\mid N`$, then $`g'\in K(N)\subseteq H`$. Indeed, at $`w\mid N`$ the entries of $`g'-1`$ are $`0\in N\mathcal O_w`$, and at $`w\nmid N`$ the integer $`N`$ is a unit of $`\mathcal O_w`$, so $`N\mathcal O_w=\mathcal O_w`$. Now let $`g`$ be as in (iii). Choose one place from each pair $`\{w,\bar w\}`$ contained in $`R`$, and let $`a`$ be the product of the elements $`c_{\{w,\bar w\}}(g)`$ over these representatives. The factors commute because their supports are disjoint. By Claim A, each factor lies in $`K_0`$, with components outside $`\{w,\bar w\}`$ trivial, so it lies in $`K_w\le H`$. Hence $`a\in H`$, and $`a=c_R(g)`$. The element $`a^{-1}g\in K_0`$ has component $`1`$ at $`R`$ and component $`g_w=1`$ at $`w\in B`$. Here we use $`B\cap R=\varnothing`$. Thus it is trivial at every $`w\mid N`$, so $`a^{-1}g\in H`$, and therefore $`g\in H`$. $`\square`$

Put $`z=N^{-1}e_B\in\mathbb A_{E,f}`$. Then $`\bar z=z`$, and $`z_w=1/N`$ for $`w\in B`$ and $`z_w=0`$ otherwise. Let $`S_0=\{w:|z_w|_w>1\}`$. Since $`|1/N|_w>1`$ for $`w\mid N`$, we get $`S_0=B`$.

**Step 2 (the frame and the datum).** *Claim 3: there are $`x\in M_{m\times n}(\widehat{\mathcal O}_E)`$ and an injection $`\rho:n\to m`$ with $`x^*x=0`$ and with row $`\rho(p)`$ of $`x`$ equal to the standard basis vector $`e_p`$ for every $`p\in n`$.*

*Proof.* Since $`d< s`$, we have $`2d\le d+s=|m|`$. Choose an injection $`\iota:n\sqcup n\to m`$ and put $`\rho(p)=\iota(\mathrm{inl}\,p)`$. Let $`\varepsilon\in\widehat{\mathcal O}_E`$ be the [chosen integral unit](../definitions/grh_norm_neg_one.md) with $`\bar\varepsilon\varepsilon=-1`$. It exists because the [Weil data](../definitions/grh_weil_data.md) provide a primitive $`5040`$-th root of unity in $`E`$. Let row $`\iota(\mathrm{inl}\,p)`$ of $`x`$ be $`e_p`$, row $`\iota(\mathrm{inr}\,p)`$ be $`\varepsilon e_p`$, and all other rows $`0`$. Then $`(x^*x)_{pq}=\delta_{pq}(1+\bar\varepsilon\varepsilon)=0`$. $`\square`$

Put $`a=zx`$ and $`F=\varrho_f(a)\varphi^\circ\in\mathcal S(V)`$. Let $`J=\{g\in G_f:\omega(g)F=F\}`$, a subgroup since $`\omega`$ is multiplicative. Put $`J_0=H\cap J`$ and $`c_F=\langle F,F\rangle/[K_0:J_0\cap K_0]`$, with the conventions of the [standard level index](../definitions/grh_std_level_index.md).

**Step 3 (a vanishing criterion).** *Claim 4: let $`u_0\in\mathbb A_{E,f}^{m\times n}`$ and $`k\in G_f(E,m\times n)`$. If $`\langle\varphi^\circ,\varrho_f(u_0)\omega_V(1,k)\varphi^\circ\rangle\ne0`$, then $`u_0+ky\in\Lambda`$ for some $`y\in\Lambda`$.*

*Proof.* Suppose $`u_0+ky\notin\Lambda`$ for every $`y\in\Lambda`$. Put $`f_1=\omega_V(1,k^{-1})\varphi^\circ`$ and $`L=P^{\Sigma_f}\circ\varrho_f(u_0)\circ\omega_V(1,k)`$, a continuous linear endomorphism of $`\mathcal S(V)`$. Let $`y\in\Lambda`$, and note $`e_{\Sigma_f}=1`$. By Claim C and $`\omega_V(1,k)\omega_V(1,k^{-1})=\mathrm{id}`$, we get $`L(\varrho_f(y)f_1)=P^{\Sigma_f}\varrho_f(u_0)\varrho_f(ky)\varphi^\circ`$. By [the composition law](grh_fin_heis_op_fin_heis_op.md), this is a scalar times $`P^{\Sigma_f}\varrho_f(u_0+ky)\varphi^\circ`$. Since $`P^{\Sigma_f}`$ [fixes the vacuum](grh_proj_on_vac_elem.md), [the projection of a Heisenberg translate](grh_proj_on_fin_heis_op.md) gives $`P^{\Sigma_f}\varrho_f(u_0+ky)\varphi^\circ=\mathbf 1_\Lambda(u_0+ky)\varrho_f(u_0+ky)\varphi^\circ=0`$. So $`L(\varrho_f(y)f_1)=0`$ for all $`y\in\Lambda`$. By [averaging preserves a constant image](grh_map_proj_on_eq_const.md), $`L(P^{\Sigma_f}f_1)=0`$. Now [recovery of the Weil translate of the vacuum](grh_omega_vac_elem.md) gives $`\omega_V(1,k)\varphi^\circ=\Delta_f(k)\,\omega_V(1,k)P^{\Sigma_f}f_1`$. Combined with $`\varphi^\circ=P^{\Sigma_f}\varphi^\circ`$ and [self-adjointness](grh_data_inner_proj_on.md) of $`P^{\Sigma_f}`$, this yields

```math
\langle\varphi^\circ,\varrho_f(u_0)\omega_V(1,k)\varphi^\circ\rangle=\langle\varphi^\circ,P^{\Sigma_f}\varrho_f(u_0)\omega_V(1,k)\varphi^\circ\rangle=\Delta_f(k)\langle\varphi^\circ,L(P^{\Sigma_f}f_1)\rangle=0 .\qquad\square
```

*Claim 5: let $`g\in G_f`$ with $`g_w\in\mathrm{GL}_n(\mathcal O_w)`$ for all $`w\notin S_0`$, and put $`D=g^{-1}-1`$. Suppose some $`Y\in\Lambda`$ satisfies $`aD+Yg^{-1}\in\Lambda`$. Then (i) $`D\in M_n(\widehat{\mathcal O}_E)`$; (ii) $`zD\in M_n(\widehat{\mathcal O}_E)`$; (iii) $`g\in K_0`$; (iv) $`g\in H`$; (v) $`g\in J`$.*

*Proof.* We have $`Yg^{-1}=Y+YD`$. Since row $`\rho(p)`$ of $`x`$ is $`e_p`$, row $`\rho(p)`$ of $`aD=zxD`$ is $`zD_{p\cdot}`$. So for $`p,j\in n`$, the $`(\rho(p),j)`$ entry of $`aD+Yg^{-1}`$ is $`zD_{pj}+r_{pj}`$ with $`r_{pj}=Y_{\rho(p)j}+\sum_lY_{\rho(p)l}D_{lj}`$.

(i) Fix a place $`w`$ and a column $`j`$, and let $`M=\max_p|D_{pj}|_w`$, which exists since $`n`$ is finite and nonempty. Suppose $`M>1`$, attained at $`p`$. Since $`Y`$ is integral, the ultrametric inequality gives $`|r_{pj}|_w\le\max(1,M)=M`$. Integrality gives $`|zD_{pj}+r_{pj}|_w\le1< M`$. Hence $`|z_w|_w|D_{pj}|_w\le\max(|zD_{pj}+r_{pj}|_w,|r_{pj}|_w)\le M=|D_{pj}|_w`$. As $`D_{pj}\ne0`$, this forces $`|z_w|_w\le1`$, that is, $`w\notin S_0`$. Then $`g_w\in\mathrm{GL}_n(\mathcal O_w)`$, so $`(g^{-1})_w`$ and $`D_w=(g^{-1})_w-1`$ are integral, which gives $`M\le1`$, a contradiction. So $`|D_{pj}|_w\le1`$ for all $`w,p,j`$.

(ii) By (i), $`Y+YD\in\Lambda`$, hence $`aD\in\Lambda`$. Its rows $`\rho(p)`$ give $`zD_{pj}\in\widehat{\mathcal O}_E`$ for all $`p,j`$.

(iii) $`g^{-1}=1+D`$ is integral, and $`g=(g^{-1})^*`$ because $`g^*g=1`$. Conjugation preserves $`\widehat{\mathcal O}_E`$, so $`g`$ is integral too. Hence $`g\in K_0`$.

(iv) Put $`g'=c_B(g^{-1})\in K_0`$ (Claim A). Then $`g'-1=e_BD=N\cdot(zD)\in N\,M_n(\widehat{\mathcal O}_E)`$ by (ii), so $`g'\in K(N)\subseteq H`$ (Claim 1). The element $`g'g\in K_0`$ has component $`(g^{-1})_wg_w=1`$ at each $`w\in B`$, so $`g'g\in H`$ by Claim 2(iii). Hence $`g=g'^{-1}(g'g)\in H`$.

(v) By Claim C and the formula for $`\omega(g)`$, we have $`\omega(g)F=\varrho_f(ag^{-1})\,\omega(g)\varphi^\circ`$. Apply [scalar action on projection-fixed vectors](grh_pair_weil_eq_smul_of_proj_on_eq.md) with $`A=\Sigma_f`$. Its hypotheses hold: $`P^{\Sigma_f}\varphi^\circ=\varphi^\circ`$, $`g\in K_0`$ by (iii), and the second element is $`1`$. It gives $`\omega(g)\varphi^\circ=b(\det_fg)^{-1}\varphi^\circ=\varphi^\circ`$ by Claim D. So $`\omega(g)F=\varrho_f(a+aD)\varphi^\circ`$. On the other hand, $`xzD=aD\in\Lambda`$ by (ii), since $`x`$ is integral. [The lattice fixes the vacuum](grh_fin_heis_op_vac_elem.md), so $`F=\varrho_f(a)\varrho_f(aD)\varphi^\circ`$. The composition law turns this into $`\psi_0(\bar c_0\mathrm{tr}((aD)^*a))\varrho_f(a+aD)\varphi^\circ`$. Here $`(aD)^*a=\bar z z\,D^*(x^*x)=0`$, and $`\psi_0(0)=1`$. Hence $`F=\omega(g)F`$, that is, $`g\in J`$. $`\square`$

**Step 4 (sharpness).** *Claim 6: $`F`$ is [sharp](../definitions/grh_is_sharp.md) for $`(b,S_0,J_0,c_F)`$.*

*Proof.* (1) By Claim B and the [normalization of the vacuum](grh_data_inner_vac_elem_vac_elem.md), $`\langle F,F\rangle=\langle\varphi^\circ,\varphi^\circ\rangle=1\ne0`$.

(2) $`F=\varrho_f(a)\varphi^\circ`$ is one of the spanning vectors of the [finite part](../definitions/grh_space_finite_part.md).

(3) Let $`A`$ be a set of finite places with $`S_0\cap A=\varnothing`$, and let $`v`$ be an archimedean Fock vector. Since $`S_0=B`$ is conjugation closed, $`B\cap(A\cup\bar A)=\varnothing`$. So $`z_w=0`$ for $`w\in A\cup\bar A`$, and every entry of $`a=zx`$ is integral at every place of $`A\cup\bar A`$. By [commutation with the integrated action](grh_proj_on_integrated.md), $`P^A`$ fixes $`\varphi^\circ`$, and the projection of a Heisenberg translate is computed as in Claim 4, we get $`P^AI(v)F=I(v)P^A\varrho_f(a)\varphi^\circ=I(v)\varrho_f(a)\varphi^\circ=I(v)F`$.

(4) Let $`g\in G_f`$ with $`g_w\in\mathrm{GL}_n(\mathcal O_w)`$ for all $`w\notin S_0`$, that is, $`g`$ lies in the [local level subgroup](../definitions/grh_local_level.md) $`K_{S_0^c}`$. If $`g\in J_0\cap K_0`$, then $`\omega(g)F=F`$ and $`\langle F,\omega(g)F\rangle=\langle F,F\rangle`$. Now suppose $`g\notin J_0\cap K_0`$, and put $`D=g^{-1}-1`$. By Claim C, $`\langle F,\omega(g)F\rangle=b(\det_fg)^{-1}\langle\varrho_f(a)\varphi^\circ,\varrho_f(ag^{-1})Y_0\rangle`$ with $`Y_0=\omega_V(1,k_g)\varphi^\circ`$. Apply Claim B with $`u=-a`$ and then the composition law. This gives $`\varrho_f(-a)\varrho_f(a)\varphi^\circ=\lambda_1\varphi^\circ`$ and $`\varrho_f(-a)\varrho_f(ag^{-1})Y_0=\lambda_2\varrho_f(aD)Y_0`$, with $`|\lambda_1|=|\lambda_2|=1`$. Hence $`\langle F,\omega(g)F\rangle=b(\det_fg)^{-1}\bar\lambda_1\lambda_2\langle\varphi^\circ,\varrho_f(aD)\omega_V(1,k_g)\varphi^\circ\rangle`$. If this were nonzero, Claim 4 would give $`y\in\Lambda`$ with $`aD+k_gy\in\Lambda`$. Writing $`Y`$ for the matrix of $`y`$, we have $`k_gy=Yg^{-1}`$. Claim 5 would then give $`g\in H\cap J\cap K_0=J_0\cap K_0`$, a contradiction. So the coefficient is $`0`$.

(5) This holds by the definition of $`c_F`$.

(6) All signs of $`S`$ are equal, so every $`I(v)F`$ is [clean](../definitions/grh_is_clean.md). $`\square`$

**Step 5 (parameters, edge, arrow).** Let $`\ell=\ell_{\kappa,e}`$ and $`\ell'=\ell_{\kappa',0}`$ be the parameter families of [the Harish-Chandra parameter indexed by a finite type](grh_is_hc_param_hc_parameter.md), in ranks $`d`$ and $`d+s`$. They are [twice the Harish-Chandra parameters](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$ and $`(\kappa',0)`$, respectively.

*Claim 7: $`\ell`$ and $`\ell'`$ [correspond](../definitions/grh_params_correspond.md) for the weights $`(0,c)`$ and signs $`1,1`$. Hence a joint harmonic Fock vector $`v`$ is an [edge](../definitions/grh_is_edge_2.md) for $`\omega^\infty_{0,c}`$ from $`e_{\ell,1}`$ to $`e_{\ell',1}`$.*

*Proof.* For each infinite place $`\tau`$, the [integer Harish-Chandra parameter](../definitions/grh_hc_parameter.md) in rank $`d`$ uses only $`\kappa(\tau,h)`$ with $`h< d`$, and $`\kappa'(\tau,h)=\kappa(\tau,h)`$ there. So $`\ell`$ is also twice the Harish-Chandra parameter of $`(\kappa',e)`$. The triple $`(\kappa',c,e)`$ is a [lift weight](../definitions/grh_is_lift_weight.md) from $`n`$ to $`m`$. Indeed, $`d< d+s`$ since $`s>d\ge1`$. For every infinite place $`\tau`$, we have $`\kappa'(\tau,h)=0`$ for $`d< h< d+s`$ and $`c(\tau)+\kappa'(\tau,d)=c(\tau)+\max(e(\tau)-c(\tau),0)=e(\tau)`$ because $`c(\tau)\le e(\tau)`$. Apply [the theta correspondence for parameters](grh_params_correspond_iff.md) with $`e_a=0`$, $`e_b=c`$, $`e_c=e`$. Since $`\ell'`$ is twice the Harish-Chandra parameter of $`(\kappa',0)`$, the families $`\ell`$ and $`\ell'`$ correspond. Both index sets are nonempty, so [the product of local joint harmonics is an edge](grh_is_edge_joint_harmonic.md). $`\square`$

Put $`\varphi=I(v)F`$, and let $`\mathcal K=\mathcal K^{S,S'}_{1,b}`$ be the [pair theta kernel](../definitions/grh_pair_theta_ker.md), whose representation is $`\omega_{1,b}`$. Let $`L:\mathcal A(S,e_{\ell,1})\to\mathcal A(S',e_{\ell',1})`$ be the [form lift](../definitions/grh_form_lift.md) with datum $`\varphi`$. By Claim D, $`1`$ has weight $`0`$ and $`b`$ has weight $`c`$, both with trivial tame characters.

*Claim 8: $`\varphi`$ is an [arrow](../definitions/grh_is_arrow.md) from $`e_{\ell,1}`$ to $`e_{\ell',1}`$ for $`\mathcal K`$.* This is argued as in Claim 1 of [the Rallis inner product formula](grh_rallis_inner_product_euler.md).

*Proof.* Let $`y_0\in\mathcal A(S,e_{\ell,1})`$. By condition 1 of the [half edge](../definitions/grh_is_half_edge.md), the source kernel is a cusp kernel of order $`0`$. So $`y_0`$ lies in $`\mathcal A^{\mathrm{rd}}(S)`$ by [forms of cusp-kernel type are rapidly decreasing](grh_gap_mem_rapid_functions.md). Apply condition 3 of the half edge with the zero polynomial vector, using only its first conclusion. The required compatibility $`\omega_{1,b}((x,1),(x',1))I(u)h=I(\omega^\infty_{0,c}(x,x')u)h`$ is [the archimedean action on integrated vectors](grh_pair_weil_integrated.md), since $`1`$ and $`b`$ have weights $`0`$ and $`c`$. So the [theta lift](../definitions/grh_space_lift.md) $`\Theta(\varphi,y_0)`$ is a form of type $`e_{\ell',1}`$ as soon as it is right invariant under an open subgroup of $`G_f(E,m)`$. By Claim 6(2), $`F`$ lies in the finite part. Hence [existence of a level](grh_exists_level_pair_weil.md) gives an open $`K'\le G_f(E,m)`$ with $`\omega_{1,b}((1,1),(1,k'))F=F`$ for $`k'\in K'`$. For such $`k'`$ and $`h`$ in the adelic unitary group of $`S'`$, [right translation of the lift](grh_lift_mul_right.md) and [commutation with finite Weil operators](grh_pair_weil_integrated_fin.md) give $`\Theta(\varphi,y_0)(h(1,k'))=\Theta(I(v)\omega_{1,b}((1,1),(1,k'))F,y_0)(h)=\Theta(\varphi,y_0)(h)`$. $`\square`$

**Step 6 (the lift is nonzero).** Write $`y\mapsto\phi_y`$ for the [linear equivalence](../definitions/grh_to_alg_form.md) $`\mathcal A(S,e_{\ell,1})\simeq\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$. Write $`\phi'`$ for the corresponding equivalence $`\mathcal A(S',e_{\ell',1})\simeq\mathcal A^{\mathrm{sm}}_{\kappa',0}(m)`$. Since $`f`$ is an algebraic form, there is $`y`$ with $`\phi_y=f`$. For $`j\in H`$, [the intertwining of right translations](grh_to_alg_form_form_rep.md) gives $`\phi_{R(j)y}=R(j)f=f=\phi_y`$, so $`R(j)y=y`$ by injectivity. In particular, $`y`$ is fixed by right translation by $`(1,j)`$ for every $`j\in J_0`$. Put $`\mathbf F=\phi'_{Ly}`$. For the standard space $`S'`$, the space $`\mathcal A^{\mathrm{sm}}_{\kappa',0}(m)`$ is the space $`\mathcal A_{(\kappa',0)}(S')`$ of [forms of weight](../definitions/grh_space_forms.md) $`(\kappa',0)`$, because the adelic point is $`1`$ and the weight representation is $`\overline\rho_{\kappa',0}\circ\iota_\infty`$.

*Claim 9: $`\mathbf F\ne0`$.*

*Proof.* Apply [the Rallis inner product formula](grh_rallis_inner_product_euler.md) with $`\gamma=0`$, $`\gamma'=c`$, the edge $`v`$ from Claim 7 (note $`2d< d+s`$), $`a=1`$, the character $`b`$, trivial tame families, $`S_0`$, $`J_0`$, $`F`$ and $`c_F`$. Here $`F`$ is sharp by Claim 6. Since $`y`$ is $`J_0`$-invariant, $`Ly=0`$ implies $`y=0`$. If $`\mathbf F=0`$, then $`Ly=0`$ by injectivity of $`\phi'`$, so $`y=0`$ and $`f=\phi_y=0`$, contrary to $`f\ne0`$. $`\square`$

**Step 7 (sphericity).** *Claim 10: let $`w`$ be a finite place with $`f`$ right $`K_w`$-invariant. Then $`P^{\{w\}}\varphi=\varphi`$, and $`\mathbf F`$ is right $`K'_w`$-invariant.*

*Proof.* $`K_w\le H`$, so $`w\notin B=S_0`$ by Claim 2(ii), and Claim 6(3) with $`A=\{w\}`$ gives $`P^{\{w\}}\varphi=\varphi`$. Let $`k\in K'_w`$. By [the intertwining of right translations](grh_to_alg_form_form_rep.md) and [equivariance of the form lift](grh_form_rep_form_lift.md), we get $`R(k)\mathbf F=\phi'_{R(k)Ly}`$ and $`R(k)Ly=L_{\omega_{1,b}((1,1),(1,k))\varphi}(y)`$. Now apply [scalar action on projection-fixed vectors](grh_pair_weil_eq_smul_of_proj_on_eq.md) with $`A=\{w\}`$, first element $`1`$ and second element $`k\in K'_0`$, which is trivial outside $`\{w,\bar w\}`$. It gives $`\omega_{1,b}((1,1),(1,k))\varphi=1(\det_fk)\,b(1)^{-1}\varphi=\varphi`$. Hence $`R(k)\mathbf F=\mathbf F`$. $`\square`$

**Step 8 (Hecke eigenvalues of the lift).** Fix $`w`$ with $`f`$ right $`K_w`$-invariant and $`\bar w\ne w`$, and let $`f`$ [have Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`P`$ at $`w`$. So there is $`t:\mathbb N\to\mathbb C`$ with $`P=P_{q,d,t}=\sum_{j\le d}(-1)^jq^{\binom j2}t_jX^{d-j}`$ and $`T_{w,j}f=t_jf`$ for all $`j`$, where $`q=q_w`$. Put $`p_t(X)=\sum_{i=0}^d(-X)^iq^{\binom i2}t_i`$. Let $`\xi=[\varpi_w]_w`$, $`u=\upsilon(\xi)`$ and $`\beta_0=b(\xi/\bar\xi)`$, which are complex numbers of modulus $`1`$. Put

```math
\alpha=\sqrt q^{\,d}u^{-d},\qquad\beta=\sqrt q^{\,d+s}\beta_0u^{-(d+s)},\qquad g(X)=\prod_{l< s}(1-q^l\alpha X)\,p_t\!\left(\frac{q^s\alpha}{\beta}X\right),
```

that is, $`g(X)=\prod_{l< s}(1-q^l\alpha X)\,p_t(q^s\alpha X/\beta)`$, the [trivial Hecke polynomial](../definitions/grh_trivial_hecke.md) times a rescaled $`p_t`$. Here $`\alpha`$ and $`\beta`$ are the [Frobenius values](../definitions/grh_frob_value.md) of $`1`$ in rank $`d`$ and of $`b`$ in rank $`d+s`$; note $`1(\xi/\bar\xi)=1`$.

*Claim 11: there is $`t':\mathbb N\to\mathbb C`$ such that $`\mathbf F`$ has Hecke polynomial $`Q=P_{q,d+s,t'}`$ at $`w`$. Moreover $`p_{t'}(X)=g(X)`$ for all $`X\in\mathbb C`$, and $`Q`$ is monic of degree $`d+s`$.*

*Proof.* By [spherical vectors with prescribed eigenvalues](grh_is_spherical_with_of_hecke_split.md), $`f=\phi_y`$ is [spherical](../definitions/grh_is_spherical_with.md) at $`w`$ with Hecke eigenvalues $`p_t`$ for the right regular representation. By [the algebraic-form correspondence](grh_is_spherical_with_to_alg_form_iff.md), the same holds for $`y`$ and finite right translation on $`\mathcal A(S,e_{\ell,1})`$. Next apply [the spherical Hecke transfer](grh_is_spherical_with_form_lift.md) with $`r=d`$, target rank $`d+s=d+k`$ for $`k=s`$, the characters $`1`$ and $`b`$, and the place $`w\ne\bar w`$. Its remaining hypotheses hold as follows. The base change of $`1`$ is trivial. The base change of $`b`$ is unramified at $`w`$ by [unramifiedness of base change](grh_char_unramified_at.md), since $`\psi_w=\psi_{\bar w}=1`$. We have $`P^{\{w\}}\varphi=\varphi`$ by Claim 10, and $`\varphi`$ is an arrow by Claim 8. The transfer shows that $`Ly`$ is spherical at $`w`$ with Hecke eigenvalues $`g`$. By the algebraic-form correspondence in rank $`d+s`$, so is $`\mathbf F`$. [Common Hecke scalars](grh_exists_hecke_split_eq_smul.md) give $`t'`$ with $`T_{w,i}\mathbf F=t'_i\mathbf F`$ for all $`i`$. Together with Claim 10, this says that $`\mathbf F`$ has Hecke polynomial $`Q=P_{q,d+s,t'}`$ at $`w`$. By the first cited lemma, applied again, $`\mathcal H_w(X)\mathbf F=p_{t'}(X)\mathbf F`$. Since also $`\mathcal H_w(X)\mathbf F=g(X)\mathbf F`$ and $`\mathbf F\ne0`$ (Claim 9), we get $`p_{t'}=g`$. For monicity, recall the [local Hecke operator](../definitions/grh_hecke_gl.md). The double coset of level $`0`$ is $`\mathrm{GL}_{d+s}(\mathcal O_w)`$ itself, and the only coset of $`\mathrm{GL}_{d+s}(\mathcal O_w)`$ meeting it is the trivial one. So $`T_{w,0}\mathbf F=\mathbf F(\cdot\,\iota_w(\tilde q))`$ with $`\tilde q\in\mathrm{GL}_{d+s}(\mathcal O_w)`$. The element $`\iota_w(\tilde q)`$ is integral, with integral inverse, at $`w`$ and $`\bar w`$, and trivial elsewhere, so it lies in $`K'_w`$. By Claim 10, $`T_{w,0}\mathbf F=\mathbf F`$. Hence $`t'_0=1`$, and the coefficient of $`X^{d+s}`$ in $`Q`$ is $`t'_0=1`$. $`\square`$

**Step 9 (the polynomial identity).** *Claim 12: $`Q^{[h_{s,s}(w)]}=P\prod_{l< s}(X-h_{d+s,s-l}(w))`$.*

*Proof.* By the definition of the [algebraic Hecke character](../definitions/grh_has_weight_to_algebraic.md), $`h_{k,j}(w)=\theta_{k,j}(\xi)=\beta_0u^{-k}(\sqrt{|\xi|_{\mathbb A_f}})^{2j-k}`$. With the normalized absolute value, $`|\xi|_{\mathbb A_f}=q^{-1}`$. Hence $`h_{k,j}(w)=\beta_0u^{-k}\sqrt q^{\,k-2j}`$. Put $`h=h_{s,s}(w)=\beta_0u^{-s}\sqrt q^{\,-s}\ne0`$. Then

```math
\frac{q^s\alpha h}{\beta}=\frac{\sqrt q^{\,2s+d-s}\beta_0u^{-d-s}}{\sqrt q^{\,d+s}\beta_0u^{-d-s}}=1,\qquad q^l\alpha h=\beta_0u^{-(d+s)}\sqrt q^{\,d-s+2l}=h_{d+s,s-l}(w)\quad(0\le l< s),
```

where the second identity uses $`k-2j=(d+s)-2(s-l)=d-s+2l`$. Let $`x\in\mathbb C\setminus\{0\}`$ and $`r=x/h\ne0`$. Since $`Q`$ has degree $`d+s`$ (Claim 11), the definition of $`Q^{[h]}`$ gives $`Q^{[h]}(hr)=\sum_ia_ih^{d+s-i}h^ir^i=h^{d+s}Q(r)`$. By [the reciprocity of the two normalisations](grh_eval_hecke_poly.md), $`Q(r)=r^{d+s}p_{t'}(1/r)`$ and $`P(x)=x^dp_t(1/x)`$. Using $`p_{t'}=g`$, $`h/x=1/r`$ and the two identities above,

```math
Q^{[h]}(x)=x^{d+s}\prod_{l< s}\Bigl(1-\frac{q^l\alpha h}{x}\Bigr)p_t\Bigl(\frac{q^s\alpha h}{\beta x}\Bigr)=\prod_{l< s}\bigl(x-h_{d+s,s-l}(w)\bigr)\cdot x^dp_t(1/x)=P(x)\prod_{l< s}\bigl(x-h_{d+s,s-l}(w)\bigr).
```

The two polynomials agree at infinitely many points, so they are equal. $`\square`$

**Conclusion.** $`\mathbf F`$ is a nonzero form of weight $`(\kappa',0)`$ on $`I_{d+s}`$ (Step 6 and Claim 9). For every finite place $`w`$ at which $`f`$ is right $`K_w`$-invariant, $`\mathbf F`$ is right $`K'_w`$-invariant (Claim 10). If moreover $`\bar w\ne w`$ and $`f`$ has Hecke polynomial $`P`$ at $`w`$, then $`\mathbf F`$ has Hecke polynomial $`Q`$ at $`w`$ (Claim 11), and $`Q^{[h_{s,s}(w)]}=P\prod_{l=0}^{s-1}(X-h_{d+s,s-l}(w))`$ (Claim 12). $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/EvenRank/ThetaLift.lean#L26-L91)

```lean
lemma exists_theta_lift_heckePoly {E n} [Field E] [CMType E] [WeilData E] [Fintype n] [Nonempty n]
  {κ κ' e s c}
  {b : AutChar E} (hb : b.HasWeight c 1) (hc : c ≤ e) (hκ : κ' = fun v h ↦ ite (h < card n) (κ v h)
  (ite (h = card n) (e v - c v).toNat 0)) (f : AlgForm n κ e) (h₀ : f.1 ≠ 0) (hs : card n < s) : ∃ F
  ∈ (stdSpace E (Fin (card n + s))).forms (κ', 0), F ≠ 0 ∧ ∀ {w}, f.1 ∈ sphericalAt
  (rightRegular ℂ ..) w → F ∈ sphericalAt (rightRegular ℂ ..) w ∧ ∀ {hw P}, HasHeckePolyAt f.1 w hw
  P → ∃ Q, HasHeckePolyAt F w hw Q ∧ Q.scaleRoots (heckeCoeff (hb.toAlgebraic s s).1.1 ∅ w) =
  P * ∏ l : Fin s, (X - C (heckeCoeff (hb.toAlgebraic (card n + s) (s - l)).1.1 ∅ w)) := by
```
