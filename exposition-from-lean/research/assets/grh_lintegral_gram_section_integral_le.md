---
type: lemma
title: "Schur bound read along the Gram section near a bounded open-cell point"
status: draft
source:
  kind: note
depends_on: [grh_differentiable_at_section_matrix_uncurry, grh_le_lintegral_of_gram_section, grh_lintegral_mul_le_of_frame_matrix_le, grh_gram_section_eventually_eq, grh_differentiable_at_section_matrix, grh_is_open_open_cell, grh_norm_embed_h_mul, grh_is_unimodular_haar_bessel_haar0, grh_real_frame_gram_gram_section, grh_real_frame_gram_mul_invariant, grh_enorm_integral_bessel_s_mul, grh_open_cell_const_pos, grh_frame_gram_inv_mul_mul, grh_bessel_u0_sup_bessel_h_le_bessel_s, grh_to_bessel_h_mem]
uses_definitions: [grh_shape_r, grh_shape_n, grh_shape_k, grh_shape_frame_mat, grh_has_schur_bound, grh_gram_disc_real, grh_shape_open_cell, grh_corner_defect, grh_gram_section, grh_embed_h, grh_open_cell_const, grh_haar_u, grh_bessel_haar0, grh_section_matrix, grh_inv_corner, grh_real_frame_gram, grh_frame_matrix, grh_bessel_u, grh_bessel_quot_measure, grh_is_bessel_function, grh_has_cutoff, grh_shape_j1, grh_diag_last, grh_frame_cols, grh_dual_frame_cols, grh_section_coeff, grh_section_frame, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "lintegral_gramSection_integral_le"
  module: "New.RealPlace.SobolevCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/SobolevCell.lean"
  lines: "62-134"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with [rank](../definitions/grh_shape_r.md) $`r`$, $`n=\varrho+1`$ [frame vectors](../definitions/grh_shape_n.md) and $`k=|\kappa|`$ [indices](../definitions/grh_shape_k.md). Let $`G_1`$ be the complex unitary group of the full Hermitian space with its Haar measure $`\mu=\mu_{J_{T_1}}`$ (the [Cayley-chart measure](../definitions/grh_haar_u.md)), write $`\mathsf U`$ for the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) and let $`\mathsf U^0`$ be its subgroup fixing every frame vector $`e_1,\dots,e_\varrho,z`$, with its [measure](../definitions/grh_bessel_haar0.md) $`\nu_0`$, and let $`\lambda=\mu_{1_\kappa}`$ be the [Cayley-chart measure](../definitions/grh_haar_u.md) on the unitary group $`U(1_\kappa)`$ of the identity form on $`\mathbb C^\kappa`$. For a matrix or a group element, $`\|\cdot\|`$ is the operator norm of the underlying matrix on the Euclidean coordinate space. Write $`\mathfrak d_1`$ for the [real Gram discriminant](../definitions/grh_gram_disc_real.md), $`\mathbb D_{\mathfrak s}`$ for the [open cell](../definitions/grh_shape_open_cell.md), $`\delta`$ for the [corner defect](../definitions/grh_corner_defect.md), $`\gamma_Z`$ for the [Gram section](../definitions/grh_gram_section.md), $`\iota_{\mathfrak s,1}`$ for the [embedding](../definitions/grh_embed_h.md) of $`U(1_\kappa)`$, and $`c_{G,\mathfrak s}`$ for the [open-cell constant](../definitions/grh_open_cell_const.md).

Let $`I`$ be a finite index set, $`P,c\in\mathbb R`$, $`D\in[0,\infty]`$, $`\pi\colon U(1_\kappa)\to U(I)`$ a monoid homomorphism, $`F\colon G_1\to\mathbb C^I`$, and $`Z`$ a [complex](../definitions/grh_shape_frame_mat.md) $`n\times n`$ frame matrix. Assume:

- $`8r\le P`$;
- $`F`$ [has Schur bounds](../definitions/grh_has_schur_bound.md) with constants $`P`$ and $`D`$ for $`\pi`$;
- $`0< c`$;
- for every frame matrix $`Y`$ with $`\|Y-Z\|<(P^6)^{-1}`$: $`c\le\mathfrak d_1(Y)`$, $`Y\in\mathbb D_{\mathfrak s}`$, $`\|Y^{-1}\|\le P`$, $`\|Y\|\le P`$ and $`\bigl(\sqrt{\delta(Y)}\bigr)^{-1}\le P`$.

Let $`\varphi\colon G_1\to\mathbb C`$ be measurable and $`\mu`$-integrable, with $`\|y\|\le P^{20}`$ whenever $`\varphi(y)\ne0`$. Then, with $`\omega=(\omega_1,\omega_2)\in U(1_\kappa)\times\mathsf U^0`$,
```math
c_{G,\mathfrak s}\,c^{k-1}\int_{\{\omega:\ \|\omega_2\|\le P^{20}\}}\Bigl\|\int_{G_1}\varphi(y)\,F\bigl(\gamma_Z\,(\omega_2\,\iota_{\mathfrak s,1}(\omega_1))^{-1}y\bigr)\,d\mu(y)\Bigr\|^2\,d(\lambda\otimes\nu_0)(\omega)\le P^{2000n^2}\,D\int_{G_1}|\varphi(y)|^2\,d\mu(y),
```
an inequality in $`[0,\infty]`$, where the scalar factors $`c_{G,\mathfrak s}c^{k-1}`$ and $`P^{2000n^2}`$ are read as $`\max(\cdot,0)`$, $`k-1`$ is natural-number subtraction, and the inner integral is the Bochner integral, as in items 7 and 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Throughout, $`J`$ is the full basis index set of the ambient space, so $`|J|=r`$. For $`g\in G_1`$, $`\|g\|`$ is the operator norm of its matrix. $`M=M_n(\mathbb C)`$ is the frame-matrix space with the operator norm, and $`B(Y,\rho)`$ is the open ball in $`M`$. Write $`\mathsf S=Q_{\varrho+1}`$ for the Bessel subgroup, $`\mathsf H=H_{\varrho+1}`$ for the subgroup fixing $`z`$ and each $`e_j,e_j^*`$ with $`1\le j\le\varrho`$, $`Z_{\mathfrak s}`$ for the [frame Gram matrix](../definitions/grh_real_frame_gram.md), $`s[f,f]`$ for the [frame submatrix](../definitions/grh_frame_matrix.md), and $`d\dot g_{\mathfrak s}`$ for the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md). The integrals over $`G_1`$ in $`y`$ are against $`\mu`$.

