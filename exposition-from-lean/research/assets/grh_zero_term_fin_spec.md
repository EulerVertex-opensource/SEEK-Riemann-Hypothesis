---
type: lemma
title: "The finite zero-term operator preserves finite parts and separates the translated zero term"
status: draft
source:
  kind: note
depends_on: [grh_rho_fin_vec_mem_finite_part, grh_space_omega_u3f1, grh_omega_mem_finite_part, grh_proj_real_of_mem_finite_part, grh_exists_rho_integrated_eq, grh_omega_integrated, grh_gap_exists_is_adapted_and_frame_eq, grh_gap_mixed_term_omega_vac_elem, grh_gap_exists_real_zero_term, grh_zero_term_rho_k_adelic, grh_u3f1_apply, grh_data_ext]
uses_definitions: [grh_space_finite_part, grh_zero_term_fin, grh_space_u3f1, grh_integrated, grh_fin_heis_op, grh_fin_coord, grh_space_omega, grh_weil_data, grh_is_vacuum_model, grh_adelic_heis, grh_vacuum_measure, grh_vacuum_fn, grh_real_heis, grh_real_signs, grh_splitting_zero_term, grh_i_adelic, grh_k_adelic, grh_real_weil, grh_proj_real, grh_fin_vec_2, grh_semichar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zeroTermFin_spec"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "28-37"
  statement_hash: "d97374b8cf89"
  proof_hash: "4ef0710de3b1"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A=\mathbb A_E`$ and $`\mathbb A_f=\mathbb A_{E,f}`$, and let $`\alpha\in\mathbb A_f^\times`$ be the finite idele specified by the Weil data. Let $`n,n_0,p`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$ be sign functions. Let $`V`$ and $`V_0`$ be the framed Hermitian spaces of these respective signs. Thus each space has a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is diagonal with the specified signs at every infinite place and the identity at the finite places.

Let $`D`$ be a splitting of $`V`$ over $`V_0`$ indexed by $`p`$. In terms of the Gram matrices $`J,J_0`$, its data are $`k,l\in\mathrm{Mat}_{n\times p}(E)`$ and $`i\in\mathrm{Mat}_{n\times n_0}(E)`$ satisfying

```math
k^*Jk=l^*Jl=0,\qquad l^*Jk=1,\qquad i^*Ji=J_0,\qquad i^*Jk=i^*Jl=0,\qquad |n|=|n_0|+2|p|.
```

For $`U=V,V_0`$, write $`\mathcal S(U)`$ for the adelic [vacuum model](../definitions/grh_is_vacuum_model.md) of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s_U}`$ with the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$ and the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$, where $`s_U`$ is the sign function of $`U`$. Write $`\mathcal F_U`$ for the archimedean vacuum model of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{(s_U)_\infty}`$, where $`(s_U)_\infty`$ is the [sign function on pairs of an infinite place and a coordinate](../definitions/grh_real_signs.md). Its coordinates are indexed by pairs $`(\tau,j)`$ of an infinite place and a coordinate of $`U`$, with sign $`s_U(j)`$. In these coordinates, if $`S`$ is the diagonal matrix of repeated signs and $`d`$ is the number of coordinates, the model consists of the complex-valued functions integrable for $`d\mu=\pi^{-d}\,d\mathrm{vol}`$ and satisfying, at every $`x`$,

```math
v(x)=\int v(z)\exp\!\left(\frac{x^*Sz-z^*Sx}{2}\right)e^{-\lVert x-z\rVert^2/2}\,d\mu(z).
```

Write $`I_U(v)`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) on $`\mathcal S(U)`$, and $`\varrho_U(y)`$ for the [adelic Heisenberg operator](../definitions/grh_space_u3f1.md). Write $`H_U(a)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f(a)`$ of $`U`$ and $`\mathcal W_f(U)`$ for the [finite part](../definitions/grh_space_finite_part.md), the complex span of $`H_U(a)\varphi^\circ_U`$ over all finite adelic vectors $`a`$ indexed by the coordinates of $`U`$, with $`\varphi^\circ_U`$ the vacuum vector. For $`y\in\mathbb A^n`$ put $`c_f(y)=\alpha^{-1}y_f`$, coordinatewise, the [finite coordinates](../definitions/grh_fin_coord.md) of $`y`$.

Let $`Z_D:\mathcal S(V)\to\mathcal S(V_0)`$ be the bounded [zero-term operator](../definitions/grh_splitting_zero_term.md) along $`k`$. In the model's theta evaluation, its value on $`f`$ at $`a\in\mathbb A^{n_0}`$ is the Haar probability mean of $`f(\tilde\iota\,a+\tilde k\,b)`$ at the chosen representatives of $`b\in\mathbb A^p/E^p`$, where $`\tilde\iota`$ and $`\tilde k`$ are the [splitting embedding](../definitions/grh_i_adelic.md) and the [isotropic frame](../definitions/grh_k_adelic.md) in standard adelic coordinates. Let $`g=(g_\infty,g_f)`$ be the adapted element for $`t=1`$ fixed in the definition of the finite zero term, let $`\phi`$ be the Gaussian vacuum vector of $`\mathcal F_V`$, and put

```math
C_D=Z^{\mathrm{fin}}_D=Z_D\circ I_V\Bigl(\omega^\infty_{s_\infty}\bigl(\textstyle\bigoplus_\tau g_{\infty,\tau}\bigr)\phi\Bigr),
```

the [finite zero-term map](../definitions/grh_zero_term_fin.md), where $`\bigoplus_\tau`$ is the block-diagonal sum of the archimedean components and $`\omega^\infty`$ is the [Fock-model Weil representation](../definitions/grh_real_weil.md).

Then $`C_Df\in\mathcal W_f(V_0)`$ for every $`f\in\mathcal W_f(V)`$. Moreover, for every $`y\in\mathbb A^n`$ and every $`v\in\mathcal F_V`$ there exists $`v_0\in\mathcal F_{V_0}`$ such that for every $`f\in\mathcal S(V)`$,

```math
Z_D\bigl(\varrho_V(y)I_V(v)f\bigr)
=I_{V_0}(v_0)\bigl(C_D(H_V(c_f(y))f)\bigr).
```

## Proof

The element $`g`$ is adapted to $`D`$ at $`t=1`$ by [the existence of adapted elements with prescribed frame for a splitting](grh_gap_exists_is_adapted_and_frame_eq.md). Write $`\omega=\omega_V`$ for the [adelic Weil representation](../definitions/grh_space_omega.md), $`P=I_V(\phi)=P^\infty_V`$ for the [real vacuum projection](../definitions/grh_proj_real.md), $`A=Z_D\circ\omega(g)`$, and $`K=\omega(1,g_f)`$. Since $`\omega`$ is a representation, $`K^{-1}=\omega(1,g_f^{-1})`$. Set $`B(u)=\omega^\infty_{s_\infty}(\bigoplus_\tau u_\tau)`$ for an archimedean unitary element $`u`$. By the [equivariance of the integrated Fock action under the adelic Weil representation](grh_omega_integrated.md), for every $`w\in\mathcal F_V`$ and $`b\in\mathcal S(V)`$,

```math
\omega(g)I_V(w)b=I_V(B(g_\infty)w)Kb.
```

Taking $`w=\phi`$ and applying $`Z_D`$ gives $`AP=C_DK`$.

To see that $`A(\mathcal W_f(V))\subseteq\mathcal W_f(V_0)`$, use the mixed-model terms $`Z_D(x)=Z_D\circ\varrho_V(\tilde\ell\,x)`$ for $`x\in\mathbb A^p`$, where $`\tilde\ell`$ is the isotropic frame $`l`$ in standard adelic coordinates. In particular, $`Z_D(0)=Z_D`$ because the Heisenberg operator at zero is the identity. The [adapted-vacuum identity for mixed terms](grh_gap_mixed_term_omega_vac_elem.md) gives a scalar $`c\ne0`$ such that

```math
Z_D(x)\,\omega(g)\varphi^\circ_V=c\,|\varphi^\circ_{\mathbb A}(x)|^2 \varphi^\circ_{V_0}\qquad(x\in\mathbb A^p).
```

For a finite adelic vector $`a\in\mathbb A_f^n`$, let $`\lambda_f(a)=(0,\alpha a)`$ coordinatewise be the [finite-place vector embedding](../definitions/grh_fin_vec_2.md). By definition $`H_V(a)=\mathrm{sc}(a)\varrho_V(\lambda_f(a))`$, where the [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}`$ is unit-modulus because it is obtained from the circle-valued finite additive character. Put $`y'=g\,\lambda_f(a)`$, using the adelic matrix of $`g`$. This vector has zero archimedean component, since matrix multiplication over the adeles acts componentwise. Since [the adelic Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md),

```math
A(H_V(a)\varphi^\circ_V)=\mathrm{sc}(a)Z_D(0)\varrho_V(y')\omega(g)\varphi^\circ_V.
```

For the given splitting $`D`$ and every $`b\in\mathbb A^p`$, [invariance along the isotropic frame](grh_zero_term_rho_k_adelic.md) gives $`Z_D\varrho_V(\tilde k b)=Z_D`$. Indeed, isotropy of $`\tilde k`$ and orthogonality to $`\tilde\iota`$ make the translation phase trivial in the zero-term average. Rational theta invariance makes the integrand periodic modulo $`E^p`$, so translating the quotient variable by $`b`$ preserves its Haar mean.

For $`w,z\in\mathbb A^{n_0}`$, evaluate $`Z_D\varrho_V(\tilde\iota w)f`$ at $`z`$. In the average over $`u`$, the [pointwise Heisenberg formula](grh_u3f1_apply.md) at $`\tilde\iota z+\tilde k u`$ gives the phase $`\beta_{V_0}(z,w)`$, since $`\tilde\iota`$ is isometric and its image is orthogonal to $`\tilde k`$. The translated argument is $`\tilde\iota(z+w)+\tilde k u`$. Its mean therefore gives
```math
(Z_D\varrho_V(\tilde\iota w)f)(z)=\beta_{V_0}(z,w)(Z_D f)(z+w)=(\varrho_{V_0}(w)Z_D f)(z).
```
Here $`\beta_{V_0}`$ is the bicharacter for $`V_0`$. Equality at every $`z`$ gives $`Z_D\varrho_V(\tilde\iota w)=\varrho_{V_0}(w)Z_D`$ by [extensionality in the theta realization](grh_data_ext.md).

Write any $`y\in\mathbb A^n`$ in splitting coordinates as $`y=\tilde\ell a_\ell+\tilde\iota w+\tilde k b`$, and let $`\beta_1`$ be the adelic Heisenberg bicharacter on $`\mathbb A^p`$ with all signs $`1`$. For any $`x\in\mathbb A^p`$, the Heisenberg product $`\varrho_V(\tilde\ell x)\varrho_V(y)`$ has phase $`\beta_1(x,b)`$, since $`\tilde\ell`$ is isotropic, is orthogonal to $`\tilde\iota`$, and pairs with $`\tilde k`$ by the identity. The ordered product $`\varrho_V(\tilde k b)\varrho_V(\tilde\iota w)\varrho_V(\tilde\ell(x+a_\ell))`$ has the same total translation and phase $`\beta_1(b,x+a_\ell)`$. The ratio of the phases is $`\beta_1(x,b)\beta_1(x+a_\ell,b)=\beta_1(2x+a_\ell,b)`$ by alternation and biadditivity. Applying $`Z_D`$ and the two identities above gives the mixed-model law

```math
Z_D(x)\varrho_V(y)=\beta_1(2x+a_\ell,b)\,\varrho_{V_0}(w)Z_D(x+a_\ell).
```

Apply this law at $`x=0`$ and $`y=y'`$. It expresses $`Z_D(0)\varrho_V(y')\omega(g)\varphi^\circ_V`$ as a scalar multiple of

```math
\varrho_{V_0}(\tilde\iota^{\vee}y')\,Z_D(\tilde\ell^{\vee}y')\omega(g)\varphi^\circ_V,
```

where $`\tilde\iota^{\vee}`$ and $`\tilde\ell^{\vee}`$ are the complement coordinate and the $`l`$-coordinate of the adelic splitting. By the adapted-vacuum identity this is itself a scalar multiple of $`\varrho_{V_0}(z)\varphi^\circ_{V_0}`$, where $`z=\tilde\iota^{\vee}y'`$. The adelic matrix $`\tilde\iota^{\vee}`$ preserves the zero archimedean component, so $`z=\lambda_f(c_f(z))`$. Consequently $`H_{V_0}(c_f(z))\varphi^\circ_{V_0}`$ equals $`\varrho_{V_0}(z)\varphi^\circ_{V_0}`$ times a unit-modulus scalar. Thus $`A(H_V(a)\varphi^\circ_V)\in\mathcal W_f(V_0)`$. Linearity extends this inclusion from the generators to $`\mathcal W_f(V)`$.

Now take $`f\in\mathcal W_f(V)`$. Since [the finite adelic unitary group preserves the finite part](grh_omega_mem_finite_part.md), $`K^{-1}f\in\mathcal W_f(V)`$, and since [the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md), $`P K^{-1}f=K^{-1}f`$. Hence

```math
C_D f=AP K^{-1}f=A K^{-1}f\in\mathcal W_f(V_0).
```

For the second assertion, fix $`y\in\mathbb A^n`$ and $`v\in\mathcal F_V`$. By the [factorization of adelic Heisenberg translation on integrated vectors](grh_exists_rho_integrated_eq.md) there is $`w\in\mathcal F_V`$ such that, with $`H_y=H_V(c_f(y))`$,

```math
\varrho_V(y)I_V(v)f=I_V(w)H_yf\qquad(f\in\mathcal S(V)).
```

Apply [the existence of an archimedean zero term for an adapted element](grh_gap_exists_real_zero_term.md) to the mixed terms $`Z_D(\cdot)`$, their mixed-model law, and the adapted element $`g`$. Since $`Z_D(0)=Z_D`$, this gives a map $`L:\mathcal F_V\to\mathcal F_{V_0}`$ with

```math
A I_V(u)b=I_{V_0}(Lu)APb\qquad(u\in\mathcal F_V,\ b\in\mathcal S(V)).
```

Set $`u=B(g_\infty^{-1})w`$ and $`v_0=Lu`$. Since the block-diagonal sum and the Fock-model Weil representation are homomorphisms, $`B(g_\infty)u=w`$. For arbitrary $`f\in\mathcal S(V)`$ take $`b=K^{-1}H_yf`$. The integrated Weil identity gives $`\omega(g)I_V(u)b=I_V(w)H_yf`$. Combining the identities yields

```math
\begin{aligned}
Z_D\bigl(\varrho_V(y)I_V(v)f\bigr)
&=Z_D\bigl(I_V(w)H_yf\bigr)\\
&=A I_V(u)b\\
&=I_{V_0}(v_0)APb\\
&=I_{V_0}(v_0)C_D(H_yf).
\end{aligned}
```

The choices of $`w`$, $`u`$, and $`v_0`$ preceded the choice of $`f`$, so this is the required identity for all $`f`$ with the same $`v_0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L28-L37)

```lean
lemma zeroTermFin_spec : (∀ f ∈ V.finitePart, zeroTermFin D f ∈ V₀.finitePart) ∧ ∀ y v, ∃ v₀, ∀ f,
  D.zeroTerm (V.ϱ y (V.integrated v f)) = V₀.integrated
  v₀ (zeroTermFin D (V.finHeisOp (finCoord y) f)) := by
  have h := (D.exists_isAdapted_and_frame_eq 1).choose_spec.1; set g := Exists.choose _
  cases h.mixedTerm_omega_vacElem
  use fun f hf ↦ ((D.zeroTerm ∘L V.ω g).1.map_span_le ..).2
    (by aesop (add simp [rho_finVec_mem_finitePart, finHeisOp,
    ω_ϱ])) ⟨_, omega_mem_finitePart g.2⁻¹ (projReal_of_mem_finitePart hf ▸ hf), by simp [g]⟩,
    (V.exists_rho_integrated_eq · · |>.imp' _ fun w e f ↦ by simpa [e, g] using
    (V.omega_integrated g⁻¹ w _ ▸ (h.exists_real_zeroTerm D.isMixedLaw_mixedTerm).choose_spec .. :))
```
