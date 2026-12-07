---
type: lemma
title: "The lift along an edge family is adjoint to a descent from the opposite space"
status: draft
source:
  kind: note
depends_on: [grh_exists_mod_kernel_neg_left, grh_gap_petersson_descent_eq, grh_is_arrow_mod_datum, grh_coe_form_lift, grh_is_form_neg_iff_and_integral_neg, grh_inner_eq_petersson]
uses_definitions: [grh_weil_data, grh_space_2, grh_aut_char, grh_is_edge_family, grh_kernel_pair, grh_upsilon_u1, grh_mod_lift, grh_mod_descent, grh_form_neg_equiv, grh_space_neg, grh_g_neg, grh_modulus_2, grh_mod_kernel, grh_mod_datum, grh_pair_theta_ker, grh_theta_kernel_swap, grh_form_lift, grh_space_lift, grh_space_petersson, grh_poly_vector, grh_norm_neg_one, grh_is_arrow]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsEdgeFamily.exists_adjoint_first_arrow"
  module: "New.Exchange.TriangleArrows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleArrows.lean"
  lines: "35-44"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md). Let $`S`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) on $`(N,s)`$ and $`(N',s')`$, with $`N,N'`$ finite, and let $`S^-`$ be the [negation](../definitions/grh_space_neg.md) of $`S`$. Let $`I`$ be an index set and, for $`i\in I`$ and each finite index set $`J`$, let $`a(i,J)\in\widehat{[U(1)]}`$ be a [character of the norm-one adeles](../definitions/grh_aut_char.md); put $`b(i,J)=a(i,J)^{-1}\upsilon_{U(1)}^{|J|}`$, with $`\upsilon_{U(1)}`$ the [restricted splitting character](../definitions/grh_upsilon_u1.md). Let $`l\colon V_E^\infty\to(N\to\mathbb Z)`$, let $`k'`$ be a Boolean-indexed family of functions on $`G_\infty(E,s')`$, and let $`\Phi,\Phi'`$ be complex polynomials in the variables indexed by $`V_E^\infty\times(N'\times N)`$. Write $`e^{(d)}_{l,\pm s}`$ for the [archimedean kernel pairs](../definitions/grh_kernel_pair.md). Assume that $`(a,e^{(\cdot)}_{l,s},k',\mathrm{false},\Phi)`$ is an [edge family](../definitions/grh_is_edge_family.md).

Fix $`i\in I`$, a nonzero ideal $`\mathfrak m`$ of $`\mathcal O_E`$ such that no finite place and its conjugate both divide $`\mathfrak m`$, and $`\Psi\colon\mathrm{Mat}_{N'\times N}(\mathcal O_E/\mathfrak m)\to\mathbb C`$. If $`(b,e^{(\cdot)}_{l,-s},k',\mathrm{true},\Phi')`$ is an edge family, then there is $`\Psi'\colon\mathrm{Mat}_{N'\times N}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ such that for every form $`y`$ of type $`e_{l,s}`$ on $`S`$ and every form $`x`$ of type $`k'_{\mathrm{false}}`$ on $`T`$,

```math
\bigl\langle x,\ \Theta^{S\to T}_{\Phi,\Psi}(y)\bigr\rangle=\bigl\langle\Theta^{T\to S^-}_{\Phi',\Psi'}(x),\ y^-\bigr\rangle ,
```

where $`\Theta^{S\to T}_{\Phi,\Psi}`$ is the [modular theta lift](../definitions/grh_mod_lift.md) with characters $`a(i,\cdot)`$, modulus $`\mathfrak m`$ and kernels $`e_{l,s},k'_{\mathrm{false}}`$; $`\Theta^{T\to S^-}_{\Phi',\Psi'}`$ is the [modular theta descent](../definitions/grh_mod_descent.md) with characters $`b(i,\cdot)`$, modulus $`\mathfrak m`$ and kernels $`k'_{\mathrm{false}},e_{l,-s}`$; $`y\mapsto y^-`$ is the [identification of forms under reversal of signs](../definitions/grh_form_neg_equiv.md); and the brackets are Petersson inner products.

## Proof

**Step 0 (notation).** Fix $`i`$, $`\mathfrak m`$ and $`\Psi`$ as in the statement, and assume that $`(b,e^{(\cdot)}_{l,-s},k',\mathrm{true},\Phi')`$ is an edge family. The hypothesis on $`\mathfrak m`$ says exactly that $`\mathfrak m`$ is a [modulus](../definitions/grh_modulus_2.md). Put $`A=a(i,N)`$ and $`B=a(i,N')`$, so that $`b(i,N)=A^{-1}\upsilon_{U(1)}^{|N|}`$ and $`b(i,N')=B^{-1}\upsilon_{U(1)}^{|N'|}`$. By the definitions of the [modular theta lift](../definitions/grh_mod_lift.md) and the [modular theta descent](../definitions/grh_mod_descent.md):