**Step 0 (standing facts).**

(a) *Size of $`P`$.* Since $`k\ge1`$, we have $`r=2\varrho+k+1\ge\varrho+2>n\ge1`$. So $`P\ge8r\ge 8n\ge8\ge1`$.

(b) *Inverse norm.* The Gram matrix $`J_{T_1}`$ (see [its definition](../definitions/grh_shape_j1.md)) is Hermitian with $`J_{T_1}^2=1`$, so it is unitary. For $`g\in G_1`$, $`g^*J_{T_1}g=J_{T_1}`$ gives $`g^{-1}=J_{T_1}g^*J_{T_1}`$. The operator norm is invariant under multiplication by unitaries and under the adjoint, so $`\|g^{-1}\|=\|g\|`$.

(c) *Subgroups.* By [the lemma](grh_to_bessel_h_mem.md) on $`\iota_{\mathfrak s,N}`$, $`\iota_{\mathfrak s,1}(k)\in\mathsf H`$ for every $`k\in U(1_\kappa)`$; write $`\iota=\iota_{\mathfrak s,1}`$, a group homomorphism. So for $`u,v\in\mathsf U^0`$ and $`h,k\in U(1_\kappa)`$, the elements $`u\iota(k)`$ and $`(v\iota(h))^{-1}`$ lie in the subgroup $`\mathsf U^0\vee\mathsf H`$. By [the inclusion](grh_bessel_u0_sup_bessel_h_le_bessel_s.md) $`\mathsf U^0\vee\mathsf H\subseteq\mathsf S`$ they lie in $`\mathsf S`$. By [the invariance of the frame Gram matrix](grh_real_frame_gram_mul_invariant.md), $`Z_{\mathfrak s}(sx)=Z_{\mathfrak s}(x)=Z_{\mathfrak s}(xs)`$ for every $`s\in\mathsf U^0\vee\mathsf H`$ and $`x\in G_1`$.

(d) *Schur family.* By the [definition of Schur bounds](../definitions/grh_has_schur_bound.md), there are continuous maps $`V_w\colon G_1\to\mathbb C^I`$, indexed by the words $`w`$ over $`J\times J`$, with $`V_\varnothing=F`$, such that the following hold. (i) Each $`V_w`$ is a [Bessel function](../definitions/grh_is_bessel_function.md) for $`\pi`$; in particular $`\|V_w\|\le C_w`$ for a real constant $`C_w`$. (ii) If a curve $`\gamma\colon\mathbb R\to G_1`$ has matrix derivative $`\gamma(t)X`$ at $`t`$, then $`V_w\circ\gamma`$ has derivative $`\sum_{a,b\in J}X_{ab}V_{(a,b)w}(\gamma(t))`$ at $`t`$. (iii) If $`|w|\le2n^2`$, then for every $`\mu`$-integrable $`\phi`$,

```math
\int_{G_1}\Bigl\|\int_{G_1}\phi(y)V_w(gy)\,d\mu(y)\Bigr\|^2d\dot g_{\mathfrak s}(g)\le[P^{2|w|}]_+\,D\int_{G_1}|\phi|^2\,d\mu .
```

(e) *Measurability of the section.* The open cell $`\mathbb D_{\mathfrak s}`$ is open ([openness](grh_is_open_open_cell.md)). By [the local identification](grh_gram_section_eventually_eq.md), the matrix of $`\gamma_X`$ equals the [section matrix](../definitions/grh_section_matrix.md) $`\Sigma(X)`$ for $`X`$ near any point of $`\mathbb D_{\mathfrak s}`$. $`\Sigma`$ is real-differentiable, hence continuous, at every point of $`\mathbb D_{\mathfrak s}`$ ([differentiability](grh_differentiable_at_section_matrix.md)). Off $`\mathbb D_{\mathfrak s}`$, $`\gamma_X`$ is the identity. Hence $`X\mapsto\gamma_X`$ is continuous on the open set $`\mathbb D_{\mathfrak s}`$ and constant on its complement, so it is Borel measurable. Group multiplication and inversion on $`G_1`$ are continuous, and $`G_1`$ is second countable, being a subspace of a finite-dimensional matrix space.

(f) *Real coordinates.* Let $`\mathcal C=\{0,\dots,n-1\}^2\times\{0,1\}`$, so $`|\mathcal C|=2n^2`$, and define the real-linear isomorphism $`e\colon\mathbb R^{\mathcal C}\to M`$ by $`e(x)=\sum_{a,b}(x_{a,b,0}+\mathrm i\,x_{a,b,1})E_{ab}`$. Put $`\Phi(x)=Z+e(x)`$. Lebesgue measure on $`\mathbb C`$ is the image of Lebesgue measure on $`\mathbb R^2`$ under $`(s,t)\mapsto s+\mathrm it`$. Products of measure-preserving maps are measure-preserving, and translations preserve Lebesgue measure. So $`\Phi`$ is a measure-preserving affine bijection from Lebesgue measure on $`\mathbb R^{\mathcal C}`$ onto Lebesgue measure $`dZ'`$ on $`M`$, and $`\int_{\Phi^{-1}(U)}H(\Phi(x))\,dx=\int_UH(Z')\,dZ'`$ for every measurable $`U\subseteq M`$ and every $`H\colon M\to[0,\infty]`$. Every entry of $`e(x)`$ has modulus at most $`2\|x\|_\infty`$. The operator norm is at most the Frobenius norm, which is at most $`n`$ times the largest entry modulus. Hence $`\|e(x)\|\le2n\|x\|_\infty`$. For a coordinate vector $`\delta_j`$ ($`j\in\mathcal C`$), $`e(\delta_j)`$ has a single nonzero entry, of modulus $`1`$, so $`\|e(\delta_j)\|=1`$.

