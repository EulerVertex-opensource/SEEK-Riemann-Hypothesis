---
type: lemma
title: "Integrality of the restriction of an integral column at good primes"
status: draft
source:
  kind: note
depends_on: [grh_is_lift_weight_kappa, grh_mem_raises_of_standard_data, grh_gauge_le_chain, grh_restrict_to_y_of_diag, grh_card_x, grh_is_open_int_gl, grh_mu0_has_weight]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_twist, grh_is_good_datum, grh_integral_columns, grh_data_b_mu, grh_gauge_le, grh_data_n_2, grh_translate_datum, grh_restrict_to_y, grh_standard_data, grh_admissible_translations, grh_data_lift_kernel, grh_raises, grh_jet_scale, grh_pi_places, grh_adele_extension, grh_af, grh_chain_comb, grh_chosen_level, grh_column_level, grh_data_pi, grh_data_stage, grh_has_weight, grh_kf, grh_pi_g_bar, grh_reduce_at_2, grh_star_stable, grh_tame_char_pow, grh_upsilon_u1, grh_weil_data]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.gaugeLe_one"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "246-250"
---

## Statement

Let $`P`$ be admissible parameters ([Definition A.363](../definitions/grh_parameters_2.md)) and $`D`$ admissible data ([Definition A.373](../definitions/grh_data_2.md)) for $`P`$, with $`m`$ theta lifts and CM field $`E`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`\vartheta\in\mathrm{Twist}`$ be a twist ([Definition A.308](../definitions/grh_data_twist.md)) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a good datum ([Definition A.394](../definitions/grh_is_good_datum.md)) for $`\vartheta`$, and let $`v\in\mathcal C_{\mathrm{int},\iota}`$ be an integral column ([Definition A.493](../definitions/grh_integral_columns.md)). Assume moreover that $`p\ne N`$, where $`N`$ is the chosen level prime ([Definition A.305](../definitions/grh_data_n_2.md)), and that $`p\ne d`$, where $`d`$ is the prime of $`P`$. Then the Weyl gauge (Definition 3.7 of the paper) of $`B_\mu(\vartheta,\Psi)(v)`$ at $`1`$ is bounded by $`1`$, where $`B_\mu(\vartheta,\Psi)`$ is the restriction map ([Definition A.495](../definitions/grh_data_b_mu.md)): for every $`g`$,

```math
\bigl\lVert B_\mu(\vartheta,\Psi)(v)(g)\bigr\rVert_{\iota_p,g}\le 1 .
```

## Proof

Write $`G_j=G_f(E,X_j)`$ and $`R_j=|X_j|`$, with $`Y_m`$ the index set for the restriction. By [Definition A.132](../definitions/grh_kf.md), the standard integral lattice stabilizer $`K_f(E,X_j)`$ is the intersection of $`G_j`$ with the integral general linear subgroup. The subring $`\widehat{\mathcal O}_E=\prod_w\mathcal O_{E_w}`$ is open in the finite adeles by the restricted-product topology ([Definition A.98](../definitions/grh_af.md)). Applying [Openness of the general linear subgroup over an open subring](grh_is_open_int_gl.md) with index set $`X_j`$, ring $`\mathbb A_{E,f}`$ and open subring $`\widehat{\mathcal O}_E`$ shows that the integral general linear subgroup is open. Hence $`K_f(E,X_j)`$ is open in $`G_j`$.

The column level $`K^{\mathrm{col}}_D(j)`$ is contained in $`K_f(E,X_j)`$ by [Definition A.388](../definitions/grh_column_level.md). Inside this stabilizer it is specified by identity reduction at the chosen places and agreement of the last row with the identity modulo $`\pi\widehat{\mathcal O}_E`$. The places in each of the two chosen-place families lie over the corresponding auxiliary prime $`g(i)`$, so each family is finite ([Definition A.385](../definitions/grh_chosen_level.md)). At such a place $`w`$, projection to $`E_w`$ is continuous and the residue classes in $`\mathcal O_{E_w}`$ are open cosets of its maximal ideal. Identity reduction is therefore an open condition on the finitely many matrix entries ([Definition A.108](../definitions/grh_reduce_at_2.md)). The last-row condition requires each entry difference to lie in $`\pi\mathcal O_{E_w}`$ at every finite place $`w`$. Away from the divisors of $`(\pi)`$, this is automatic on integral entries because $`\pi`$ is a local unit. By $`\pi\bar\pi=N`$ (see [Chosen algebraic integer whose product with its conjugate is the level](../definitions/grh_data_pi.md)), the finite places dividing the chosen algebraic integer $`\pi`$ [↗](../definitions/grh_pi_places.md) all lie above $`N`$, so there are finitely many. At each of these places, $`\pi\mathcal O_{E_w}`$ is open because multiplication by the nonzero $`\pi`$ is a homeomorphism of $`E_w`$ and $`\mathcal O_{E_w}`$ is open. The last-row condition is thus a finite intersection of open conditions. This proves that every $`K^{\mathrm{col}}_D(j)`$ is open in $`G_j`$, as required for the normalized lifts and their chain.

