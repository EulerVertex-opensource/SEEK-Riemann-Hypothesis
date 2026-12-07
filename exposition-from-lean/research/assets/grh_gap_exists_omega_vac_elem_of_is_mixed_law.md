---
type: lemma
title: "Mixed-law maps on the transformed vacuum are Gaussian multiples of the vacuum"
status: draft
source:
  kind: note
depends_on: [grh_gap_omega_proj_real_of_is_mixed_law, grh_data_inner_vac_elem_smul_vac_elem, grh_proj_real_vac_elem, grh_fin_heis_op_vac_elem, grh_map_proj_on_eq_const, grh_mem_std_lattice_iff_psi0, grh_star_dot_fin_frame_vector, grh_space_omega_u3f1, grh_integrated_fin_heis_op]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_frame_at, grh_is_ortho_integral, grh_u1d4ae, grh_space_u3f1, grh_adelic_heis, grh_space_omega, grh_vac_elem, grh_vacuum_fn, grh_fin_heis_op, grh_semichar, grh_fin_vec_2, grh_real_vec_2, grh_proj_real, grh_proj_on, grh_integrated, grh_std_lattice_2, grh_std_lattice_psi0, grh_std_add_char, grh_fin_frame_vector, grh_g_mat, grh_std_form_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.IsAdapted.exists_omega_vacElem_of_isMixedLaw"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "491-500"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`V`$ and $`V_0`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) with adelic frames $`\tilde\ell,\tilde k,\tilde\iota`$. Let $`T\colon\mathbb A_E^p\to\mathcal L(\mathcal S(V),\mathcal S(V_0))`$ be a family of bounded complex-linear maps between the [adelic Banach spaces](../definitions/grh_u1d4ae.md) that obeys the law of a mixed model: for all $`x\in\mathbb A_E^p`$, all adelic vectors $`y`$ of $`V`$ and all $`f\in\mathcal S(V)`$,
```math
T(x)\bigl(\varrho_V(y)f\bigr)=\beta_1(2x+a,\,b)\;\varrho_{V_0}(w)\bigl(T(x+a)f\bigr),
```
where $`a,b\in\mathbb A_E^p`$ and the adelic vector $`w`$ of $`V_0`$ are the coordinates of $`y`$ with respect to the adelic frames of $`D`$, so that $`y=\tilde\ell a+\tilde\iota w+\tilde kb`$, the operators $`\varrho_V(y)`$ and $`\varrho_{V_0}(w)`$ are the [Heisenberg operators](../definitions/grh_space_u3f1.md), and $`\beta_1`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,1}`$ on $`\mathbb A_E^p`$ with all signs $`1`$. Let $`g\in G(E,s)`$ (the [adelic unitary group](../definitions/grh_g.md)) and $`t\in\mathrm{GL}_p(\mathbb A_E)`$ be such that the [adelic frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(g,t)`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md).

Then there is $`c\in\mathbb C`$ such that for every $`x\in\mathbb A_E^p`$,
```math
T(x)\bigl(\omega_V(g)\varphi^\circ_V\bigr)=c\,\bigl|\varphi^\circ_{\mathbb A}(t^*x)\bigr|^2\,\varphi^\circ_{V_0},
```
where $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md), $`\varphi^\circ_V`$ and $`\varphi^\circ_{V_0}`$ are the [vacuum elements](../definitions/grh_vac_elem.md) of $`\mathcal S(V)`$ and $`\mathcal S(V_0)`$, $`t^*`$ is the conjugate transpose of $`t`$, and $`\varphi^\circ_{\mathbb A}`$ is the [vacuum function](../definitions/grh_vacuum_fn.md) on $`\mathbb A_E^p`$.

## Proof