(g) *Neighbourhoods.* Put $`\varepsilon=P^{-8}\in(0,1]`$ and $`Q=B(Z,P^{-6}/2)`$. If $`Y\in Q`$, the triangle inequality gives $`B(Y,P^{-6}/2)\subseteq B(Z,P^{-6})`$. So every $`Y'`$ with $`\|Y'-Y\|< P^{-6}/2`$, and in particular $`Y`$ itself, satisfies the hypotheses: $`c\le\mathfrak d_1(Y')`$, $`Y'\in\mathbb D_{\mathfrak s}`$, $`\|Y'^{-1}\|,\|Y'\|,(\sqrt{\delta(Y')})^{-1}\le P`$. For $`x\in[0,\varepsilon]^{\mathcal C}`$ we have $`\|\Phi(x)-Z\|\le2nP^{-8}< P^{-6}/2`$, because $`4n<64n^2\le P^2`$. Hence $`\Phi([0,\varepsilon]^{\mathcal C})\subseteq Q\subseteq\mathbb D_{\mathfrak s}`$.

(h) *Claim A (section-matrix bounds).* Let $`Y\in M`$ and $`\rho>0`$, and assume that every $`Y'\in M`$ with $`\|Y'-Y\|<\rho`$ satisfies $`Y'\in\mathbb D_{\mathfrak s}`$, $`\|Y'^{-1}\|\le P`$, $`\|Y'\|\le P`$ and $`(\sqrt{\delta(Y')})^{-1}\le P`$. Then $`\|\Sigma(Y)\|\le P^{12}`$ and $`\|D\Sigma(Y)\|\le2P^{12}/\rho`$, where $`D\Sigma(Y)`$ is the real Fréchet derivative of $`\Sigma`$ at $`Y`$.

*Proof of Claim A.* We use the notation of the [section matrix](../definitions/grh_section_matrix.md). Let $`\xi(X)`$ be the [last diagonal entry](../definitions/grh_inv_corner.md) of $`X^{-1}`$, so that $`\delta(X)=1-|\xi(X)|^2`$. Let $`\Delta(a)=\mathrm{diag}(1,\dots,1,a)`$ be the [diagonal matrix](../definitions/grh_diag_last.md). Let $`\Theta=[e_1,\dots,e_\varrho,z]`$ be the [frame matrix](../definitions/grh_frame_cols.md) and $`\Theta'=[e_1^*,\dots,e_\varrho^*,x_{k_0}]`$ the [dual frame matrix](../definitions/grh_dual_frame_cols.md). For $`X,W\in M`$ put $`\tau(X,W)=\sqrt{1-\xi(X)\xi(W)}`$ (principal root), let $`\Upsilon`$ be the [section coefficient matrix](../definitions/grh_section_coeff.md), let $`S(X,W)=(\Theta\Upsilon(X,W)+\Theta'\Delta(\tau(X,W)))X`$ be the [section frame](../definitions/grh_section_frame.md), and let

```math
\Gamma(X,W)=I+(S(X,W)-\Theta)\Theta^{\mathrm H}+\Bigl(\bigl(\Theta W^{-1}-S(X,W)\Upsilon(W,X)\bigr)\Delta(\tau(X,W)^{-1})-\Theta'\Bigr)\Theta'^{\mathrm H}
```

be the two-argument section matrix. By definition, $`\Sigma(X)=\Gamma(X,X^{\mathrm H})`$. Give $`M\times M`$ the norm $`\|(X,W)\|=\max(\|X\|,\|W\|)`$, and let $`U`$ be the open ball of radius $`\rho`$ about $`p_0=(Y,Y^{\mathrm H})`$.

(h1) *Bounds on $`U`$.* Let $`(X,W)\in U`$. Then $`\|X-Y\|<\rho`$, so $`X`$ satisfies the four bounds. The operator norm is invariant under the adjoint, so $`\|W^{\mathrm H}-Y\|=\|W-Y^{\mathrm H}\|<\rho`$, and $`W^{\mathrm H}`$ satisfies them too. Now $`\det W=\overline{\det W^{\mathrm H}}\ne0`$ and $`W^{-1}=((W^{\mathrm H})^{-1})^{\mathrm H}`$. Hence $`\xi(W)=\overline{\xi(W^{\mathrm H})}`$, so $`|\xi(W)|<1`$, and $`\|W^{-1}\|=\|(W^{\mathrm H})^{-1}\|\le P`$ and $`\|W\|=\|W^{\mathrm H}\|\le P`$. In particular $`X,W\in\mathbb D_{\mathfrak s}`$, so $`\Gamma`$ is complex Fréchet differentiable at $`(X,W)`$ by [joint complex differentiability of the section matrix](grh_differentiable_at_section_matrix_uncurry.md).

(h2) *Norm bound on $`U`$.* Keep $`(X,W)\in U`$. The columns of $`\Theta`$ and of $`\Theta'`$ are distinct standard basis vectors, so $`\Theta^{\mathrm H}\Theta=\Theta'^{\mathrm H}\Theta'=I`$, and $`\|\Theta\|=\|\Theta^{\mathrm H}\|=\|\Theta'\|=\|\Theta'^{\mathrm H}\|=1`$. A diagonal matrix has operator norm equal to the largest modulus of its entries. Thus $`\|\Delta(a)\|\le\max(1,|a|)`$ in every rank, including $`\varrho=0`$, when $`\Delta(a)=[a]`$. The other diagonal matrices satisfy $`\|\Delta(0)-I\|=1`$, $`\|\Delta(0)\|\le1`$, $`\|I-\Delta(1/2)\|=1/2`$ and $`\|\Delta(2)\|=2`$. Hence