- $`\Theta^{S\to T}_{\Phi,\Psi}=\Theta^{\mathrm{form}}_K(\phi,\cdot)`$ is the [chosen bilinear theta lift on forms](../definitions/grh_form_lift.md) for the [pair theta kernel](../definitions/grh_pair_theta_ker.md) $`K=\mathcal K^{S,T}_{A,B}`$ and the [modulus datum](../definitions/grh_mod_datum.md) $`\phi=v_\Phi\otimes\Psi\otimes\varphi^\circ`$ for $`(S,T,\mathfrak m)`$, from $`\mathcal A(S,e_{l,s})`$ to $`\mathcal A(T,k'_{\mathrm{false}})`$;
- for every $`\Psi_1\colon\mathrm{Mat}_{N'\times N}(\mathcal O_E/\mathfrak m)\to\mathbb C`$, $`\Theta^{T\to S^-}_{\Phi',\Psi_1}=\Theta^{\mathrm{form}}_{K_-^{\mathrm{swap}}}(v_{\Phi'}\otimes\Psi_1\otimes\varphi^\circ,\cdot)`$ from $`\mathcal A(T,k'_{\mathrm{false}})`$ to $`\mathcal A(S^-,e_{l,-s})`$, with $`K_-=\mathcal K^{S^-,T}_{b(i,N),b(i,N')}`$, the modulus datum taken for $`(S^-,T,\mathfrak m)`$, and $`K_-^{\mathrm{swap}}`$ the [swapped kernel](../definitions/grh_theta_kernel_swap.md).

Write $`\theta(g,h)=\theta^{S,T}_{A,B}[\Psi,\Phi](g,h)`$ for the [modular theta kernel](../definitions/grh_mod_kernel.md). By the definitions of the modular theta kernel and of the pair theta kernel, $`\theta(g,h)=\theta_V(\omega_K(g,h)\phi)`$ for $`g\in G(E,s)`$ and $`h\in G(E,s')`$, where $`V=\mathrm{Hom}(S,T)`$. In the same way, for every $`\Psi_1`$ and every polynomial $`Q`$, the kernel $`\theta^{S^-,T}_{b(i,N),b(i,N')}[\Psi_1,Q](g',h)`$ is $`\theta_{V^-}(\omega_{K_-}(g',h)(v_Q\otimes\Psi_1\otimes\varphi^\circ))`$, with $`V^-=\mathrm{Hom}(S^-,T)`$. All brackets $`\langle\cdot,\cdot\rangle`$ on spaces of forms are inner products. By [the inner product on forms is the Petersson product](grh_inner_eq_petersson.md), each equals the [Petersson product](../definitions/grh_space_petersson.md) $`\langle F,F'\rangle=\int\overline{F}\,F'\,d\mu`$ of the underlying functions, which is conjugate-linear in $`F`$ and linear in $`F'`$.