**Step 0 (notation and standing facts).** Write $`R=\mathbb A_{E,f}`$, $`\widehat{\mathcal O}=\widehat{\mathcal O}_E\subseteq R`$, and $`c\mapsto\bar c`$ for the involution of $`\mathbb A_E`$ (complex conjugation at the infinite places, the involution induced by CM conjugation at the finite places); $`M^*`$ is the conjugate transpose of an adelic matrix. For vectors $`u,v`$ over $`R`$ with the same finite index set, $`u^*\cdot v=\sum_i\bar u_iv_i`$. Let $`\alpha\in R^\times`$ and $`j\in E`$ be the parameters of the Weil data, and $`\psi_0(u)=\psi_f(j\alpha\bar\alpha\,u)`$ the [additive character](../definitions/grh_std_lattice_psi0.md) of $`R`$. For $`v\in R^k`$, $`\lambda_f(v)\in\mathbb A_E^k`$ is the [finite vector](../definitions/grh_fin_vec_2.md) with coordinates $`(0,\alpha v_i)`$, and for $`a\in\mathbb C^{V_E^\infty\times k}`$, $`\lambda_\infty(a)`$ is the [archimedean scaling](../definitions/grh_real_vec_2.md), with coordinates $`\bigl((a(w,i)/\sqrt{2\pi\mathrm{Im}\Phi_w(j)})_w,0\bigr)`$. Both maps are additive. For every adelic matrix $`M`$ and every $`v`$ over $`R`$, $`M\lambda_f(v)=\lambda_f(M_fv)`$, where $`M_f`$ is the entrywise finite component: the archimedean part of $`\lambda_f(v)`$ is zero and products of adeles are taken componentwise.

Recall the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f(v)=\mathrm{sc}(v)\,\varrho(\lambda_f(v))`$ with [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}(v)=\psi_f(\tfrac{c_0j}{2}\alpha\bar\alpha\,v^*\cdot v)`$. The formula for $`\mathrm{sc}`$ is the same on $`\mathcal S(V)`$ and on $`\mathcal S(V_0)`$ and depends only on $`v^*\cdot v`$; in particular $`\mathrm{sc}(v)=\psi_f(0)=1`$ when $`v^*\cdot v=0`$.

For the all-positive adelic Heisenberg datum on $`\mathbb A_E^p`$ the standard form is the identity, so $`\beta_1(X,Y)=\psi_E(\iota(j/2)\,Y^*X)`$ with $`\psi_E`$ the [standard adelic character](../definitions/grh_std_add_char.md) (see the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md)). Hence $`\beta_1(X,0)=\psi_E(0)=1`$. On $`\mathcal S(V_0)`$ the [Heisenberg operator](../definitions/grh_space_u3f1.md) $`\varrho_{V_0}(0)`$ is the identity, since $`(\varrho_{V_0}(0)c)(x)=\beta(0,x)c(x)=\psi_E(0)c(x)=c(x)`$.

Let $`F=\mathrm{fr}_D(g,t)=\mathrm{mat}(g^{-1})[\tilde\ell(t^{-1})^*\mid\tilde kt\mid\tilde\iota]`$ be the [adelic frame](../definitions/grh_frame_at.md) and $`F_f`$ its finite part, so that the [finite frame vector](../definitions/grh_fin_frame_vector.md) is $`\mathrm{fr}(a,w,b):=\mathrm{fr}_{D,f}(g,t)(a,w,b)=F_f(a\oplus b\oplus w)`$. For $`z\in R^p`$ put $`\hat z=(t^{-1})^*\lambda_f(z)\in\mathbb A_E^p`$; the map $`z\mapsto\hat z`$ is additive. Finally put

```math
u=\omega_V(g)\varphi^\circ_V\in\mathcal S(V),\qquad c=\bigl\langle\varphi^\circ_{V_0},\,T(0)u\bigr\rangle_{V_0}\in\mathbb C,
```