```math
\|\Upsilon(X,W)\|\le1+\|W^{-1}\|\cdot\tfrac12\cdot\|X^{-1}\|\cdot2\le1+P^2,
```

and likewise $`\|\Upsilon(W,X)\|\le1+P^2\le2P^2`$. Put $`q=1-\xi(X)\xi(W)`$. Since $`|\xi(X)|,|\xi(W)|<1`$, we have $`|q|\le2`$ and

```math
|q|\ge1-|\xi(X)|\ge\tfrac12\bigl(1-|\xi(X)|\bigr)\bigl(1+|\xi(X)|\bigr)=\tfrac12\,\delta(X)>0 .
```

So $`\tau=\tau(X,W)\ne0`$, $`|\tau|=|q|^{1/2}\le\sqrt2\le2`$, and $`|\tau^{-1}|=|q|^{-1/2}\le\sqrt2\,(\sqrt{\delta(X)})^{-1}\le2P`$. Therefore $`\|\Delta(\tau)\|\le2`$ and, as $`P\ge1`$, $`\|\Delta(\tau^{-1})\|\le2P`$. Using $`P^2\ge3`$, this gives $`\|S(X,W)\|\le(1+P^2+2)P\le2P^3`$, and

```math
\|\Gamma(X,W)\|\le1+(2P^3+1)+\bigl(P+2P^3\cdot2P^2\bigr)\cdot2P+1=3+2P^2+2P^3+8P^6\le9P^6\le P^{12},
```

because $`P\ge8`$. In particular $`\|\Sigma(Y)\|=\|\Gamma(p_0)\|\le P^{12}`$.

(h3) *Lipschitz bound on $`U`$.* We claim $`\|\Gamma(q_1)-\Gamma(p_0)\|\le(2P^{12}/\rho)\|q_1-p_0\|`$ for every $`q_1\in U`$. This is trivial if $`q_1=p_0`$. Otherwise put $`\lambda_0=\|q_1-p_0\|\in(0,\rho)`$ and $`v=(q_1-p_0)/\lambda_0`$, and set $`g(\lambda)=\Gamma(p_0+\lambda v)-\Gamma(p_0)`$ for $`\lambda`$ in the complex disc $`|\lambda|<\rho`$. The point $`p_0+\lambda v`$ lies in $`U`$, so by (h1) and the chain rule, $`g`$ is holomorphic on this disc. By (h2), $`\|g(\lambda)\|\le2P^{12}`$, and $`g(0)=0`$. By the Hahn-Banach theorem there is a complex-linear functional $`\ell`$ on the matrix space with $`\|\ell\|=1`$ and $`\ell(g(\lambda_0))=\|g(\lambda_0)\|`$. The function $`\phi(\zeta)=\ell(g(\rho\zeta))/(2P^{12})`$ is holomorphic on the unit disc, with $`|\phi|\le1`$ and $`\phi(0)=0`$. The Schwarz lemma (Rudin, *Real and Complex Analysis*, 3rd ed., Theorem 12.2) gives $`|\phi(\zeta)|\le|\zeta|`$. With $`\zeta=\lambda_0/\rho`$ this gives $`\|g(\lambda_0)\|\le2P^{12}\lambda_0/\rho`$, which is the claim.

(h4) *Derivative bound.* Let $`\|X-Y\|<\rho`$. Then $`(X,X^{\mathrm H})\in U`$ and $`\|(X,X^{\mathrm H})-p_0\|=\|X-Y\|`$, so by (h3), $`\|\Sigma(X)-\Sigma(Y)\|\le(2P^{12}/\rho)\|X-Y\|`$. If $`\Sigma`$ is real-differentiable at $`Y`$, then for every $`H\in M`$ with $`\|H\|=1`$, $`D\Sigma(Y)H`$ is the limit of $`(\Sigma(Y+tH)-\Sigma(Y))/t`$ as $`t\to0^+`$, and these quotients have norm at most $`2P^{12}/\rho`$. So $`\|D\Sigma(Y)\|\le2P^{12}/\rho`$. (Here $`\Sigma`$ is in fact real-differentiable at $`Y\in\mathbb D_{\mathfrak s}`$ by [differentiability](grh_differentiable_at_section_matrix.md).) This proves Claim A.

**Step 1 (weights).** Let $`L=(J\times J)\times(J\times J)`$, so $`|L|=r^4`$. For a word $`w`$ over $`L`$, let $`w'`$ be the word over $`J\times J`$ of the first components of its letters. Define $`\psi_w\colon G_1\to\mathbb C`$ by $`\psi_\varnothing=\varphi`$ and, for a letter $`l=((a,b),(c,d))`$,

```math
\psi_{lw}(y)=\psi_w(y)\,\frac{(y^{-1})_{ad}\,y_{cb}}{P^{40}} .
```

Each $`\psi_w`$ is measurable, as a product of $`\varphi`$ with continuous functions. We claim $`|\psi_w(y)|\le|\varphi(y)|`$. By induction it suffices that the new factor has modulus at most $`1`$ whenever $`\varphi(y)\ne0`$; if $`\varphi(y)=0`$, then $`\psi_w(y)=0`$. If $`\varphi(y)\ne0`$, then $`\|y\|\le P^{20}`$ and, by Step 0(b), $`\|y^{-1}\|\le P^{20}`$. A matrix entry is bounded by the operator norm, so $`|(y^{-1})_{ad}y_{cb}|\le P^{40}`$. Hence every $`\psi_w`$ is $`\mu`$-integrable. Put $`T_w(g,y)=\psi_w(y)V_{w'}(gy)`$. Then $`\|T_w(g,y)\|\le C_{w'}|\varphi(y)|`$, so $`T_w(g,\cdot)`$ is integrable for every $`g`$.