**Step 1 (the two constants and the new datum).** By [negating the first space conjugates the modular theta kernel](grh_exists_mod_kernel_neg_left.md), applied to $`S,T`$, there is $`c\in\mathbb C`$ with $`|c|=1`$ such that, with $`\Psi^\flat(X)=\overline{\Psi(\eta_{\mathfrak m}^{-1}X)}`$ ($`\eta_{\mathfrak m}`$ the reduction mod $`\mathfrak m`$ of the [unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$) and $`\overline\Phi`$ the coefficientwise conjugate of $`\Phi`$, for all $`g\in G(E,s)`$ and $`h\in G(E,s')`$ we have (taking $`a=A`$, $`b=B`$, $`P=\Phi`$)

```math
\overline{\theta(g,h)}=c\,\theta^{S^-,T}_{b(i,N),b(i,N')}\bigl[\Psi^\flat,\overline\Phi\bigr](g^-,h).
```

Since $`|c|=1`$ we have $`c^{-1}=\bar c`$, so

```math
\theta^{S^-,T}_{b(i,N),b(i,N')}\bigl[\Psi^\flat,\overline\Phi\bigr](g^-,h)=\bar c\,\overline{\theta(g,h)}.\qquad\text{(1)}
```

Next apply the [Petersson descent identity for edge families](grh_gap_petersson_descent_eq.md) to the edge family $`(b,e^{(\cdot)}_{l,-s},k',\mathrm{true},\Phi')`$, on index sets $`N`$ with signs $`-s`$ and $`N'`$ with signs $`s'`$, and with the polynomial $`Q=\overline\Phi`$. Here $`d=\mathrm{true}`$, so $`e^{(\neg d)}_{l,-s}=e^{(\mathrm{false})}_{l,-s}=e_{l,-s}`$ ([kernel pairs](../definitions/grh_kernel_pair.md)) and $`k'_{\neg d}=k'_{\mathrm{false}}`$. This gives $`\kappa\in\mathbb C`$ such that for all spaces, moduli and data, and in particular for $`i`$, $`S^-`$, $`T`$, $`\mathfrak m`$, $`\Psi^\flat`$, every $`u\in\mathcal A(S^-,e_{l,-s})`$ and every $`x\in\mathcal A(T,k'_{\mathrm{false}})`$,

```math
\Bigl\langle x,\ \overline{\Theta_{K_-}\bigl(\phi^\flat,\overline u\bigr)}\Bigr\rangle_T=\kappa\,\bigl\langle\Theta^{T\to S^-}_{\Phi',\Psi^\flat}(x),\ u\bigr\rangle,\qquad \phi^\flat=v_{\overline\Phi}\otimes\Psi^\flat\otimes\varphi^\circ.\qquad\text{(2)}
```

Here $`\Theta_{K_-}`$ is the [theta lift](../definitions/grh_space_lift.md), and the descent on the right has characters $`b(i,\cdot)`$, modulus $`\mathfrak m`$ and kernels $`k'_{\mathrm{false}},e_{l,-s}`$, which is exactly the descent in the statement. Define

```math
\Psi'=c\,\bar\kappa\,\Psi^\flat\colon\mathrm{Mat}_{N'\times N}(\mathcal O_E/\mathfrak m)\to\mathbb C .
```

It depends only on $`c,\kappa,\Psi`$, not on $`x`$ or $`y`$. Fix now $`y\in\mathcal A(S,e_{l,s})`$ and $`x\in\mathcal A(T,k'_{\mathrm{false}})`$.

**Step 2 (the lift as an integral).** By [forward and reverse theta lifts for a modulus datum along an edge](grh_is_arrow_mod_datum.md), applied to the edge family $`(a,e^{(\cdot)}_{l,s},k',\mathrm{false},\Phi)`$ with $`i`$, $`\mathfrak m`$, $`\Psi`$, the datum $`\phi`$ is an [arrow](../definitions/grh_is_arrow.md) from $`e^{(\mathrm{false})}_{l,s}=e_{l,s}`$ to $`k'_{\mathrm{false}}`$ for $`K`$. Hence, by [the form lift agrees with the theta lift on arrow data](grh_coe_form_lift.md), for every $`h\in G(E,s')`$,

```math
\Theta^{S\to T}_{\Phi,\Psi}(y)(h)=\Theta_K(\phi,y)(h)=\int_{G(E,s)}\theta(g,h)\,y(g)\,d\mu_S(g).\qquad\text{(3)}
```

**Step 3 (the conjugate lift from $`S^-`$).** Put $`u=y^-\in\mathcal A(S^-,e_{l,-s})`$. By the [definition](../definitions/grh_form_neg_equiv.md) of $`y\mapsto y^-`$, $`u(g^-)=y(g)`$ for every $`g\in G(E,s)`$. We use the integral identity of [automorphic forms and quotient integrals under reversal of signs](grh_is_form_neg_iff_and_integral_neg.md) with $`W=S`$ (signs $`s`$) and $`S^-`$ (signs $`-s`$) in the role of the space of signs $`-s`$. Its hypothesis, $`g^-\in\Gamma_{S^-}\iff g\in\Gamma_S`$, holds. Indeed, write $`S=(J,x_S)`$, so that $`S^-=(-J,\varepsilon_{\mathbb A}x_S)`$ by the [definition of the negation](../definitions/grh_space_neg.md). We have $`U(-J)(E)=U(J)(E)`$, because $`\gamma^*(-J)\gamma=-J`$ if and only if $`\gamma^*J\gamma=J`$. The idele $`\varepsilon_{\mathbb A}`$ is a scalar, so $`(\varepsilon_{\mathbb A}x_S)^{-1}\gamma(\varepsilon_{\mathbb A}x_S)=x_S^{-1}\gamma x_S`$. Finally, $`g\mapsto g^-`$ keeps every matrix component ([sign reversal](../definitions/grh_g_neg.md)). Hence for every $`h\in G(E,s')`$, using Step 0 and then (1),

```math
\begin{aligned}
\Theta_{K_-}(\phi^\flat,\overline u)(h)
&=\int_{G(E,-s)}\theta^{S^-,T}_{b(i,N),b(i,N')}[\Psi^\flat,\overline\Phi](g',h)\,\overline{u(g')}\,d\mu_{S^-}(g')\\
&=\int_{G(E,s)}\theta^{S^-,T}_{b(i,N),b(i,N')}[\Psi^\flat,\overline\Phi](g^-,h)\,\overline{u(g^-)}\,d\mu_S(g)\\
&=\int_{G(E,s)}\bar c\,\overline{\theta(g,h)\,y(g)}\,d\mu_S(g)
=\bar c\,\overline{\int_{G(E,s)}\theta(g,h)\,y(g)\,d\mu_S(g)}
=\bar c\,\overline{\Theta^{S\to T}_{\Phi,\Psi}(y)(h)} .
\end{aligned}
```

In the fourth equality we used two standard facts about Bochner integrals, each valid without any integrability assumption (both sides vanish in the nonintegrable case). First, a constant factor comes out of the integral. Second, $`\int\overline f=\overline{\int f}`$, because complex conjugation is a continuous real-linear isometry of $`\mathbb C`$, so $`\overline f`$ is integrable exactly when $`f`$ is (Mathlib `integral_conj`). The last equality is (3). Since $`|c|=1`$, conjugating gives

```math
\overline{\Theta_{K_-}(\phi^\flat,\overline u)(h)}=c\,\Theta^{S\to T}_{\Phi,\Psi}(y)(h)\qquad(h\in G(E,s')).\qquad\text{(4)}
```

**Step 4 (Petersson descent).** By (4) and the definition of the Petersson product, the left side of (2) is

```math
\Bigl\langle x,\ \overline{\Theta_{K_-}(\phi^\flat,\overline u)}\Bigr\rangle_T=\int_{G(E,s')}\overline{x(h)}\,c\,\Theta^{S\to T}_{\Phi,\Psi}(y)(h)\,d\mu_T(h)=c\,\bigl\langle x,\ \Theta^{S\to T}_{\Phi,\Psi}(y)\bigr\rangle .
```

So (2) reads

```math
c\,\bigl\langle x,\ \Theta^{S\to T}_{\Phi,\Psi}(y)\bigr\rangle=\kappa\,\bigl\langle\Theta^{T\to S^-}_{\Phi',\Psi^\flat}(x),\ y^-\bigr\rangle.\qquad\text{(5)}
```

**Step 5 (rescaling the datum).** The modulus datum is linear in its finite datum. Indeed, by its [definition](../definitions/grh_mod_datum.md), the inflation $`F_{\lambda\Psi_1}`$ equals $`\lambda F_{\Psi_1}`$. The naming operator $`\mathcal N_\Pi=C^{\mathrm H}_{V^-,\Pi}\circ G_\Pi`$ is a composition of linear maps, and the coefficients enter $`C^{\mathrm H}`$ linearly. Applying the resulting operator to $`\varphi^\circ`$ and integrating against $`v_{\Phi'}`$ through bounded operators commutes with scalars. So $`v_{\Phi'}\otimes(\lambda\Psi_1)\otimes\varphi^\circ=\lambda\,(v_{\Phi'}\otimes\Psi_1\otimes\varphi^\circ)`$. Since $`\Theta^{\mathrm{form}}_{K_-^{\mathrm{swap}}}`$ is bilinear ([definition](../definitions/grh_form_lift.md)), Step 0 gives

```math
\Theta^{T\to S^-}_{\Phi',\Psi'}(x)=c\,\bar\kappa\;\Theta^{T\to S^-}_{\Phi',\Psi^\flat}(x).
```

The inner product is conjugate-linear in its first argument, so, by (5) and $`\bar c c=|c|^2=1`$,

```math
\bigl\langle\Theta^{T\to S^-}_{\Phi',\Psi'}(x),\ y^-\bigr\rangle=\bar c\,\kappa\,\bigl\langle\Theta^{T\to S^-}_{\Phi',\Psi^\flat}(x),\ y^-\bigr\rangle=\bar c\,c\,\bigl\langle x,\ \Theta^{S\to T}_{\Phi,\Psi}(y)\bigr\rangle=\bigl\langle x,\ \Theta^{S\to T}_{\Phi,\Psi}(y)\bigr\rangle .
```

Since $`y`$ and $`x`$ were arbitrary and $`\Psi'`$ does not depend on them, $`\Psi'`$ has the required property. $`\blacksquare`$

## Formalization

```lean
lemma IsEdgeFamily.exists_adjoint_first_arrow {l k' Φ Φ'} (h : IsEdgeFamily a (kernelPair l s) k'
  false Φ) i {𝔪} Ψ : let b i n [Fintype n] := (a i n)⁻¹ * upsilonU1 ^ card n
  IsEdgeFamily b (kernelPair l (-s)) k' true Φ' → ∃ Ψ', ∀ y x, ⟪x, modLift S T (a i) (𝔪 := 𝔪) Φ Ψ _
    _ y⟫ = ⟪modDescent _ T (b i) (𝔪 := 𝔪) Φ' Ψ' (k' false) _ x, formNegEquiv S l y⟫ :=
```