Let $`v_{x,j}=x\cdot\Upsilon_j`$ be the finite Heisenberg translate of the normalized vacuum ([Definition A.489](../definitions/grh_translate_datum.md)). Let $`f=\Theta^\Psi_{\vartheta,m}(v)`$ be the finite linear combination of theta-lift chains with these data and the tame character underlying $`\vartheta`$ ([Definition A.494](../definitions/grh_chain_comb.md)). The formulas for $`B_\mu`$ ([Definition A.495](../definitions/grh_data_b_mu.md)) and for the normalized restriction of algebraic forms from $`X_m`$ to $`Y_m`$ [↗](../definitions/grh_restrict_to_y.md) use the same block embedding, branching matrix and normalization scalar. Evaluating at every $`g\in G_f(E,Y_m)`$ gives

```math
B_\mu(\vartheta,\Psi)(v)=\mathrm{Res}^{X_m}_{Y_m}f.
```

**Claim 1.** For every $`x\in\mathrm{supp}\Psi`$ and every $`j`$, the datum $`v_{x,j}`$ belongs to $`\mathcal S^{\mathrm{std}}_{\pi_G}(V_j)`$, where $`V_j=\mathrm{Hom}(X_j,X_{j+1})`$.

*Proof of Claim 1.* By [Definition A.489](../definitions/grh_translate_datum.md), the translated datum is

```math
v_{x,j}=\mathrm{sc}(x_j)\varrho_{V_j}(\lambda_f(x_j))\theta^{\mathrm{vac}}_{V_j}.
```

This is a generator of the [standard integral data at a prime for the adelic Weil model](../definitions/grh_standard_data.md) when $`\pi_Gx_j`$ has integral entries at every place above $`p`$. Put $`L=\prod_{w\in Q}q_w`$. Goodness of $`\Psi`$ ([Definition A.394](../definitions/grh_is_good_datum.md)) gives admissibility for $`LN`$, so $`\pi_Gx_j`$ has integral entries at every $`w`$ with $`LN\notin\mathfrak p_w`$ ([Definition A.393](../definitions/grh_admissible_translations.md)). The scalar multiplying $`x_j`$ is the image of $`\pi_G`$ in $`E`$, obtained by conjugating the level element $`\overline{\pi_G}`$ used in the kernel scale ([Definition A.302](../definitions/grh_pi_g_bar.md)). At every $`w`$ above $`p`$, one has $`\mathfrak p_w\cap\mathbb Z=(p)`$ and $`p\nmid LN`$, since $`p`$ is coprime to $`L`$ and $`N`$ is a prime different from $`p`$. The required integrality thus holds at every place above $`p`$.

**Claim 2.** For every such $`x`$ and $`j`$, one has $`v_{x,j}\in S_{k_j}^{\le 1}(1,1)`$, where $`k_j=\mathcal K^X_{\vartheta,j}`$.

*Proof of Claim 2.* Write $`i=j+1`$. By [Definition A.492](../definitions/grh_data_lift_kernel.md), the kernel is the standard definite pair kernel on $`X_j,X_i`$ with source level $`K^{\mathrm{col}}_D(j)`$ and scale $`c\mathrm{per}_P(s_D)`$, where $`c=\overline{\pi_G}`$ and $`\mathrm{per}_P(s_D)`$ is the [Taylor expansion scale for theta functions](../definitions/grh_jet_scale.md). Its characters are

```math
\mu=\mu_i^0\vartheta_{\mathrm{aut}}^i,\qquad
a=\mu\,\upsilon_1^{\lfloor R_j/2\rfloor},\qquad
b=\mu\,\upsilon_1^{\lfloor R_i/2\rfloor}.
```

Here $`\vartheta_{\mathrm{aut}}`$ is the underlying automorphic character of the twist ([Definition A.308](../definitions/grh_data_twist.md)) and $`\upsilon_1`$ is the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md). The factors are continuous circle-valued characters trivial on the rational norm-one elements, and their products and powers have the same properties.

Write $`w_i(\tau)=w^{\mathrm{stage}}(i,\tau)`$. By Weight and tame part of the norm-one adelic character $`\mu_j^0`$ [↗](grh_mu0_has_weight.md), $`\mu_i^0`$ has weight $`-w_i`$ and tame part $`(\omega_w^i)_w`$. The twist power has weight zero and tame part $`(\psi_w^i)_w`$ by [Definition A.308](../definitions/grh_data_twist.md) and [Natural powers of a tame character](../definitions/grh_tame_char_pow.md). For a norm-one adele $`u`$ with integral finite part, $`u_f^{-1}=\overline{u_f}`$ is also integral, so its finite components are units. At infinity $`|u_\tau|=1`$, so the splitting-character formula in [Definition A.85](../definitions/grh_weil_data.md) gives $`\upsilon_1(u)=\prod_{\tau\mid\infty}u_\tau`$. Multiplying the character formulas gives, for $`R=R_j`$ and $`R=R_i`$,

```math
(\mu\upsilon_1^{\lfloor R/2\rfloor})(u)
=\left(\prod_{\tau\mid\infty}u_\tau^{\lfloor R/2\rfloor-w_i(\tau)}\right)
 \prod_{w:\,\eta_w\ne1}\eta_w(\mathrm{red}_w(u_f)),
\qquad \eta_w=\omega_w^i\psi_w^i.
```