**Step 2 (the family).** Let $`\Omega=U(1_\kappa)\times\mathsf U^0`$, $`A=\{\omega:\|\omega_2\|\le P^{20}\}`$ (closed, hence measurable), and $`c_0=c_{G,\mathfrak s}c^{k-1}`$. Then $`c_0>0`$ by [positivity of the open-cell constant](grh_open_cell_const_pos.md) and $`c>0`$. Let $`\sigma=c_0\,(\lambda\otimes\nu_0)|_A`$. The measures $`\lambda`$ and $`\nu_0`$ are pushforwards of measures with densities with respect to Lebesgue measure, hence s-finite. So $`\lambda\otimes\nu_0`$ and $`\sigma`$ are s-finite. For a word $`w`$ over $`L`$, $`x\in\mathbb R^{\mathcal C}`$ and $`\omega=(h,v)\in\Omega`$ put

```math
f_w(x,\omega)=\int_{G_1}T_w\bigl(\gamma_{\Phi(x)}\,\iota(h)^{-1}v^{-1},\,y\bigr)\,d\mu(y)\in\mathbb C^I .
```

By Step 0(e), the integrand is jointly measurable in $`(x,\omega,y)`$, and $`\mu`$ is s-finite. A parametric Bochner integral of a jointly measurable integrand against an s-finite measure is measurable in the parameter. So $`(x,\omega)\mapsto f_w(x,\omega)`$ is measurable. Since $`\Phi(0)=Z`$, $`\psi_\varnothing=\varphi`$, $`V_\varnothing=F`$ and $`\iota(h)^{-1}v^{-1}=(v\iota(h))^{-1}`$, the left side of the claimed inequality is exactly $`\int_\Omega\|f_\varnothing(0,\omega)\|^2\,d\sigma(\omega)`$.

**Step 3 (derivative bound).** Fix $`\omega=(h,v)\in A`$, a word $`w`$, $`j\in\mathcal C`$, $`x\in\mathbb R^{\mathcal C}`$ and $`t\in\mathbb R`$ with $`x[j\mapsto t]\in[0,\varepsilon]^{\mathcal C}`$, where $`x[j\mapsto t]`$ is obtained from $`x`$ by replacing its $`j`$th coordinate by $`t`$. Put $`p(s)=\Phi(x[j\mapsto s])`$, an affine curve with $`p'(s)=e(\delta_j)`$. Put $`M_0=\iota(h)^{-1}v^{-1}`$ and $`g(s)=\gamma_{p(s)}M_0`$. By [the norm invariance](grh_norm_embed_h_mul.md) under $`\iota`$ (with $`\iota(h)^{-1}=\iota(h^{-1})`$) and Step 0(b), $`\|M_0\|=\|v^{-1}\|=\|v\|\le P^{20}`$. Let $`N=\{s:p(s)\in Q\}`$, an open set containing $`t`$ by Step 0(g).

(a) *Derivative of the section curve.* Let $`s\in N`$. Since $`p(s)\in Q\subseteq\mathbb D_{\mathfrak s}`$, the matrix of $`\gamma_X`$ agrees with $`\Sigma(X)`$ near $`p(s)`$ (Step 0(e)), and $`\Sigma`$ is real-differentiable at $`p(s)`$. By the chain rule, the matrix of $`g`$ has derivative $`B_sM_0`$ at $`s`$, with $`B_s=D\Sigma(p(s))[e(\delta_j)]`$. Put $`A(s)=g(s)^{-1}B_sM_0`$, so that this derivative is $`g(s)A(s)`$. By Step 0(g), the ball $`B(p(s),P^{-6}/2)`$ consists of points satisfying the bounds. So Claim A (Step 0(h)) with $`Y=p(s)`$, $`\rho=P^{-6}/2`$ and $`P\ge8`$ gives $`\|\gamma_{p(s)}\|=\|\Sigma(p(s))\|\le P^{12}`$ and $`\|D\Sigma(p(s))\|\le4P^{18}`$. Hence $`\|B_s\|\le4P^{18}`$, and $`\|g(s)^{-1}\|=\|g(s)\|\le P^{12}P^{20}`$. Therefore

```math
\|P^{40}A(s)\|\le P^{40}\cdot P^{32}\cdot4P^{18}\cdot P^{20}=4P^{110}\le P^{112}.
```

(b) *Pointwise derivative.* Let $`y\in G_1`$ and $`s\in N`$. The curve $`s\mapsto g(s)y`$ in $`G_1`$ has matrix derivative $`g(s)A(s)y=(g(s)y)(y^{-1}A(s)y)`$. By Step 0(d)(ii), $`s\mapsto V_{w'}(g(s)y)`$ has derivative $`\sum_{a,b}(y^{-1}A(s)y)_{ab}V_{(a,b)w'}(g(s)y)`$. Expand $`(y^{-1}Ay)_{ab}=\sum_{c,d}(y^{-1})_{ad}A_{dc}y_{cb}`$ and use $`(lw)'=(a,b)w'`$ and the definition of $`\psi_{lw}`$. Then $`s\mapsto T_w(g(s),y)`$ has derivative

```math
T'(s,y)=\sum_{l=((a,b),(c,d))\in L}\bigl(P^{40}A(s)\bigr)_{dc}\,T_{lw}(g(s),y).
```