where $`\langle h,k\rangle_{V_0}=\int\bar hk\,d\mu`$ is the pairing of $`\mathcal S(V_0)`$ used in [the vacuum-coefficient identity](grh_data_inner_vac_elem_smul_vac_elem.md). The number $`c`$ does not depend on $`x`$; we show that it is the required constant.

**Claim 0 (uniqueness of frame coordinates).** If $`\tilde\ell A+\tilde\iota W+\tilde kB=\tilde\ell A'+\tilde\iota W'+\tilde kB'`$ with $`A,A',B,B'\in\mathbb A_E^p`$ and $`W,W'\in\mathbb A_E^{n_0}`$, then $`A=A'`$, $`W=W'`$, $`B=B'`$. Consequently, for $`Y=\tilde\ell A+\tilde\iota W+\tilde kB`$ the coordinates of $`Y`$ in the mixed law are $`(A,W,B)`$.

*Proof.* Let $`J,J_0`$ be the matrices of $`V,V_0`$, with adelic points $`x_V,x_{V_0}`$, and $`l,k,i`$ the matrices of the [splitting](../definitions/grh_splitting.md), so $`\tilde\ell=x_V^{-1}\iota(l)`$, $`\tilde k=x_V^{-1}\iota(k)`$, $`\tilde\iota=x_V^{-1}\iota(i)x_{V_0}`$. From $`x_V^*\iota(J)x_V=J_{s,\mathbb A}`$, with $`J_{s,\mathbb A}`$ Hermitian and $`x_V`$ invertible, $`\iota(J)`$ is Hermitian; since $`\iota`$ is injective and commutes with the involutions (for a CM type, $`\Phi_w(\bar e)=\overline{\Phi_w(e)}`$), $`J^*=J`$. Then the splitting relations $`l^*Jl=k^*Jk=0`$, $`l^*Jk=1`$, $`i^*Jk=i^*Jl=0`$, $`i^*Ji=J_0`$ give also $`k^*Jl=(l^*Jk)^*=1`$ and $`l^*Ji=k^*Ji=0`$. Put $`M=[\tilde\ell\mid\tilde k\mid\tilde\iota]`$. Since $`x_V^{-*}J_{s,\mathbb A}x_V^{-1}=\iota(J)`$,

```math
M^*J_{s,\mathbb A}M=\begin{pmatrix}0&1&0\\1&0&0\\0&0&x_{V_0}^*\iota(J_0)x_{V_0}\end{pmatrix}=\begin{pmatrix}0&1&0\\1&0&0\\0&0&J_{s_0,\mathbb A}\end{pmatrix}=:G .
```

$`G^2=1`$ because $`J_{s_0,\mathbb A}^2=1`$ (its entries are $`\pm1`$ at infinity and $`1`$ at the finite places). So $`GM^*J_{s,\mathbb A}`$ is a left inverse of $`M`$, $`M`$ is injective, and the decomposition is unique. $`\square`$

**Claim 1 (the mixed law on frame vectors).** For every $`X\in\mathbb A_E^p`$, all $`a,b\in R^p`$, $`w\in R^{n_0}`$ and every $`h\in\mathcal S(V)`$,

```math
T(X)\,\omega_V(g)\,\varrho_V\bigl(\lambda_f(\mathrm{fr}(a,w,b))\bigr)h=\beta_1\bigl(2X+\hat a,\;t\lambda_f(b)\bigr)\,\varrho_{V_0}(\lambda_f(w))\,T(X+\hat a)\,\omega_V(g)h .
```

Moreover (i) if $`b=0`$ the factor $`\beta_1`$ equals $`1`$; (ii) if $`X=\hat z`$ with $`z\in R^p`$ and $`a=0`$, it equals $`\psi_0(b^*\cdot z)`$.