The support of $`\eta`$ lies in the union of the two finite tame supports. The formula therefore gives the required weights in the sense of [Definition A.200](../definitions/grh_has_weight.md), with the same tame family for both characters.

By [Cardinality of the basis index set](grh_card_x.md), $`R_j=n_D(j)`$. The stage determinant formula in [Definition A.383](../definitions/grh_data_stage.md) gives $`e_a(\tau)=\lfloor R_j/2\rfloor-w_i(\tau)=e_i(\tau)`$. The weight of $`b`$ is $`e_b(\tau)=\lfloor R_i/2\rfloor-w_i(\tau)`$. By [The column counts give a lift weight at every successive rank](grh_is_lift_weight_kappa.md), one has $`R_j<R_i`$, the multiplicities at heights strictly between $`R_j`$ and $`R_i`$ vanish, and $`e_j(\tau)=e_b(\tau)+\kappa_\tau(R_j)`$. Thus $`(\kappa,e_b,e_j)`$ is the required lift weight. The standard-data bound and the chain bound use the same index sets, multiplicities and determinant exponents $`e_j,e_{j+1}`$ (see A $`p`$-adic Weyl gauge bound for standard theta data [↗](grh_mem_raises_of_standard_data.md) and A $`p`$-adic gauge bound for a chain of modified theta lifts [↗](grh_gauge_le_chain.md)). The source and target gauges of the standard-data bound therefore equal the corresponding stage gauges of the chain at every evaluation point.

Take $`\delta=\pi_G\in\mathcal O_{K_P}`$. It is nonzero because $`\pi_G\overline{\pi_G}=g(0)g(1)`$ is a product of primes ([Definition A.373](../definitions/grh_data_2.md)). By Claim 1, A $`p`$-adic Weyl gauge bound for standard theta data [↗](grh_mem_raises_of_standard_data.md) applies to $`v_{x,j}`$. With $`L'=|\kappa|_{<R_i}`$, it gives the raising constant

```math
\left(\frac{|\iota_p(\overline{\pi_G})|_p}{|\iota_p(\overline{\pi_G}d)|_p}\right)^{L'}
=|\iota_p(d)|_p^{-L'}=1.
```

The numerator cancels because $`\iota_p`$ is an embedding and $`\pi_G\ne0`$, and $`|\iota_p(d)|_p=1`$ since $`d`$ is a prime different from $`p`$. This proves Claim 2 by the definition of the [additive submonoid of kernel data satisfying a Weyl gauge bound](../definitions/grh_raises.md).

Apply the chain bound with $`t_j=\mathrm{id}`$, $`d_j=1`$ and $`r(j)=0`$ for every $`j`$. The identity operators commute with the kernel actions, Claim 2 supplies the raising hypothesis, and $`v\in\mathcal C_{\mathrm{int},\iota}`$ gives the initial level invariance and gauge bound ([Definition A.493](../definitions/grh_integral_columns.md)). Goodness of $`\Psi`$ and coprimality of $`p`$ with $`L`$ hold by assumption. The resulting form is $`f`$, and its Weyl gauge at translate $`1`$ is bounded by $`p^0=1`$.

Apply the diagonal gauge transfer (A diagonal gauge bound transfers to the restriction to $`Y_m`$ [↗](grh_restrict_to_y_of_diag.md)) with the identity in $`G_m`$ as the translate. For every infinite place $`\tau`$, the place $`\mathfrak P_\tau`$ induced by the composition of the embedding at $`\tau`$ with $`\iota_p`$ lies above $`p`$. The conjugate place $`\overline{\mathfrak P_\tau}`$ also lies above $`p`$ because its prime ideal is the inverse image under complex conjugation (as in [Definition A.115](../definitions/grh_star_stable.md)), which fixes the rational integers. Every place in $`\mathcal P_\pi`$, the finite places dividing the chosen algebraic integer $`\pi`$ [↗](../definitions/grh_pi_places.md), lies above $`N`$ because $`\pi\bar\pi=N`$. Thus $`p\ne N`$ gives $`\overline{\mathfrak P_\tau}\notin\mathcal P_\pi`$, so $`u_\tau=1`$. The extension of a $`p`$-adic embedding to finite adeles [↗](../definitions/grh_adele_extension.md) is unital and therefore sends the identity matrix to $`\mathrm{diag}(I,1)`$, as required by the transfer. Hence for every $`g\in G_f(E,Y_m)`$,

```math
\bigl\lVert B_\mu(\vartheta,\Psi)(v)(g)\bigr\rVert_{\iota_p,g}
=\bigl\lVert(\mathrm{Res}^{X_m}_{Y_m}f)(g)\bigr\rVert_{\iota_p,g}
\le 1.
```

## Formalization

```lean
lemma Data.IsGoodDatum.gaugeLe_one (hN : p ≠ D.N) (hd : p ≠ P.d) : GaugeLe 1 1 (Bμ ϑ Ψ v) :=
```