(c) *Differentiation under the integral.* For $`s\in N`$, $`\|T'(s,y)\|\le\sum_{l\in L}P^{112}C_{(lw)'}|\varphi(y)|`$, by (a), the operator-norm bound on each entry of $`P^{40}A(s)`$, and Step 1. This bound is $`\mu`$-integrable and independent of $`s`$. Moreover $`T_w(g(s),\cdot)`$ is measurable for each $`s`$, and integrable at $`s=t`$ (Step 1). For fixed $`t`$, $`T'(t,\cdot)`$ is measurable by the finite sum in (b). The locally uniform integrable bound on the derivative therefore permits differentiation under the integral at $`t`$. Since $`f_w(x[j\mapsto s],\omega)=\int T_w(g(s),y)\,d\mu(y)`$, the function $`s\mapsto f_w(x[j\mapsto s],\omega)`$ has derivative at $`t`$

```math
\dot f=\int T'(t,y)\,d\mu(y)=\sum_{l=((a,b),(c,d))\in L}\bigl(P^{40}A(t)\bigr)_{dc}\,f_{lw}(x[j\mapsto t],\omega),
```

and $`\|\dot f\|\le\sum_{l\in L}P^{112}\|f_{lw}(x[j\mapsto t],\omega)\|`$. This holds for every $`\omega\in A`$, hence for $`\sigma`$-almost every $`\omega`$.

**Step 4 (energy bound).** Fix a word $`w`$ over $`L`$ with $`|w|\le|\mathcal C|=2n^2`$, and put

```math
E_w=\int_{[0,\varepsilon]^{\mathcal C}}\int_\Omega\|f_w(x,\omega)\|^2\,d\sigma(\omega)\,dx,\qquad K=(2P^2)^{2n^2}P^{4n^2}\,D\int_{G_1}|\varphi|^2\,d\mu .
```

By [the properties](grh_is_unimodular_haar_bessel_haar0.md) of $`\nu_0`$, part 4, the left action of $`\mathsf U^0`$ on $`G_1`$ admits a [cutoff](../definitions/grh_has_cutoff.md). This is a measurable $`\beta\colon G_1\to[0,\infty]`$ with $`\int_{\mathsf U^0}\beta(uy)\,d\nu_0(u)=1`$ for every $`y`$. Put $`m(y)=\mathbf 1_Q(Z_{\mathfrak s}(y))\,\beta(y)`$, which is measurable since $`Z_{\mathfrak s}`$ is continuous. Put $`W(g)=\|\int T_w(g,y)\,d\mu(y)\|^2`$, which is measurable as in Step 2. For $`s\in\mathsf S`$ and $`g\in G_1`$, [the norm invariance of Bessel integrals](grh_enorm_integral_bessel_s_mul.md), applied to $`V_{w'}`$ with weight function $`\psi_w`$, gives $`W(sg)=W(g)`$.

(a) *Pointwise bound.* Let $`x\in[0,\varepsilon]^{\mathcal C}`$, $`Z'=\Phi(x)\in Q`$, and $`k\in U(1_\kappa)`$. For $`(h,v)\in\Omega`$ put $`g_{h,v}=\gamma_{Z'}(v\iota(h))^{-1}`$, so that $`\|f_w(x,(h,v))\|^2=W(g_{h,v})`$. For $`u\in\mathsf U^0`$, put $`s=u\iota(k)`$. Step 0(c) gives $`W(sg_{h,v})=W(g_{h,v})`$, and with [the frame Gram matrix of the section](grh_real_frame_gram_gram_section.md) it gives

```math
Z_{\mathfrak s}(sg_{h,v})=Z_{\mathfrak s}(g_{h,v})=Z_{\mathfrak s}(\gamma_{Z'})=Z'\in Q .
```

Hence $`m(sg_{h,v})=\beta(sg_{h,v})`$, and

```math
\int_{\mathsf U^0}(mW)\bigl(u\,\iota(k)\,g_{h,v}\bigr)\,d\nu_0(u)=W(g_{h,v})\int_{\mathsf U^0}\beta\bigl(u\,(\iota(k)g_{h,v})\bigr)\,d\nu_0(u)=W(g_{h,v}).
```

Moreover $`0< c\le\mathfrak d_1(Z')`$ by Step 0(g), so $`c_0\le[c_{G,\mathfrak s}\mathfrak d_1(Z')^{|\kappa|-1}]_+`$. Dropping the restriction to $`A`$ and using the Tonelli inequality for $`\lambda\otimes\nu_0`$, we get

```math
\int_\Omega\|f_w(x,\omega)\|^2d\sigma\le c_0\int_{U(1_\kappa)}\int_{\mathsf U^0}W(g_{h,v})\,d\nu_0(v)\,d\lambda(h)\le H_k(Z'),
```

where

```math
H_k(Z')=[c_{G,\mathfrak s}\mathfrak d_1(Z')^{|\kappa|-1}]_+\int_{U(1_\kappa)}\int_{\mathsf U^0}\int_{\mathsf U^0}(mW)\bigl(u\,\iota(k)\,\gamma_{Z'}(v\iota(h))^{-1}\bigr)\,d\nu_0(u)\,d\nu_0(v)\,d\lambda(h).
```

(b) *Back to $`G_1`$.* The cube is closed, and $`[0,\varepsilon]^{\mathcal C}\subseteq\Phi^{-1}(Q)\subseteq\Phi^{-1}(\mathbb D_{\mathfrak s})`$ by Step 0(g). So (a) and Step 0(f) give, for every $`k\in U(1_\kappa)`$,

```math
E_w\le\int_{[0,\varepsilon]^{\mathcal C}}H_k(\Phi(x))\,dx\le\int_{\Phi^{-1}(\mathbb D_{\mathfrak s})}H_k(\Phi(x))\,dx=\int_{\mathbb D_{\mathfrak s}}H_k(Z')\,dZ' .
```

The function $`mW`$ is measurable. [The lower bound through the Gram section](grh_le_lintegral_of_gram_section.md), with $`f=mW`$ and $`L=E_w`$, yields $`E_w\le\int_{G_1}m\,W\,d\mu`$.