*Proof.* By Step 0, $`\lambda_f(\mathrm{fr}(a,w,b))=F\lambda_f(a\oplus b\oplus w)`$. By [the commutation of the Weil and Heisenberg operators](grh_space_omega_u3f1.md), $`\omega_V(g)\varrho_V(F\lambda_f(a\oplus b\oplus w))h=\varrho_V(Y)\,\omega_V(g)h`$ with $`Y=\mathrm{mat}(g)F\lambda_f(a\oplus b\oplus w)`$. As $`\mathrm{mat}(g)\mathrm{mat}(g^{-1})=1`$,

```math
Y=\tilde\ell\,(t^{-1})^*\lambda_f(a)+\tilde k\,t\lambda_f(b)+\tilde\iota\,\lambda_f(w),
```

so by Claim 0 its coordinates are $`(\hat a,\lambda_f(w),t\lambda_f(b))`$. The mixed law at the point $`X`$, applied to $`Y`$ and $`\omega_V(g)h`$, gives the displayed identity, since $`X+(X+\hat a)=2X+\hat a`$. (i) is $`\beta_1(\cdot,0)=1`$. For (ii), $`2\hat z=(t^{-1})^*\lambda_f(2z)`$ and $`t^*(t^{-1})^*=(t^{-1}t)^*=1`$, so

```math
\beta_1\bigl(2\hat z,t\lambda_f(b)\bigr)=\psi_E\bigl(\iota(j/2)\,\lambda_f(b)^*\lambda_f(2z)\bigr).
```

The adele $`\lambda_f(b)^*\lambda_f(2z)`$ has archimedean part $`0`$ and finite part $`2\alpha\bar\alpha\,b^*\cdot z`$, so the value is $`\psi_f(j\alpha\bar\alpha\,b^*\cdot z)=\psi_0(b^*\cdot z)`$. $`\square`$

**Claim 2 (integral frame vectors).** If $`a,b\in\widehat{\mathcal O}^p`$ and $`w\in\widehat{\mathcal O}^{n_0}`$, then $`\mathrm{fr}(a,w,b)\in\widehat{\mathcal O}^n`$, and hence $`\varrho_f(\mathrm{fr}(a,w,b))\varphi^\circ_V=\varphi^\circ_V`$.

*Proof.* By hypothesis $`F`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md), so every entry of $`F_f`$ lies in $`\widehat{\mathcal O}`$, and $`F_f`$ maps integral vectors to integral vectors. The second assertion is [the invariance of the vacuum under integral finite Heisenberg operators](grh_fin_heis_op_vac_elem.md). $`\square`$

**Claim 3 (finite points).** For every $`z\in R^p`$,

```math
T(\hat z)\,u=\mathbf 1_{\widehat{\mathcal O}^p}(z)\;P^{\Sigma_f}_{V_0}\bigl(T(0)u\bigr),
```

where $`P^{\Sigma_f}_{V_0}`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md) for the set $`\Sigma_f`$ of all finite places (whose conjugation closure is $`\Sigma_f`$, with idempotent $`e=1`$).

*Proof.* First let $`z\in\widehat{\mathcal O}^p`$. Fix $`y\in\widehat{\mathcal O}^{n_0}`$ and put $`v=\mathrm{fr}(-z,y,0)`$. By Claim 2, $`\varrho_f(v)\varphi^\circ_V=\varphi^\circ_V`$. By [the star-dot identity for frame vectors](grh_star_dot_fin_frame_vector.md), $`v^*\cdot v=(-z)^*\cdot0+0^*\cdot(-z)+y^*\cdot y=y^*\cdot y`$, so $`\mathrm{sc}_V(v)=\mathrm{sc}_{V_0}(y)`$. By linearity of $`T(\hat z)`$ and $`\omega_V(g)`$ and Claim 1(i) with $`X=\hat z`$, $`(a,w,b)=(-z,y,0)`$,

```math
T(\hat z)u=\mathrm{sc}_V(v)\,T(\hat z)\,\omega_V(g)\,\varrho_V(\lambda_f(v))\varphi^\circ_V=\mathrm{sc}_{V_0}(y)\,\varrho_{V_0}(\lambda_f(y))\,T(\hat z-\hat z)\,u=\varrho_f^{V_0}(y)\,\bigl(T(0)u\bigr).
```

