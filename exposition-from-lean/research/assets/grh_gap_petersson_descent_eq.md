---
type: lemma
title: "Petersson descent identity for edge families"
status: draft
source:
  kind: note
depends_on: [grh_exists_lift_eq_real_conv, grh_is_arrow_mod_datum, grh_coe_form_lift, grh_integral_lift_eq_integral_descent, grh_gap_petersson_real_conv_real_conv]
uses_definitions: [grh_weil_data, grh_space_2, grh_aut_char, grh_is_edge_family, grh_modulus_2, grh_space_lift, grh_pair_theta_ker, grh_mod_datum, grh_poly_vector, grh_space_petersson, grh_mod_descent, grh_mod_lift, grh_form_lift, grh_is_arrow, grh_space_form, grh_space_is_form, grh_is_cusp_kernel, grh_theta_kernel, grh_theta_kernel_swap, grh_rapid_functions, grh_space_quot_measure, grh_g_inf_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsEdgeFamily.petersson_descent_eq"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "433-439"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md). Let $`n,n'`$ be finite index sets with signs $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$, let $`I`$ be an index set and $`a(i,J)\in\widehat{[U(1)]}`$ [characters of the norm-one adeles](../definitions/grh_aut_char.md) for $`i\in I`$ and finite index sets $`J`$, let $`k`$ and $`k'`$ be Boolean-indexed families of functions on $`G_\infty(E,s)`$ and $`G_\infty(E,s')`$, let $`d`$ be a Boolean, and let $`P`$ be a complex polynomial in the variables indexed by $`V_E^\infty\times(n'\times n)`$. Assume that $`(a,k,k',d,P)`$ is an [edge family](../definitions/grh_is_edge_family.md).

Then for every complex polynomial $`Q`$ in the same variables there is $`\kappa\in\mathbb C`$ with the following property. For every $`i\in I`$, all [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) $`S`$ on $`(n,s)`$ and $`T`$ on $`(n',s')`$, every [modulus](../definitions/grh_modulus_2.md) $`\mathfrak m`$, every $`\Psi\colon\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$, every form $`y`$ of type $`k_{\neg d}`$ on $`S`$ and every form $`z`$ of type $`k'_{\neg d}`$ on $`T`$,

```math
\Bigl\langle z,\ \overline{\Theta_K\bigl(\phi_Q,\overline y\bigr)}\Bigr\rangle_T=\kappa\,\bigl\langle\Theta^{T\to S}_{P,\Psi}(z),\ y\bigr\rangle_S ,
```

where $`K=\mathcal K^{S,T}_{a(i,n),a(i,n')}`$ is the [pair theta kernel](../definitions/grh_pair_theta_ker.md), $`\phi_Q=v_Q\otimes\Psi\otimes\varphi^\circ`$ is the [modulus datum](../definitions/grh_mod_datum.md) built from the [polynomial vector](../definitions/grh_poly_vector.md) $`v_Q`$, $`\Theta_K`$ is the [theta lift](../definitions/grh_space_lift.md), $`\Theta^{T\to S}_{P,\Psi}`$ is the [modular theta descent](../definitions/grh_mod_descent.md) with characters $`a(i,\cdot)`$, modulus $`\mathfrak m`$ and kernels $`k'_{\neg d},k_{\neg d}`$, and the brackets are [Petersson products](../definitions/grh_space_petersson.md).

## Proof

Throughout, $`\langle F,F'\rangle_V=\int\overline{F}\,F'\,d\mu_V`$ is the Petersson product of underlying functions, with the convention that a nonintegrable integrand has integral $`0`$. For a function $`\beta`$ on $`G_\infty`$ and $`F`$ on the adelic group, $`R_\infty(\beta)F(g)=\int_{G_\infty}\beta(u)F(g(u,1))\,du`$ is the right convolution, and $`\underline F`$ is the underlying function of a form $`F`$. We use repeatedly that the Bochner integral commutes with complex conjugation, $`\int\overline f=\overline{\int f}`$; this holds for every $`f`$, since $`f`$ is integrable exactly when $`\overline f`$ is, and both sides are $`0`$ otherwise.

**Step 1 (setup).** By the definition of an [edge family](../definitions/grh_is_edge_family.md), for every Boolean $`b`$ the functions $`k_b`$ and $`k'_b`$ are [cusp kernels](../definitions/grh_is_cusp_kernel.md) of order $`0`$, and $`k_{\neg b}=\overline{k_b}`$, $`k'_{\neg b}=\overline{k'_b}`$ pointwise. Taking $`b=\neg d`$ gives $`k_d=\overline{k_{\neg d}}`$ and $`k'_d=\overline{k'_{\neg d}}`$. Put $`e=k'_{\neg d}`$; it is a cusp kernel of order $`0`$ on $`G_\infty(E,s')`$, so it is integrable, $`e(1)\ne0`$ and $`e(u^{-1})=\overline{e(u)}`$.

Fix $`Q`$. By the [uniform archimedean convolution for polynomial theta lifts in an edge family](grh_exists_lift_eq_real_conv.md) there is $`\alpha\in C_c(G_\infty(E,s'),\mathbb C)`$ such that for every $`i,S,T,\mathfrak m,\Psi`$ and every form $`w`$ of type $`k_d`$ on $`S`$,

```math
\Theta_{K}\bigl(\phi_Q,\underline w\bigr)=R_\infty(\alpha)\,\underline{\Theta^{S\to T}_{P,\Psi}(w)},
```

where $`K=\mathcal K^{S,T}_{a(i,n),a(i,n')}`$ and $`\Theta^{S\to T}_{P,\Psi}`$ is the [theta lift with polynomial and residue-ring data](../definitions/grh_mod_lift.md) for the characters $`a(i,\cdot)`$, the modulus $`\mathfrak m`$ and the kernels $`k_d,k'_d`$. Define

```math
\kappa=\int_{G_\infty(E,s')}\int_{G_\infty(E,s')}\overline{e(x)}\;\overline{\alpha(u)}\;\frac{\overline{e(x^{-1}u)}}{e(1)}\,du\,dx .
```

It depends only on $`Q`$ (through $`\alpha`$) and on the fixed data $`k',d`$, not on $`i,S,T,\mathfrak m,\Psi,y,z`$. Now fix these, and write $`L=\Theta^{S\to T}_{P,\Psi}\colon\mathcal A(S,k_d)\to\mathcal A(T,k'_d)`$ and $`D=\Theta^{T\to S}_{P,\Psi}\colon\mathcal A(T,k'_{\neg d})\to\mathcal A(S,k_{\neg d})`$ for the descent of the statement, which by the definition of the [modular theta descent](../definitions/grh_mod_descent.md) is the [form lift](../definitions/grh_form_lift.md) $`\Theta^{\mathrm{form}}_{K^{\mathrm{sw}}}(\phi_P,\cdot)`$ by the [swapped kernel](../definitions/grh_theta_kernel_swap.md), while $`L=\Theta^{\mathrm{form}}_K(\phi_P,\cdot)`$. Here $`\phi_P=v_P\otimes\Psi\otimes\varphi^\circ`$.

**Claim 1.** Let $`V`$ be a space, $`b`$ a function on its archimedean group and $`F`$ a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`b`$. Then $`\overline F`$ is a bounded automorphic form of type $`\overline b`$.

*Proof.* Continuity, left $`\Gamma_V`$-invariance, right invariance under an open subgroup of the finite group, and boundedness pass from $`F`$ to $`\overline F`$. If $`\overline b`$ is integrable then so is $`b=\overline{\overline b}`$, hence $`R_\infty(b)F=F`$, and for every $`g`$

```math
R_\infty(\overline b)\overline F(g)=\int\overline{b(u)}\,\overline{F(g(u,1))}\,du=\overline{R_\infty(b)F(g)}=\overline{F(g)}.
```

So condition 5 holds for $`\overline F`$ and $`\overline b`$. $`\square`$

By Claim 1 and Step 1, $`\overline y`$ (with $`y`$ of type $`k_{\neg d}`$) is a form of type $`\overline{k_{\neg d}}=k_d`$ on $`S`$, and for every form $`G`$ of type $`k'_d`$ on $`T`$, $`\overline G`$ is a form of type $`\overline{k'_d}=k'_{\neg d}=e`$ on $`T`$. In particular

```math
F':=\overline{\underline{L\overline y}}\quad\text{is a form of type }e\text{ on }T.
```

**Claim 2.** $`\langle\underline{Dz},y\rangle_S=\langle z,F'\rangle_T`$.

*Proof.* By the [forward and reverse theta lifts for a modulus datum along an edge](grh_is_arrow_mod_datum.md), $`\phi_P`$ is an [arrow](../definitions/grh_is_arrow.md) from $`k_d`$ to $`k'_d`$ for $`K`$, and an arrow from $`k'_{\neg d}`$ to $`k_{\neg d}`$ for $`K^{\mathrm{sw}}`$. The first arrow gives that $`\overline y`$ (a form of type $`k_d`$) is [rapidly decreasing](../definitions/grh_rapid_functions.md) on $`S`$, and by [the agreement of the form lift with the theta lift on arrow data](grh_coe_form_lift.md), $`\underline{L\overline y}=\Theta_K(\phi_P,\overline y)`$. The second arrow gives that $`z`$ is rapidly decreasing on $`T`$, and, by the same agreement applied to the theta kernel $`K^{\mathrm{sw}}`$ for $`(T,S)`$, $`\underline{Dz}=\Theta_{K^{\mathrm{sw}}}(\phi_P,z)`$. Since [theta lifts for a kernel and its swap are transposes](grh_integral_lift_eq_integral_descent.md), applied to $`\phi_P`$, the rapid functions $`\overline y`$ on $`S`$ and $`z`$ on $`T`$, and the kernel $`K`$,

```math
\int_{G(E,s')}z(h)\,\Theta_K(\phi_P,\overline y)(h)\,d\mu_T(h)=\int_{G(E,s)}\overline{y(g)}\,\Theta_{K^{\mathrm{sw}}}(\phi_P,z)(g)\,d\mu_S(g).
```

Using conjugation of integrals twice,

```math
\langle\underline{Dz},y\rangle_S=\overline{\int\underline{Dz}\;\overline y\,d\mu_S}
=\overline{\int z\;\underline{L\overline y}\,d\mu_T}
=\int\overline z\;\overline{\underline{L\overline y}}\,d\mu_T=\langle z,F'\rangle_T. \qquad\square
```

**Step 2 (the left side).** Apply the identity of Step 1 with $`w=\overline y`$, which is a form of type $`k_d`$ by Claim 1. It gives $`\Theta_K(\phi_Q,\overline y)=R_\infty(\alpha)\underline{L\overline y}`$. Conjugating pointwise, by conjugation of integrals,

```math
\overline{\Theta_K(\phi_Q,\overline y)(g)}=\int\overline{\alpha(u)}\;\overline{\underline{L\overline y}(g(u,1))}\,du=R_\infty(\overline\alpha)F'(g).
```

Since $`e`$ is integrable and $`z`$ is a form of type $`e`$, condition 5 of the definition of forms gives $`z=R_\infty(e)z`$. Hence the left side of the statement is

```math
\Bigl\langle z,\overline{\Theta_K(\phi_Q,\overline y)}\Bigr\rangle_T=\bigl\langle R_\infty(e)z,\;R_\infty(\overline\alpha)F'\bigr\rangle_T .
```

**Step 3 (two convolutions).** The function $`\overline\alpha`$ is continuous with compact support, hence integrable for the product Haar measure on $`G_\infty(E,s')`$, which is finite on compact sets; $`e`$ is integrable by Step 1. Apply the [Petersson product of two archimedean convolutions of forms](grh_gap_petersson_real_conv_real_conv.md) on $`V=T`$ with the cusp kernel $`e`$ of order $`0`$, the forms $`z`$ and $`F'`$ of type $`e`$, and the integrable functions $`e`$ and $`\overline\alpha`$:

```math
\bigl\langle R_\infty(e)z,\;R_\infty(\overline\alpha)F'\bigr\rangle_T=\left(\int\int\overline{e(x)}\;\overline{\alpha(u)}\;\frac{\overline{e(x^{-1}u)}}{e(1)}\,du\,dx\right)\langle z,F'\rangle_T=\kappa\,\langle z,F'\rangle_T .
```

**Step 4 (conclusion).** By Steps 2 and 3 and Claim 2,

```math
\Bigl\langle z,\overline{\Theta_K(\phi_Q,\overline y)}\Bigr\rangle_T=\kappa\,\langle z,F'\rangle_T=\kappa\,\bigl\langle\Theta^{T\to S}_{P,\Psi}(z),y\bigr\rangle_S .
```

Since $`\kappa`$ was fixed before $`i,S,T,\mathfrak m,\Psi,y,z`$, this proves the statement. $`\blacksquare`$

## Formalization

```lean
lemma IsEdgeFamily.petersson_descent_eq Q : ∃ κ, ∀ i S T 𝔪 x y z,
  T.petersson z.1 (star (lift (pairThetaKer S T (a i n) (a i n')) (modDatum S T
  𝔪 x (polyVector _ Q)) (star y.1))) = κ * inner ℂ (modDescent S T (a i) P x (k' !d) (k !d) z) y :=
```