(c) *To the Bessel quotient.* Apply [the frame-matrix unfolding bound](grh_lintegral_mul_le_of_frame_matrix_le.md) with $`\varphi:=m`$, $`w:=W`$, $`K:=1`$ and $`R:=P^2`$. Its hypotheses hold. (i) $`W`$ is left $`\mathsf S`$-invariant. (ii) $`\int_{\mathsf U^0}m(uy)\,d\nu_0(u)\le\int_{\mathsf U^0}\beta(uy)\,d\nu_0(u)=1`$. (iii) $`1\le P^2`$. (iv) The entry bound: let $`m(y)\ne0`$, $`s\in\mathsf U`$ and $`m(sy)\ne0`$, so that $`Z_{\mathfrak s}(y),Z_{\mathfrak s}(sy)\in Q`$. Apply [the frame Gram transformation rule](grh_frame_gram_inv_mul_mul.md) with $`\gamma=sy`$, $`x'=s\in\mathsf U`$, $`x=1\in\mathsf U`$. It gives $`Z_{\mathfrak s}(y)=s[f,f]^*\,Z_{\mathfrak s}(sy)`$. Since $`Z_{\mathfrak s}(sy)\in\mathbb D_{\mathfrak s}`$ is invertible, $`s[f,f]^*=Z_{\mathfrak s}(y)Z_{\mathfrak s}(sy)^{-1}`$. By Step 0(g),

```math
|s[f,f]_{ab}|\le\|s[f,f]^*\|\le\|Z_{\mathfrak s}(y)\|\,\|Z_{\mathfrak s}(sy)^{-1}\|\le P\cdot P .
```

Hence $`\int_{G_1}mW\,d\mu\le(2P^2)^{2n^2}\int_{G_1}W\,d\dot g_{\mathfrak s}`$.

(d) *Schur bound.* $`|w'|=|w|\le2n^2`$ and $`\psi_w`$ is $`\mu`$-integrable, so Step 0(d)(iii) with $`\phi=\psi_w`$, together with Step 1, gives

```math
\int_{G_1}W\,d\dot g_{\mathfrak s}\le P^{2|w|}D\int|\psi_w|^2d\mu\le P^{4n^2}D\int|\varphi|^2d\mu ,
```

using $`P\ge1`$. Combining (b), (c) and (d) gives $`E_w\le K`$.

**Step 5 (conclusion).** Write $`E=\mathbb C^I`$ with its Euclidean norm, a real inner product space, and $`x[j\mapsto t]`$ as in Step 3. Put $`\Lambda=P^{112}`$ and $`C_0=\frac2\varepsilon\bigl(1+(|L|\Lambda)^2\bigr)>0`$.

*Claim B (one-dimensional trace inequality).* Let $`g\colon\mathbb R\to E`$ and $`b\colon\mathbb R\to\mathbb R`$. Assume that for every $`t\in[0,\varepsilon]`$, $`g`$ has a derivative $`c_t`$ at $`t`$ with $`\|c_t\|\le b(t)`$. Then, with the integral taken as a lower Lebesgue integral in $`[0,\infty]`$,

```math
\|g(0)\|^2\le\int_{[0,\varepsilon]}\tfrac2\varepsilon\bigl(\|g(t)\|^2+b(t)^2\bigr)\,dt .
```

*Proof of Claim B.* Put $`\chi(t)=\|g(t)\|^2(t-\varepsilon)/\varepsilon`$. For $`t\in[0,\varepsilon]`$ it is differentiable at $`t`$, with

```math
\chi'(t)=\frac{2\langle g(t),c_t\rangle(t-\varepsilon)}\varepsilon+\frac{\|g(t)\|^2}\varepsilon .
```

Since $`|t-\varepsilon|\le\varepsilon`$, $`2\|g\|\,b\le\|g\|^2+b^2`$ and $`1\le1/\varepsilon`$, we get $`|\chi'(t)|\le(\|g(t)\|^2+b(t)^2)+\|g(t)\|^2/\varepsilon\le\frac2\varepsilon(\|g(t)\|^2+b(t)^2)`$. The function $`\chi`$ is continuous on $`[0,\varepsilon]`$, with $`\chi(0)=-\|g(0)\|^2`$ and $`\chi(\varepsilon)=0`$. By the intermediate value theorem, $`\chi([0,\varepsilon])\supseteq[-\|g(0)\|^2,0]`$. A real function differentiable at every point of a measurable set $`A\subseteq\mathbb R`$ satisfies $`\mathrm{Leb}(\chi(A))\le\int_A|\chi'|`$. This is the one-dimensional case of the area inequality for maps differentiable on a measurable set. Hence $`\|g(0)\|^2\le\int_{[0,\varepsilon]}|\chi'|\le\int_{[0,\varepsilon]}\frac2\varepsilon(\|g\|^2+b^2)`$.

*Claim B' (iterated trace inequality).* For a subset $`s\subseteq\mathcal C`$ and $`x\in\mathbb R^s`$, let $`\bar x\in\mathbb R^{\mathcal C}`$ agree with $`x`$ on $`s`$ and vanish off $`s`$. For a word $`w`$ over $`L`$, put

```math
I_s(w)=\int_{[0,\varepsilon]^s}\int_\Omega\|f_w(\bar x,\omega)\|^2\,d\sigma(\omega)\,dx\in[0,\infty],
```

so $`I_\varnothing(w)=\int_\Omega\|f_w(0,\omega)\|^2d\sigma`$. By Fubini for the product Lebesgue measure on the product of intervals, $`I_{\mathcal C}(w)=E_w`$. Then $`\int_\Omega\|f_\varnothing(0,\omega)\|^2d\sigma\le C_0^{|\mathcal C|}K`$.