This holds for every $`y\in\widehat{\mathcal O}^{n_0}`$, so [the averaging of a constant image](grh_map_proj_on_eq_const.md), for $`V_0`$ with $`S=\Sigma_f`$ (so $`e_S=1`$), $`L`$ the identity of $`\mathcal S(V_0)`$, $`f=T(0)u`$ and the constant $`T(\hat z)u`$, gives $`P^{\Sigma_f}_{V_0}(T(0)u)=T(\hat z)u`$.

Now let $`z\notin\widehat{\mathcal O}^p`$, and suppose $`T(\hat z)u\ne0`$. Take $`b\in\widehat{\mathcal O}^p`$ and put $`v=\mathrm{fr}(0,0,b)`$. By Claim 2, $`\varrho_f(v)\varphi^\circ_V=\varphi^\circ_V`$; by the star-dot identity $`v^*\cdot v=0`$, so $`\mathrm{sc}_V(v)=1`$. Claim 1(ii) with $`X=\hat z`$, $`(a,w,b)=(0,0,b)`$, and $`\varrho_{V_0}(0)=1`$, give

```math
T(\hat z)u=T(\hat z)\,\omega_V(g)\,\varrho_V(\lambda_f(v))\varphi^\circ_V=\psi_0(b^*\cdot z)\,T(\hat z)u .
```

Hence $`\psi_0(\sum_i\bar b_iz_i)=1`$ for every $`b\in\widehat{\mathcal O}^p`$, and [the lattice-duality criterion](grh_mem_std_lattice_iff_psi0.md) gives $`z\in\widehat{\mathcal O}^p`$, a contradiction. So $`T(\hat z)u=0`$, which is the claim in this case. $`\square`$

**Step 4 (decomposition of $`x`$).** Fix $`x\in\mathbb A_E^p`$ and put $`X=t^*x`$. Define $`a\in\mathbb C^{V_E^\infty\times p}`$ and $`z\in R^p`$ by $`a(w,i)=\sqrt{2\pi\mathrm{Im}\Phi_w(j)}\,X_{i,w}`$ and $`z_i=\alpha^{-1}X_{i,f}`$. Then $`\lambda_\infty(a)+\lambda_f(z)=X`$, and since $`(t^{-1})^*t^*=(tt^{-1})^*=1`$,

```math
x=(t^{-1})^*\lambda_\infty(a)+\hat z .
```

Write $`x_a=(t^{-1})^*\lambda_\infty(a)`$.

**Step 5 (removing the finite part of $`x`$).** Put $`v_0=\mathrm{fr}(z,0,0)`$ and $`h_0=\varrho_f(v_0)\varphi^\circ_V`$. By the star-dot identity $`v_0^*\cdot v_0=0`$, so $`\mathrm{sc}(v_0)=1`$ and $`h_0=\varrho_V(\lambda_f(v_0))\varphi^\circ_V`$. Claim 1(i) with $`(a,w,b)=(z,0,0)`$, at the points $`X=x_a`$ and $`X=0`$, and $`\varrho_{V_0}(0)=1`$, give

```math
T(x_a)\,\omega_V(g)h_0=T(x_a+\hat z)\,u=T(x)\,u,\qquad T(0)\,\omega_V(g)h_0=T(\hat z)\,u .
```

The [real vacuum projection](../definitions/grh_proj_real.md) is $`P^\infty_V=I_V(\varphi^\circ_\varepsilon)`$, the [integrated archimedean action](../definitions/grh_integrated.md) of the Gaussian vacuum vector. By [the commutation of the integrated action with finite Heisenberg operators](grh_integrated_fin_heis_op.md) and [the invariance of the vacuum under the real projection](grh_proj_real_vac_elem.md),