*Proof of Claim B'.* First let $`s\subseteq\mathcal C`$, $`j\in\mathcal C\setminus s`$ and $`s'=s\cup\{j\}`$. We show that, for every word $`w`$,

```math
I_s(w)\le\tfrac2\varepsilon\Bigl(I_{s'}(w)+|L|\Lambda^2\sum_{l\in L}I_{s'}(lw)\Bigr). \qquad\text{(B1)}
```

Fix $`x\in[0,\varepsilon]^s`$. By Step 3, the conclusion of Step 3(c) holds for every $`\omega\in A`$, and $`\sigma`$ is carried by $`A`$. For $`\omega\in A`$, put $`g(t)=f_w(\bar x[j\mapsto t],\omega)`$ and $`b(t)=\sum_{l\in L}\Lambda\|f_{lw}(\bar x[j\mapsto t],\omega)\|`$. For $`t\in[0,\varepsilon]`$ the point $`\bar x[j\mapsto t]`$ lies in $`[0,\varepsilon]^{\mathcal C}`$, because its other coordinates are in $`[0,\varepsilon]`$ or zero. So Step 3(c) gives a derivative $`c_t`$ of $`g`$ at $`t`$ with $`\|c_t\|\le b(t)`$. Claim B and the Cauchy-Schwarz inequality $`b(t)^2\le|L|\Lambda^2\sum_l\|f_{lw}(\bar x[j\mapsto t],\omega)\|^2`$ give

```math
\|f_w(\bar x,\omega)\|^2\le\tfrac2\varepsilon\int_{[0,\varepsilon]}\Bigl(\|f_w(\bar x[j\mapsto t],\omega)\|^2+|L|\Lambda^2\sum_{l\in L}\|f_{lw}(\bar x[j\mapsto t],\omega)\|^2\Bigr)dt .
```

The functions $`(x,\omega)\mapsto f_{w}(x,\omega)`$ are measurable (Step 2), and $`\sigma`$ and Lebesgue measure are s-finite. So we may integrate over $`\omega`$ against $`\sigma`$, exchange the $`\omega`$- and $`t`$-integrals by Tonelli's theorem, and then integrate over $`x\in[0,\varepsilon]^s`$. Since $`[0,\varepsilon]^s\times[0,\varepsilon]=[0,\varepsilon]^{s'}`$, this gives (B1).

Now enumerate $`\mathcal C=\{j_1,\dots,j_m\}`$ with $`m=|\mathcal C|`$, and put $`s_i=\{j_1,\dots,j_i\}`$. We prove by downward induction on $`i`$ that $`I_{s_i}(w)\le C_0^{m-i}K`$ for every word $`w`$ with $`|w|\le i`$. For $`i=m`$ this is Step 4, since $`I_{\mathcal C}(w)=E_w\le K`$ whenever $`|w|\le m=2n^2`$. Suppose it holds for $`i+1`$, and let $`|w|\le i`$. Then $`|lw|\le i+1`$ for every $`l\in L`$, so (B1) with $`s=s_i`$ and $`j=j_{i+1}`$ gives

```math
I_{s_i}(w)\le\tfrac2\varepsilon\bigl(1+|L|\Lambda^2\cdot|L|\bigr)C_0^{m-i-1}K=C_0^{m-i}K .
```

For $`i=0`$ and $`w=\varnothing`$ this is the claim.

By Claim B', with $`|\mathcal C|=2n^2`$, $`\varepsilon=P^{-8}`$, $`|L|=r^4`$ and $`\Lambda=P^{112}`$, we get

```math
\int_\Omega\|f_\varnothing(0,\omega)\|^2d\sigma\le\Bigl(2P^8\bigl(1+r^8P^{224}\bigr)\Bigr)^{2n^2}K .
```

Since $`r\le P`$ and $`P\ge4`$, we have $`2P^8(1+r^8P^{224})\le2P^8\cdot2P^{232}\le P^{241}`$ and $`2P^2\le P^3`$. Hence

```math
\Bigl(2P^8\bigl(1+r^8P^{224}\bigr)\Bigr)^{2n^2}(2P^2)^{2n^2}P^{4n^2}\le P^{482n^2+6n^2+4n^2}\le P^{2000n^2},
```

using $`P\ge1`$. By Step 2, $`\int_\Omega\|f_\varnothing(0,\omega)\|^2\,d\sigma(\omega)`$ equals the left side of the claim. Multiplication in $`[0,\infty]`$ is monotone, and $`P^{2000n^2}>0`$ is its own positive part. So the claimed inequality holds.

## Formalization

```lean
lemma lintegral_gramSection_integral_le {𝔰 : Shape} {I} [Fintype I] {P c : ℝ} {D rep F}
  {Z : 𝔰.FrameMat} (hP : 8 * 𝔰.r ≤ P) (hV : HasSchurBound (I := I) F rep P D) (hc : 0 < c) (B : ∀
    {y}, y ∈ ball Z (P ^ 6)⁻¹ → c
  ≤ gramDiscReal y ∧ IsBoundedInCell y P) {φ : _ → ℂ} (hφ : Measurable φ) (hi : Integrable φ) (hφ' :
  ∀ y, φ y ≠ 0 → ‖y.1.1‖ ≤ P ^ 20) : ∫⁻ ω in {ω | ‖ω.2.1.1.1‖ ≤ P ^ 20}, ‖∫ y, φ y • F (gramSection
  Z * (ω.2.1 * embedH ω.1)⁻¹ * y)‖ₑ ^ 2 ∂ENNReal.ofReal (𝔰.openCellConst * c ^ (𝔰.k - 1)) •
  volume.prod 𝔰.besselHaar₀ ≤ .ofReal (P ^ (2000 * 𝔰.n ^ 2)) * D * ∫⁻ y, ‖φ y‖ₑ ^ 2 :=
```

Here `IsBoundedInCell y P` unfolds to `y ∈ openCell ∧ ‖y⁻¹‖ ≤ P ∧ ‖y‖ ≤ P ∧ (√(cornerDefect y))⁻¹ ≤ P`, with operator norms.