```math
P^\infty_Vh_0=\varrho_f(v_0)\bigl(P^\infty_V\varphi^\circ_V\bigr)=\varrho_f(v_0)\varphi^\circ_V=h_0 .
```

Hence [the mixed law at real points](grh_gap_omega_proj_real_of_is_mixed_law.md), applied to $`a`$ and $`f=h_0`$, reads

```math
T(x_a)\,\omega_V(g)h_0=\exp\Bigl(-\sum_{q}|a_q|^2\Bigr)\,P^\infty_{V_0}\bigl(T(0)\,\omega_V(g)h_0\bigr).
```

Substituting the two identities above,

```math
T(x)\,u=\exp\Bigl(-\sum_{q}|a_q|^2\Bigr)\,P^\infty_{V_0}\bigl(T(\hat z)\,u\bigr).
```

**Step 6 (the vacuum coefficient).** By Claim 3 and linearity of $`P^\infty_{V_0}`$,

```math
T(x)\,u=\exp\Bigl(-\sum_{q}|a_q|^2\Bigr)\,\mathbf 1_{\widehat{\mathcal O}^p}(z)\;P^\infty_{V_0}\bigl(P^{\Sigma_f}_{V_0}(T(0)u)\bigr)=\exp\Bigl(-\sum_{q}|a_q|^2\Bigr)\,\mathbf 1_{\widehat{\mathcal O}^p}(z)\;c\,\varphi^\circ_{V_0},
```

by [the vacuum-coefficient identity](grh_data_inner_vac_elem_smul_vac_elem.md) $`\langle\varphi^\circ_{V_0},f'\rangle_{V_0}\varphi^\circ_{V_0}=P^\infty_{V_0}(P^{\Sigma_f}_{V_0}f')`$ for $`V_0`$ and $`f'=T(0)u`$.

**Step 7 (the Gaussian factor).** By the definition of the [vacuum function](../definitions/grh_vacuum_fn.md), at $`X=t^*x`$,

```math
\varphi^\circ_{\mathbb A}(X)=\exp\Bigl(-\sum_{i\in p}\sum_{w}\pi\mathrm{Im}(\Phi_w(j))\,|X_{i,w}|^2\Bigr)\cdot\begin{cases}\psi_f\bigl(\iota_f(c_0j/2)\,\sum_i\bar X_{i,f}X_{i,f}\bigr),&\alpha^{-1}X_{i,f}\in\widehat{\mathcal O}\ \forall i,\\0,&\text{otherwise.}\end{cases}
```

Here $`\pi\mathrm{Im}(\Phi_w(j))|X_{i,w}|^2=\tfrac12|a(w,i)|^2`$ and $`\alpha^{-1}X_{i,f}=z_i`$. The Gaussian factor is a positive real number and $`|\psi_f|=1`$, so

```math
\bigl|\varphi^\circ_{\mathbb A}(t^*x)\bigr|^2=\exp\Bigl(-\sum_{q}|a_q|^2\Bigr)\,\mathbf 1_{\widehat{\mathcal O}^p}(z).
```

**Conclusion.** Steps 6 and 7 give $`T(x)\bigl(\omega_V(g)\varphi^\circ_V\bigr)=c\,|\varphi^\circ_{\mathbb A}(t^*x)|^2\,\varphi^\circ_{V_0}`$ for every $`x\in\mathbb A_E^p`$, with the constant $`c=\langle\varphi^\circ_{V_0},T(0)(\omega_V(g)\varphi^\circ_V)\rangle_{V_0}`$ independent of $`x`$. $`\blacksquare`$

## Formalization

```lean
lemma IsAdapted.exists_omega_vacElem_of_isMixedLaw : ∃ c : ℂ, ∀ x, T x (V.ω g V.vacElem) =
  (c * ‖vacuumFn (t.1ᴴ *ᵥ x)‖ ^ 2) • V₀.vacElem :=
```
