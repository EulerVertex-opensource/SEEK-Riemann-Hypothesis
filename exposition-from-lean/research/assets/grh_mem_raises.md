---
type: lemma
title: "Hecke translates of a lift datum at a marked set raise the gauge by the lift loss"
status: draft
source:
  kind: note
depends_on: [grh_card_x, grh_comp_mul_mem_sections, grh_deriv_mem_phi_series_ring, grh_exists_log_theta, grh_frob_ext, grh_gap_norm_period_factor_mul_conj_le_one, grh_gap_theta_products, grh_induced_place_eq_or_star_iff, grh_induced_place_neg_pow_mul_of_odd, grh_int_valuation_p, grh_is_lift_weight_kappa, grh_is_std_tableau_set_epsilon, grh_k_pos, grh_mem_raises_of_jet_bound, grh_monomial_section_mem, grh_norm_jet_series_le, grh_norm_monomial_section_le, grh_norm_translate_le_naive_height_pow, grh_phi_theta_cube_spec, grh_phi_theta_cube_sq_add, grh_place_class_of_thick, grh_rescale_translate_eq_theta_pow_mul, grh_sections_le_span_monomial_section, grh_sum_schur_smul_nabla_basis, grh_taylor_via_translated_wp_mem_phi_series_ring, lib_decomposition_primes_quadratic_field, lib_quadratic_reciprocity, lib_weierstrass_parametrization, lib_weierstrass_second_order_equation, lib_weierstrass_wp_prime_zeros, grh_of_det_dvd]
uses_definitions: [grh_admissible_translations, grh_boxes, grh_ceil_log_m, grh_cm_lattice, grh_cm_lattice_sections, grh_cm_lattice_theta, grh_data_2, grh_data_a, grh_data_b, grh_data_f, grh_data_k, grh_data_kappa, grh_data_lift_kernel, grh_data_n, grh_data_n_2, grh_data_phi, grh_data_place_of_int, grh_data_t, grh_data_translations, grh_data_twist, grh_data_w, grh_data_x, grh_data_x1, grh_hecke_split, grh_is_good_datum, grh_is_isogeny, grh_is_marked, grh_is_served, grh_is_small_nonsplit, grh_is_std_tableau_set, grh_is_tight_frame, grh_jet_series, grh_last_entry, grh_monomial_section, grh_naive_height, grh_parameters_2, grh_parameters_alpha, grh_parameters_cm_curve, grh_parameters_n1, grh_period_factor, grh_phi_theta_cube, grh_place_embedding, grh_raises, grh_rel_different_gen, grh_schur_jet, grh_standard_data, grh_std_tableau, grh_tableau_poly, grh_tops, grh_translate_datum, grh_translated_wp, grh_translated_wp_deriv, lib_normalized_sigma_function, lib_spherical_hecke_operators_gln, lib_unitary_group_hermitian_adelic, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.mem_raises"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "106-143"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) with prime $`d`$ and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with CM field $`E`$, group $`\Phi`$ of [infinite places](../definitions/grh_data_phi.md) of $`E`$ and [basis index sets](../definitions/grh_data_x.md) $`X_i`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`\vartheta`$ be a [twist](../definitions/grh_data_twist.md) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a [good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$. Let $`\Lambda`$ be a finite set of finite places of $`E`$ that is [marked](../definitions/grh_is_marked.md) for $`D`$ at $`p`$; in particular $`\overline{\mathfrak l}\notin\Lambda`$ for every $`\mathfrak l\in\Lambda`$, so every $`\mathfrak l\in\Lambda`$ is split.

For $`i\in\mathbb N`$ write $`G_i=G_f(E,X_i)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) on $`X_i`$. Let $`k_i=\mathcal K^X_{\vartheta,i}`$ be the [lift kernel](../definitions/grh_data_lift_kernel.md) from stage $`i`$ to stage $`i+1`$, with datum space $`S_i`$ and representation $`\omega_i`$ of $`G_i\times G_{i+1}`$ on $`S_i`$. For a [translation family](../definitions/grh_data_translations.md) $`x`$ let $`v_{x,i}=x\cdot\Upsilon_i\in S_i`$ be the [finite Heisenberg translate of the normalized vacuum](../definitions/grh_translate_datum.md).

For $`\mathfrak l\in\Lambda`$ let $`A_{\mathfrak l}=a\cdot\#\{\tau\in\mathrm{Tops}:\mathfrak P_\tau=\mathfrak l\}`$ be the mark exponent, where $`a`$ is the [rounded weight scale](../definitions/grh_data_a.md), $`\mathrm{Tops}`$ the set of [tops](../definitions/grh_tops.md) and $`\mathfrak P_\tau`$ the prime of $`E`$ above $`p`$ induced by $`\iota_p\circ\Phi_\tau`$. Let $`r_p`$ be the [ceiling logarithm](../definitions/grh_ceil_log_m.md) of $`m`$ to base $`p`$, where $`m`$ is the number of theta lifts of $`D`$, let $`f`$ be the [number of infinite places](../definitions/grh_data_f.md) of $`E`$ and $`n_i`$ the [rank at stage](../definitions/grh_data_n.md) $`i`$.

Define the lift loss $`\lambda_j`$ for $`j\in\mathbb N`$ as follows. Put $`\mathrm{ev}=\{\sigma\in\Phi:\mathfrak P_\sigma\in\Lambda\}`$, let $`\kappa_\sigma(h)`$ be the [number of columns](../definitions/grh_data_kappa.md) of height $`h`$ at $`\sigma`$, and

```math
r_j(\sigma)=\sum_{\substack{h< n_{j+1}\\ h\ne1}}\kappa_\sigma(h).
```

Let

```math
J_{p,j}(\mathrm{ev})=\Bigl(\frac1{p-1}-w_{\mathrm{ns}}(p)\Bigr)N+\frac{\chi_K(p)-1}{2}\sum_{\substack{e\le\lfloor\log_pN\rfloor\\ e\text{ odd or }p=d}}\ \sum_{\sigma\in\Phi}c_e\bigl(\sigma,\sigma_{-(p^e)}\sigma\bigr)-f\,n_{j+1}^3\bigl(\lfloor\log_pN\rfloor+1\bigr),
```

where $`N=|\kappa|_{< n_{j+1}}`$ is the [number of boxes](../definitions/grh_boxes.md) in the columns of height below $`n_{j+1}`$, $`\lfloor\log_pN\rfloor`$ is the natural-number logarithm, $`\chi_K(p)=(p/d)`$ is the Legendre symbol, $`w_{\mathrm{ns}}(p)=\frac{(1+\chi_K(p)^2)/2}{N_K(p)-1}`$ with $`N_K(p)=p^2`$ if $`\chi_K(p)=-1`$ and $`N_K(p)=p`$ otherwise, $`\sigma_{-(p^e)}`$ is the [place attached to the integer](../definitions/grh_data_place_of_int.md) $`-(p^e)`$, and for $`\sigma,\sigma'\in\Phi`$

```math
c_e(\sigma,\sigma')=\min\Bigl(\frac{t(\sigma)}{p^e},\,r_j(\sigma')+t(\sigma')\Bigr)+\frac{r_j(\sigma)}{p^e}+\min\Bigl(\frac{B(\sigma)}{p^e},\,B(\sigma')\Bigr),
```

with $`t(\sigma)=\sum_{h< n_{j+1},\,h=1,\,\sigma\notin\mathrm{ev}}\kappa_\sigma(h)`$ and $`B(\sigma)=\sum_{h< n_{j+1},\,h\ne1}h\,\kappa_\sigma(h)`$. All quantities are read in $`\mathbb R`$, with division by zero equal to $`0`$. Then $`\lambda_j=r_p\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)-J_{p,j}(\mathrm{ev})`$.

For $`\mathfrak l\in\Lambda`$ let $`\iota_{\mathfrak l}\colon\mathrm{GL}_{X_{j+1}}(E_{\mathfrak l})\to G_{j+1}`$ be the split-place embedding of the definition of the [Hecke operator at a split place](../definitions/grh_hecke_split.md), and for a family $`g=(g_{\mathfrak l})_{\mathfrak l\in\Lambda}`$ with $`g_{\mathfrak l}\in\mathrm{GL}_{X_{j+1}}(E_{\mathfrak l})`$ put $`\iota_\Lambda(g)=\prod_{\mathfrak l\in\Lambda}\iota_{\mathfrak l}(g_{\mathfrak l})`$; the factors commute because their supports $`\{\mathfrak l,\overline{\mathfrak l}\}`$ are pairwise disjoint. For $`i\in\mathbb N`$ let $`D_{\mathfrak l,i}\subseteq\mathrm{GL}_{X_{j+1}}(E_{\mathfrak l})`$ be the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) of level $`i`$, as in the definition of the Hecke operator at a split place.

Let $`x\in\mathrm{supp}\Psi`$, let $`j\in\mathbb N`$, and let $`g=(g_{\mathfrak l})_{\mathfrak l\in\Lambda}`$ be a family such that for every $`\mathfrak l\in\Lambda`$ there is $`i\le r_p`$ with $`g_{\mathfrak l}\in D_{\mathfrak l,i}`$. Then $`\omega_j(1,\iota_\Lambda(g))\,v_{x,j}`$ belongs to the set $`S^{\le c}_{k_j}(1,1)`$ of [kernel data raising the gauge by at most](../definitions/grh_raises.md) $`c`$ from $`1`$ to $`1`$, where

```math
c=p^{\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}+\lambda_j},
```

a real power of $`p`$.

## Proof

We first reduce the marked action, then prove the one-variable and linear-algebra estimates used to bound the kernel jets, and finally calculate the exact exponent. No formal-height or Hasse-invariant statement is assumed.

### 1. Simultaneous local decomposition, with normalized valuations

By [markedness](../definitions/grh_is_marked.md), $`p< x_1`$ and $`\chi_K(p)\ne1`$, including when $`\Lambda`$ is empty. By [the cardinality of the basis index set](../assets/grh_card_x.md), put $`Y=X_{j+1}`$, $`X=X_j`$, $`n=|Y|=n_{j+1}`$, $`r=r_p`$, and $`\ell_\sigma=\mathfrak P_\sigma`$. For each $`\mathfrak l\in\Lambda`$, choose $`i_\mathfrak l\le r`$ with $`g_\mathfrak l\in D_{\mathfrak l,i_\mathfrak l}`$. The double coset is empty if $`i_\mathfrak l>n`$, so in the present situation $`i_\mathfrak l\le n`$. Choose $`J_\mathfrak l\subseteq Y`$ with $`|J_\mathfrak l|=i_\mathfrak l`$.

Every prime divisor of $`N_1`$ splits in $`K`$, whether or not $`\Lambda`$ is empty. For completeness, $`d\equiv7\pmod8`$ follows from the parameter divisibilities; thus $`2`$ splits by [quadratic prime decomposition](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_primes_quadratic_field.md). For an odd prime $`q\mid N_1`$, either $`q=3`$ or $`q\mid N_0`$, so $`q\mid d+1`$. [Quadratic reciprocity](../library/ireland_classical_introduction/assets/lib_quadratic_reciprocity.md) for $`d\equiv3\pmod4`$ identifies $`\chi_K(q)`$ with the quadratic symbol of $`-d`$ modulo $`q`$, which is $`1`$ because $`-d\equiv1\pmod q`$. Thus any nonsplit $`p`$ does not divide $`N_1`$. If $`\Lambda`$ is nonempty, servedness gives $`\chi_K(p)=-1`$, so $`p\ne d`$. Each marked prime lies above $`p`$ by its top witness. The [valuation statement](../assets/grh_int_valuation_p.md) applies and gives $`\mathrm{ord}_{\mathfrak l}(p)=1`$. In its multiplicative convention this is $`v_{\mathfrak l}(p)=\exp(-1)`$, not $`\exp(1)`$.

The elementary divisor description of the [basic double cosets](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) now gives

```math
g_\mathfrak l=a_\mathfrak l d_\mathfrak l b_\mathfrak l,\qquad
a_\mathfrak l,b_\mathfrak l\in\mathrm{GL}_Y(\mathcal O_\mathfrak l),\qquad
d_\mathfrak l=\mathrm{diag}(p^{[b\in J_\mathfrak l]})_{b\in Y}.
```

Here $`[A]`$ denotes $`1`$ or $`0`$ according as the assertion $`A`$ holds or fails. The use of $`p`$ rather than an arbitrary uniformizer changes only integral unit factors. In particular the determinant has additive valuation $`i_\mathfrak l`$ and multiplicative valuation $`\exp(-i_\mathfrak l)`$, as required by that double coset.

Apply the split embeddings and form the three products over $`\Lambda`$, obtaining $`\iota_\Lambda(g)=a d b`$. Disjointness of the supports $`\{\mathfrak l,\overline{\mathfrak l}\}`$ makes this a simultaneous factorization: no ordering of primes or extra mixed factor occurs. Both $`a`$ and $`b`$ are integral and invertible above $`p`$, because an integral local matrix and its inverse adjoint are integral. The component of $`d`$ at any finite prime $`w`$ is

```math
d_w=\mathrm{diag}\left(p^{[w\in\Lambda,\,b\in J_w]-[\bar w\in\Lambda,\,b\in J_{\bar w}]}\right)_{b\in Y}.
```

An expression involving $`J_w`$ is used only in a term whose indicator requires $`w\in\Lambda`$. Away from these supports the exponent is zero. Empty $`\Lambda`$ gives $`a=d=b=1`$ and requires no unramifiedness assertion at $`p`$.

The weight embedding at $`\sigma`$ sends a scalar $`z`$ to $`\iota_p(\Phi_\sigma(\bar z))`$. Consequently it sees the component at $`\bar\ell_\sigma`$, not the component at $`\ell_\sigma`$. Its value on $`d`$ is diagonal, with entries

```math
u_\sigma(b)=p^{[\bar\ell_\sigma\in\Lambda,\,b\in J_{\bar\ell_\sigma}]-[\ell_\sigma\in\Lambda,\,b\in J_{\ell_\sigma}]}.
```

The $`p`$ in this display is the element of $`\mathbb C_p`$. Since $`|p|_p=p^{-1}`$, the norm is

```math
|u_\sigma(b)|_p=p^{[\ell_\sigma\in\Lambda,\,b\in J_{\ell_\sigma}]-[\bar\ell_\sigma\in\Lambda,\,b\in J_{\bar\ell_\sigma}]}.
```

Both sign changes, conjugation of the place and taking a norm of a power of $`p`$, are included here.

### 2. Uniform standard data and the kernel reduction

In this paragraph let $`N_{\mathrm{lev}}`$ denote the chosen level prime, distinct from the box count $`N`$ in the statement. For every $`x\in\mathrm{supp}\Psi`$, goodness supplies admissibility away from $`N_{\mathrm{lev}}\prod_{w\in Q}q_w`$. The size conditions give $`p< x_1< N_{\mathrm{lev}}`$ and $`x_1< g(0),g(1)`$. Write $`b_D`$ for the scale of the admissible datum $`D`$. Here $`g(i)\ge b_D^{10}`$ while $`x_1< b_D`$ follows from the scale inequalities. In [the chosen-prime definition](../definitions/grh_data_n_2.md), the logarithmic window satisfies $`\log N_{\mathrm{lev}}\ge\lambda_N\ge100\log b_D`$, hence $`N_{\mathrm{lev}}\ge b_D^{100}`$. Thus $`p`$ differs from $`N_{\mathrm{lev}}`$ and does not divide $`g(0)g(1)`$. Together with the assumed coprimality to $`\prod_{w\in Q}q_w`$, every place above $`p`$ avoids the translation denominator and the norm of $`\pi_G`$. Since $`\pi_G\bar\pi_G=g(0)g(1)`$, $`\pi_G`$ is a unit at every such place. Admissibility therefore says that every entry of $`x_j`$ is integral at every place above $`p`$. This argument applies to each support point with the same set of places and the same scale parameter $`\delta=1`$.

By the [definition of standard data](../definitions/grh_standard_data.md), $`v_{x,j}`$ is one of its generators at $`\delta=1`$. No bound on $`\Psi(x)`$ or sum over the support is needed: the claim is about each term separately.

The Hom space of the standard definite spaces on $`X,Y`$ has positive signs, identity frame and identity Gram matrix, so it is standard. The [successive-rank lift-weight statement](../assets/grh_is_lift_weight_kappa.md) gives $`|X|<|Y|`$ and the required gap in the column support. By the [lift-kernel definition](../definitions/grh_data_lift_kernel.md), its characters have precisely the two weight conditions required by the [weighted Schur-jet gauge reduction](../assets/grh_mem_raises_of_jet_bound.md); the target determinant exponent is

```math
e_a(\sigma)=e_{j+1}(\sigma)=\lfloor n_j/2\rfloor-w_{j+1}(\sigma),
```

with subtraction in $`\mathbb Z`$. The two outer factors $`a,b`$ from part 1 belong to the subgroup integral above $`p`$. Hence this reduction applies with $`\delta=1`$ and the diagonal $`u_\sigma`$ just computed, as soon as its weighted entry bound is proved for every standard datum. Its hypothesis ranges over all standard data, not only over the original $`v_{x,j}`$; the analytic work below has precisely that uniformity.

### 3. Marked weight cancellation

Assume first $`\Lambda\ne\varnothing`$. Put $`\alpha_p=\sigma_{-p}`$ and $`o=o_0(p)`$. Servedness gives odd $`o`$ and $`\mathrm{cyc}_{N_0}(\alpha_p)^o=1`$. If $`\ell_\sigma`$ or $`\bar\ell_\sigma`$ is marked, take a top $`\tau`$ inducing that marked prime. By the [inert-prime orbit criterion](../assets/grh_induced_place_eq_or_star_iff.md), $`\sigma=\alpha_p^i\tau`$ for some $`i\in\mathbb N`$. Thus the class of $`\sigma`$ modulo $`N_0`$ has odd order dividing $`o`$. It cannot be $`-1`$: since $`N_0\ge18480`$, $`-1`$ has order two. By [the class of thick places](../assets/grh_place_class_of_thick.md), $`\sigma`$ is not thick. In particular all places whose induced prime or its conjugate is marked have the common weight

```math
w_{j+1}(\sigma)=b_2+(j+1)h+h_2.
```

By [odd-power conjugation of induced primes](../assets/grh_induced_place_neg_pow_mul_of_odd.md), multiplication by $`\alpha_p`$ exchanges $`\ell_\sigma`$ and $`\bar\ell_\sigma`$. It permutes $`\Phi`$. Consequently, for every function $`F`$ of a prime in $`\Lambda`$,

```math
\sum_\sigma[\ell_\sigma\in\Lambda]F(\ell_\sigma)
=\sum_\sigma[\bar\ell_\sigma\in\Lambda]F(\bar\ell_\sigma).
```

The determinant exponent is constant on the places contributing to these sums, as the displayed weight formula shows. Take $`F(\mathfrak l)=|J_\mathfrak l|`$. Using the formula for $`|u_\sigma(b)|_p`$ in part 1 yields

```math
\prod_\sigma\left(\prod_{b\in Y}|u_\sigma(b)|_p\right)^{e_a(\sigma)}=1.
```

If $`\Lambda=\varnothing`$, all these identities hold with zero exponents without using servedness. In particular no inert-prime orbit criterion is invoked in the ramified case with empty marking.

For an output standard filling $`T=(T_\sigma)`$ define

```math
s_\sigma(T)=\sum_{h< n}\sum_{v<\kappa_\sigma(h)}\sum_{t< h}
\left([\ell_\sigma\in\Lambda,\,T_\sigma(h,v,t)\in J_{\ell_\sigma}]
-[\bar\ell_\sigma\in\Lambda,\,T_\sigma(h,v,t)\in J_{\bar\ell_\sigma}]\right).
```

The Schur part of the weighted diagonal multiplier is $`p^{\sum_\sigma s_\sigma(T)}`$. The determinant part is exactly $`1`$, rather than an unestimated factor.

### 4. Charges and every exempt coupling

For $`b\in Y`$ and $`h\in\mathbb N`$ put

```math
\gamma_\sigma(h,b)=
[\ell_\sigma\in\Lambda,\ h=1,\ b\notin J_{\ell_\sigma}
\ \text{or}\ \bar\ell_\sigma\in\Lambda,\ b\in J_{\bar\ell_\sigma}],
\qquad
m(T)=\sum_\sigma\sum_{h< n}\sum_{v<\kappa_\sigma(h)}\sum_{t< h}
\gamma_\sigma(h,T_\sigma(h,v,t)).
```

The two alternatives are disjoint by markedness. Let $`\mathrm{ev}=\{\sigma:\ell_\sigma\in\Lambda\}`$ and $`\sigma'=\sigma_{-(p^e)}\sigma`$. The charge condition needed by the Schur-divisibility argument is

```math
\sigma\in\mathrm{ev}\ \text{or}\ (h=1\ \text{and}\ \sigma'\in\mathrm{ev})
\quad\Longrightarrow\quad
\gamma_\sigma(1,b)\ne0\ \text{or}\ \gamma_{\sigma'}(h,b)\ne0.
```

This must hold for every $`e\le\lfloor\log_pN\rfloor`$ with $`e`$ odd or $`p=d`$, every $`\sigma,h,b`$. If $`\Lambda`$ is empty its antecedent is false. Otherwise servedness gives inertness, so $`p\ne d`$ and all the relevant $`e`$ are odd. The induced prime of $`\sigma'`$ is $`\bar\ell_\sigma`$. If $`\sigma\in\mathrm{ev}`$ and $`b\notin J_{\ell_\sigma}`$, the first charge on the right is one; if $`b\in J_{\ell_\sigma}`$, the second charge is one by its conjugate-prime alternative. If $`h=1`$ and $`\sigma'\in\mathrm{ev}`$, the same dichotomy with $`\sigma,\sigma'`$ exchanged proves the assertion. This checks every exempt coupling simultaneously. In particular the case $`e=0`$, possible when $`p=d`$, has not been discarded: marking is then empty and the charge implication is vacuous.

### 5. Construction of null-coupling frames

The following finite linear-algebra construction will be used for the charged jet estimate. Write $`\mathfrak o=\mathcal O_{\mathbb C_p}`$. Fix a finite set $`S`$ of exponents and a partner map $`\mathrm{pr}_e:\Phi\to\Phi`$. Let $`Y_{\sigma,a,t}\in\mathfrak o`$, with $`a`$ in a finite row set and $`t\in\mathbb N`$. Fix $`0\ne\theta\in\mathfrak o`$ and choose $`\eta_e\in\mathfrak o`$ with $`\eta_e^{p^e}=\theta`$, possible because $`\mathbb C_p`$ is algebraically closed. All roots of integral coefficients used below are integral. Set $`q=p^e`$, $`\sigma'=\mathrm{pr}_e\sigma`$, and retain the counts $`t(\sigma),r_j(\sigma),B(\sigma)`$ of the target, with arbitrary column multiplicities and cutoff $`n`$.

For each $`\sigma,h`$, one can find $`M_{\sigma,h}\in M_h(\mathfrak o)`$ so that

```math
\prod_{\sigma,h< n}|\det M_{\sigma,h}|_p^{\kappa_\sigma(h)}
\ge |\theta|_p^{\sum_{e\in S}\sum_\sigma c_e(\sigma,\mathrm{pr}_e\sigma)}
```

and the row vectors $`v_{\sigma,h,i,a}=\sum_{t< h}M_{\sigma,h}(i,t)Y_{\sigma,a,t}`$ have

```math
\sum_a\varphi(v_{\sigma,h,i,a})^{p^e}\varphi(v_{\sigma',h',i',a})=0
```

for every homomorphism $`\varphi:\mathfrak o\to R`$ into a characteristic-$`p`$ ring with $`\varphi(\theta)=0`$, unless $`h=1`$ and either $`\sigma\in\mathrm{ev}`$ or $`h'=1`$ and $`\sigma'\in\mathrm{ev}`$.

Let $`A`$ be the current lattice, let $`L(A)\subseteq\mathfrak o`$, and suppose $`0<|\xi|_p\le1`$. If every coefficient of $`L`$ in a basis of $`A`$ has norm at most $`|\xi|_p`$, then $`L(A)\subseteq\xi\mathfrak o`$ already. Otherwise choose a coefficient $`a`$ of largest norm. Since $`|\xi|_p<|a|_p\le1`$, subtracting integral multiples of its basis vector from the others kills their coefficients. Scaling the pivot vector by $`\xi/a`$ now gives a full-rank sublattice satisfying the constraint, with determinant norm multiplied by $`|\xi/a|_p=|\xi|_p/|a|_p\ge|\xi|_p`$. Each covector below has integral coefficients: its entries are coordinates or sums of products of entries of $`Y`$, their powers and their chosen integral roots. It therefore stays integral on each successive sublattice. The moduli $`\theta`$ and $`\eta_e`$ are nonzero and integral, so the lower bounds multiply. Imposing the same modulus on all $`h`$ coordinates gives a determinant factor of at least $`|\xi|_p^h`$.

Equivalently, for each place and height, collect the constraints in a finite set $`I`$ and put $`D=\mathrm{diag}(\xi_i)_{i\in I}`$ over $`\mathfrak o`$. Apply the [determinant divisibility bound](grh_of_det_dvd.md) with the valuation domain $`\mathfrak o`$, submodule $`D\mathfrak o^I`$ and scalar $`\det D`$. The matrix image is that submodule and $`\det D`$ divides itself. Applied to the vectors $`(L_i(e_t))_{i\in I}`$ for the basis vectors $`e_t`$, the bound gives an integral row matrix whose combinations satisfy every constraint and whose determinant divides $`\prod_{i\in I}\xi_i`$. Its determinant norm is therefore at least $`\prod_{i\in I}|\xi_i|_p`$.

For each $`(e,\sigma)`$ impose the following three families of constraints on the coefficient vectors in the appropriate $`h`$-dimensional lattices. Let $`q=p^e`$.

* For a first column of height one with $`\sigma\notin\mathrm{ev}`$, choose the less costly of two options. One option forces its coefficient into $`\eta_e\mathfrak o`$, with weighted cost exponent $`t(\sigma)/q`$. The other imposes, on every partner-height lattice, the single covector

  $`\displaystyle v\longmapsto\sum_aY_{\sigma,a,0}^{q}\sum_{t< h'}v_tY_{\sigma',a,t}`$

  to lie in $`\theta\mathfrak o`$. In the second option omit height one when $`\sigma'\in\mathrm{ev}`$, since that pairing is exempt. Its weighted cost exponent is $`r_j(\sigma')+t(\sigma')`$. If $`\sigma\in\mathrm{ev}`$ the first-column pairings are all exempt and impose no constraint. This contributes exactly at most $`\min(t(\sigma)/q,r_j(\sigma')+t(\sigma'))`$.

* For every first height $`h\ne1`$, impose the covector

  $`\displaystyle v\longmapsto\sum_a\sqrt[q]{Y_{\sigma',a,0}}\sum_{t< h}v_tY_{\sigma,a,t}`$

  to lie in $`\eta_e\mathfrak o`$. There is one constraint per such lattice, with weighted cost $`r_j(\sigma)/q`$. This kills pairings with a partner column of height one, including when $`\sigma'\in\mathrm{ev}`$; those pairings are not exempt when the first height is different from one.

* For pairings with both heights different from one, choose either to force every coordinate of every first-height coefficient vector into $`\eta_e\mathfrak o`$, or to force every coordinate of every partner-height coefficient vector into $`\theta\mathfrak o`$. The respective weighted exponents are $`B(\sigma)/q`$ and $`B(\sigma')`$. Choose the smaller one.

To check vanishing, apply $`\varphi`$. In characteristic $`p`$ the $`q`$-th power of a sum is the sum of $`q`$-th powers. In the first option of the first family, the first scalar's $`q`$-th power vanishes because it is divisible by $`\theta`$. In its second option, each partner vector has the required zero pairing by the displayed covector; the first scalar is an additional harmless factor. In the second family, the pairing after applying $`\varphi`$ is the product of the partner's height-one coefficient and the $`q`$-th power of the covector value, both mapped by $`\varphi`$. The latter power is divisible by $`\eta_e^q=\theta`$ before applying $`\varphi`$, so the pairing vanishes. In the third family either every first entry has $`q`$-th power zero or every partner entry is zero. These cases cover exactly the nonexempt height pairs. The product of the finitely many determinant lower bounds is the one displayed above, since the three costs add to $`c_e`$. No cardinality of a row set enters this cost.

This construction remains meaningful for zero column multiplicities: the corresponding constraints have no determinant cost because their multiplicity is zero. Height zero requires no vector or constraint. The parameter $`\theta`$ needed in the intended analytic application has prescribed positive norm, so the nonzero assumption used here loses no case.

### 6. The period specialization requires only an upper bound

The [period-factor bound](../assets/grh_gap_norm_period_factor_mul_conj_le_one.md), specialized to $`y=1`$, gives $`|\iota_p(\varpi_s)|_p\le1`$. Its hypothesis is satisfied at every finite place: by the [definition of the finite idele](../definitions/grh_parameters_alpha.md), the components of $`\alpha^{-1}`$ are either the relative different generator $`\delta_{E/K}\in\mathcal O_E`$ or $`1`$. Thus $`c_f(1)=\alpha^{-1}\in\widehat{\mathcal O}_E`$. Since $`\pi_G\in\mathcal O_K`$, its conjugate is integral and has $`p`$-adic norm at most one. It follows that

```math
R=|\iota_p(\bar\pi_G\varpi_s)|_p\le1.
```

This is all that the product hypothesis requires. The stronger equality $`|\iota_p(\varpi_s)|_p=1`$ is unnecessary and is not assumed here. The argument also covers an empty marked set.

### 7. An integral tangent coordinate selected by roots of unity

For the next five parts only, $`T_{\iota_p}(f)=\sum_{a\ge0}\iota_p(f^{(a)}(0)/a!)X^a`$ is the Taylor series at zero, $`X`$ is one formal variable, $`\Lambda_C`$ is the period lattice of the [chosen CM datum](../definitions/grh_parameters_cm_curve.md) $`C=C_P`$, and $`\vartheta=\theta_C`$ is its [normalized theta function](../definitions/grh_cm_lattice_theta.md), distinct from the twist in the statement. Write $`\sigma_C`$ for its [normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md), $`t,a_1`$ for its [CM lattice data](../definitions/grh_cm_lattice.md), $`A`$ for its fundamental area, $`H(v,z)=\pi\bar vz/A`$, $`h(z)=\max(|\iota_p(\sigma_C(z))|_p,|\iota_p(\vartheta(z))|_p)`$ for its [naive height](../definitions/grh_naive_height.md), $`\xi=\wp(z+t)-\wp(t)`$ for its [translated Weierstrass function](../definitions/grh_translated_wp.md), $`\eta_C=(\wp'(z+t)-a_1\xi)/2`$ for its [translated derivative](../definitions/grh_translated_wp_deriv.md), and $`G_C`$ for the [sigma–theta expression](../definitions/grh_phi_theta_cube.md). Occurrences of the lattice symbol $`\Lambda`$ within these five parts mean $`\Lambda_C`$, rather than the finite marked set. Likewise $`\Phi`$ there is the Taylor series of $`\eta_C`$, rather than the set of infinite places. Put $`\mathfrak o=\mathcal O_{\mathbb C_p}`$, $`\chi=\chi_K(p)`$, $`\omega=(\chi-1)/2`$, $`\rho=w_{\mathrm{ns}}(p)`$, and $`\Theta=T_{\iota_p}(\vartheta)`$, $`\Xi=T_{\iota_p}(\xi)`$. The [normalized logarithm](../assets/grh_exists_log_theta.md) supplies $`L,L_2`$ with $`L(0)=L'(0)=0`$, $`\Theta=\exp(-L)`$, $`L''=L_2+\Xi`$, and $`|\iota_p(i\sqrt d)L_2|_p\le1`$; $`L_2`$ denotes the second derivative at zero, not the coefficient of $`X^2`$.

We prove that, with $`e_0=2`$ in the inert case and $`e_0=1`$ in the ramified case, $`q=p^{e_0}`$, there are nonzero scalars $`\varpi,\theta`$ and integral series $`S,E,\psi,R`$ with zero constants for $`S,\psi`$, such that

```math
|\varpi|_p=p^{-\rho},\qquad \theta=\varpi^{q-1},\qquad |\theta|_p=p^\omega,\qquad
S-S^q=X+\theta E,
```

```math
\psi=u_0X^2+b_1S^{p+1}+b_2S^{p+q}+\theta R(S),\qquad
u_0,b_1,b_2\in\mathfrak o,\qquad u_0=0\ \text{if }\chi=-1.
```

For every positive $`n`$ prime to $`p`$, there are common scalars $`u,\kappa`$, independent of $`y`$, with $`|u|_p=1`$, $`|\kappa|_p=p^{-\omega-1/(p-1)}`$, and for every $`ny\in\Lambda_C`$ an integral series $`V_y`$ such that

```math
\bigl(T_{\iota_p}(\mathrm{sh}^{(1)}_y\vartheta)\bigr)(\varpi X)
=\exp(\kappa\psi(uX))V_y(uX).
```

Work at the nonsplit prime $`p`$. Since $`2,3,5,7,11`$ divide $`N_0`$, the splitting argument in part 1 excludes them, so $`p\ge13`$. Put $`e=2`$ if $`\chi_K(p)=-1`$ and $`e=1`$ if $`p=d`$, and set $`q=p^e`$, $`m=q-1`$. Write $`\Phi=T_{\iota_p}(\eta_C)`$ and $`\mathcal B=\mathfrak o[[\Phi]]`$. The normalized [logarithm statement](../assets/grh_exists_log_theta.md) gives its CM scaling action, and [differential stability](../assets/grh_deriv_mem_phi_series_ring.md) says that $`\mathcal B`$ is closed under differentiation.

We first justify every root-of-unity scaling used in the projection. Let $`\zeta\in\mathbb C_p`$ be a primitive $`m`$-th root of unity. Then $`|\zeta|_p=1`$, and for every integer $`i`$ the pair

```math
(\zeta^i,\zeta^{i(p+1)})
```

belongs to the closure of $`\{(\iota_p(a),\iota_p(a\bar a)):a\in\mathcal O_K\}`$. In the inert case the completion of $`K`$ is $`\mathbb Q_p(\sqrt{-d})`$, with residue field $`\mathbb F_{p^2}`$; conjugation reduces to the $`p`$-power map. Each nonzero residue element has exactly one root-of-unity lift of order dividing $`p^2-1`$. This follows directly from Newton iteration for $`X^{p^2-1}-1`$: its derivative is a unit at every nonzero residue root, the Newton error squares at every step, and completeness gives a unique root with the chosen residue. Conjugation carries this lift to the lift of the conjugate residue, hence sends $`\zeta`$ to $`\zeta^p`$. The set of all these lifts has $`p^2-1`$ elements and is therefore the full root set in $`\mathbb C_p`$. In the ramified case $`m=p-1`$, and the same argument in $`\mathbb Z_p`$ gives all the roots in $`\mathbb Q_p`$; conjugation fixes them and $`\zeta^p=\zeta`$. Finally $`\mathcal O_K`$ is dense in the integer ring of either completion: in the basis $`1,(1+\sqrt{-d})/2`$, approximate the two $`\mathbb Z_p`$ coefficients by ordinary integers. This is valid since $`p`$ is odd. Conjugation is continuous on this two-dimensional local vector space. Such approximations to $`\zeta^i`$ give the claimed closure pair, with second coordinate $`\zeta^i\overline{\zeta^i}=\zeta^{i(p+1)}`$.

The logarithm statement therefore gives $`\Phi(\zeta^iX)\in\mathcal B`$. Define

```math
T(X)=\frac1m\sum_{i=0}^{m-1}\zeta^{-i}\Phi(\zeta^iX).
```

All scalars in this finite sum are integral, since $`p\nmid m`$, so $`T\in\mathcal B`$. Finite geometric summation proves

```math
[X^a]T=\begin{cases}[X^a]\Phi,&a\equiv1\pmod m,\\0,&a\not\equiv1\pmod m.\end{cases}
```

The translated Weierstrass derivative has $`\Phi(0)=0`$ and $`[X]\Phi=1`$. Indeed, $`\wp'(t)=0`$ by [the zeros of the Weierstrass derivative](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) because $`t`$ has order two; [the second-order Weierstrass equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_second_order_equation.md) and $`g_2=12\wp(t)^2-4`$ give $`\wp''(t)=2`$, while the derivative of the correction $`a_1\xi/2`$ vanishes at zero. Thus $`T(0)=0`$ and $`T'(0)=1`$.

Let $`Z`$ be the unique compositional inverse of $`T`$ in $`\mathbb C_p[[X]]`$. This inverse is constructed successively by equating coefficients in $`T(Z)=X`$; at each positive degree the new unknown has coefficient one. Write $`T=H(\Phi)`$ with $`H\in\mathfrak o[[X]]`$. Since $`\Phi(0)=0`$, $`\Phi'(0)=1`$, $`T(0)=0`$ and $`T'(0)=1`$, we have $`H(0)=0`$, $`H'(0)=1`$. The same recursion constructs an integral inverse $`H^{-1}\in\mathfrak o[[X]]`$. Consequently

```math
\Phi(Z)=H^{-1}(X),\qquad f(Z)\in\mathfrak o[[X]]\quad(f\in\mathcal B).
```

Because $`T'\in\mathcal B`$, its substitution $`T'(Z)`$ is integral with constant one; differentiating $`T(Z)=X`$ gives

```math
Z'=T'(Z)^{-1}\in\mathfrak o[[X]].                       \qquad\text{(7.1)}
```

The projection identity $`T(\zeta X)=\zeta T(X)`$ implies $`Z(\zeta X)=\zeta Z(X)`$ by uniqueness of the inverse. Hence

```math
Z=X+\sum_{j\ge1}z_jX^{1+mj}.                           \qquad\text{(7.2)}
```

These assertions do not use a formal-height theorem or any coefficient nonvanishing assertion.

### 8. The rescaled parameter from one exact degree bound

We first derive the rescaled parameter from a degree bound proved in the next part. Let $`a=p`$ in the inert case and $`a=i\sqrt d`$ in the ramified case, regarded in $`\mathbb C_p`$ after applying $`\iota_p`$. Then $`a\in\mathcal O_K`$, multiplication by $`a`$ preserves the lattice, its odd degree is $`q`$, and

```math
|a|_p=p^{-e/2}<1.
```

Since CM scaling preserves $`\mathcal B`$, the series

```math
g(X)=T(aZ(X))
```

is integral, has zero constant, and obeys $`Z(g)=aZ`$. The scaling preservation follows from $`\Phi(aX)\in\mathcal B`$ in the logarithm statement, then substitution of an arbitrary integral series in $`\Phi`$. The support of $`T`$ and $`Z`$ shows that $`g`$ has no terms of degrees $`2,\ldots,q-1`$. Its linear coefficient is $`a`$. Suppose now that $`g`$ has a unit coefficient in some degree at most $`q`$. The constant is zero and the linear coefficient is not a unit, so the unit must be its degree-$`q`$ coefficient. Comparing degree $`q`$ in $`Z(g)=aZ`$ gives

```math
[X^q]g=a(1-a^{q-1})z_1,\qquad |z_1|_p=|a|_p^{-1}.
```

Choose $`\varpi\ne0`$ with $`\varpi^m=-z_1^{-1}`$ and put $`\theta=\varpi^m`$. Such a root exists in $`\mathbb C_p`$. Then

```math
|\theta|_p=p^{-e/2}=p^{(\chi_K(p)-1)/2},\qquad
|\varpi|_p=p^{-e/(2(q-1))}=p^{-w_{\mathrm{ns}}(p)}.
```

Define $`W(X)=\varpi^{-1}Z(\varpi X)`$. It has linear term $`X`$ and degree-$`q`$ coefficient $`-1`$. Every other coefficient is divisible by $`\theta`$ in $`\mathfrak o`$. To verify this, (7.1) gives

```math
|z_j|_p\le |1+mj|_p^{-1}.
```

For $`j\ge2`$ we claim $`|\theta|_p^{j-1}|1+mj|_p^{-1}\le1`$. If $`p\nmid1+mj`$, this follows from $`|\theta|_p<1`$. Otherwise $`j\equiv1\pmod p`$, so $`j\ge p+1`$. For all such $`j`$,

```math
1+mj\le p^ej\le p^{e(j-1)/2}.
```

For the second inequality it suffices to check $`j=p+1`$ and propagate to the next integer: the quotient of the left side $`p^ej`$ at successive integers is at most two, while the quotient of the right side is $`p^{e/2}>2`$. At $`j=p+1`$ it follows from $`p+1\le p^{p/2-1}`$, valid for $`p\ge13`$ (already $`p+1\le p^2`$ and $`p/2-1\ge2`$). Thus $`v_p(1+mj)\le e(j-1)/2`$, which proves the claim. Using (7.2), the coefficient of $`X^{1+mj}`$ in $`W`$ is $`\theta^jz_j`$, so the claim is exactly its divisibility by $`\theta`$.

Therefore $`W=X-X^q+\theta E_0`$ with $`E_0\in\mathfrak o[[X]]`$. Its constant is zero and its linear coefficient is one, so its compositional inverse $`S`$ is integral with $`S(0)=0`$. Substitution of $`S`$ gives

```math
S-S^q=X+\theta E,\qquad E=-E_0(S)\in\mathfrak o[[X]].
```

Moreover $`S(X)=\varpi^{-1}T(\varpi X)`$, by the inverse identities. This proves all parameter conclusions in the one-variable claim, once the degree-$`q`$ coefficient hypothesis above is supplied by the next part. In particular the separate Hasse-invariant lower bound in the source is not needed for these upper estimates; no assertion that the leading logarithmic coefficient is a unit is required.

### 9. The unit coefficient in degree at most the isogeny degree

This discharges the additional hypothesis of part 8. All formal series in this step are over $`\mathbb C_p`$, and reduction means coefficientwise reduction from $`\mathfrak o`$ to its residue field $`k`$. Keep $`a,q,T,Z,g`$ from part 8; in complex-function formulas $`a`$ denotes the complex CM integer $`p`$ or $`i\sqrt d`$, and in formal series it denotes its image under $`\iota_p`$. Write $`\sigma_C,\vartheta,\xi,\eta`$ for the complex sigma, theta, translated Weierstrass function and translated derivative. Thus $`\vartheta`$ is a function, not the scalar $`\theta=\varpi^{q-1}`$ subsequently chosen in part 8. Put $`\Theta=T_{\iota_p}(\vartheta)`$ and $`\Xi=T_{\iota_p}(\xi)`$.

We first construct a polynomial $`Q`$ over $`\mathbb C`$, of degree at most $`q`$, such that

```math
\sigma_C(az)^2=\vartheta(z)^{2q}Q(\xi(z))\quad(z+t\notin\Lambda),\qquad
|\iota_p(Q_j)|_p\le1,\qquad Q_q^2=1.                 \qquad\text{(9.1)}
```

The [monomial section membership](../assets/grh_monomial_section_mem.md) and [pullback statement](../assets/grh_comp_mul_mem_sections.md) put the even entire function $`f(z)=\sigma_C(az)^2`$ in degree $`2q`$. By [monomial spanning](../assets/grh_sections_le_span_monomial_section.md), it has a finite expression

```math
f=\sum_{2b\le2q}c_b\vartheta^{2q-2b}\sigma_C^{2b}
+\sum_{2b+3\le2q}d_b\vartheta^{2q-2b-3}\sigma_C^{2b}G_C.
```

Off $`t+\Lambda`$, divide by $`\vartheta^{2q}`$ and use [the sigma-square and theta-cube identities](../assets/grh_phi_theta_cube_spec.md). The result is $`R_0(\xi)+\eta R_1(\xi)`$ with $`\deg R_0\le q`$ and $`\deg R_1\le q-2`$. The function $`\vartheta`$ is even: its defining formula $`\vartheta(z)=e^{-H(t,z)}\sigma_C(z+t)/\sigma_C(t)`$, oddness of $`\sigma_C`$, and its transformation law at $`2t`$ give $`\vartheta(-z)=\vartheta(z)`$. Also $`\xi(-z)=\xi(z)`$ and $`\eta(z)-\eta(-z)=\wp'(z+t)`$, by periodicity and parity of $`\wp`$. Subtracting the two expressions for $`f/\vartheta^{2q}`$ gives $`\wp'(z+t)R_1(\xi(z))=0`$ on their common domain. Since $`\wp'`$ is not identically zero, this forces $`R_1=0`$: on a small open set where $`\wp'\ne0`$, $`\xi`$ is nonconstant and its image is infinite. Set $`Q=R_0`$. Clearing the denominators gives the entire identity

```math
f=\sum_{b=0}^qQ_b\vartheta^{2q-2b}\sigma_C^{2b}.       \qquad\text{(9.2)}
```

The [height bound under pullback](../assets/grh_norm_translate_le_naive_height_pow.md), with translation zero and input $`\sigma_C^2`$, gives $`|\iota_p(f(z))|_p\le h(z)^{2q}`$; its input bound is the [monomial norm bound](../assets/grh_norm_monomial_section_le.md). For every $`x\in\mathbb C`$ with $`|\iota_p(x)|_p\le1`$, [Weierstrass parametrization](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_parametrization.md) supplies $`z`$ with $`z+t\notin\Lambda`$ and $`\xi(z)=x`$: choose a square root of $`4(x+\wp(t))^3-g_2(x+\wp(t))-g_3`$ and use the parametrization. Here $`\vartheta(z)\ne0`$, and $`\sigma_C(z)^2=x\vartheta(z)^2`$ implies $`h(z)=|\iota_p(\vartheta(z))|_p`$. Consequently $`|\iota_p(Q(x))|_p\le1`$. This implies integrality of every coefficient of $`Q`$. Indeed, the valuation ring of the algebraically closed field $`\iota_p(\mathbb C)`$ has an infinite residue field: its residue field is algebraically closed, since a root of a monic integral polynomial is integral by dominance of its leading term if its norm were greater than one. Divide a nonzero polynomial by a coefficient of maximal norm and choose a residue argument avoiding the finite root set of its nonzero reduction. This attains the largest coefficient norm by an integral argument in $`\iota_p(\mathbb C)`$. Applying this to $`Q`$ proves the middle assertion of (9.1).

To prove its last assertion, first note that $`\lambda=(a-1)t\in\Lambda`$. For $`a=p`$ this follows from oddness of $`p`$ and $`2t\in\Lambda`$. For $`a=i\sqrt d`$, write $`a=2\omega_d-1`$, so $`\lambda=\omega_d(2t)-2t\in\Lambda`$ by CM stability. Evaluating (9.2) at $`t`$, where $`\vartheta(t)=0`$ and $`\sigma_C(t)\ne0`$, gives

```math
Q_q=\sigma_C(at)^2/\sigma_C(t)^{2q}.                 \qquad\text{(9.3)}
```

Here $`\sigma_C(t)^4=e^{2H(t,t)}`$. For an explicit derivation, the cleared [Weierstrass cubic](../assets/grh_phi_theta_cube_sq_add.md) at $`t`$, and $`G_C(t)=-\sigma_C(t)^2\vartheta'(t)`$, give $`\vartheta'(t)^2=\sigma_C(t)^2`$. Differentiating the sigma transformation law at $`2t`$ gives $`\sigma_C'(2t)=-e^{2H(t,t)}`$. Differentiating the defining formula for $`\vartheta`$ at $`t`$ therefore gives $`\vartheta'(t)=-e^{H(t,t)}/\sigma_C(t)`$, proving the identity. The sigma transformation law at $`\lambda`$ now gives

```math
\sigma_C(at)^4
=e^{4H(\lambda,t)+2H(\lambda,\lambda)}\sigma_C(t)^4
=e^{2(q-1)H(t,t)}\sigma_C(t)^4
=\sigma_C(t)^{4q}.                                  \qquad\text{(9.4)}
```

For the middle equality of exponentials, $`a\bar a=q`$ gives
$`2(q-1)H(t,t)=2H(\lambda,\lambda)+2H(\lambda,t)+2H(t,\lambda)`$.
The difference of the two exponents is $`2(H(\lambda,t)-H(t,\lambda))=H(\lambda,2t)-H(2t,\lambda)\in2\pi i\mathbb Z`$. This last inclusion follows by expressing the two periods $`\lambda,2t`$ in the chosen lattice basis and using $`H(u,v)=\pi\bar uv/A`$. Thus (9.3) and (9.4) prove $`Q_q^2=1`$.

By the [normalized logarithm statement](../assets/grh_exists_log_theta.md), $`v=\exp(qL)\Theta(aX)\in\mathcal B`$, so $`\Theta(aX)=\Theta^qv`$. Let $`x=\Xi(Z)`$ and $`v_Z=v(Z)`$; both are integral by part 7 and [integrality of the translated Weierstrass series in the parameter](../assets/grh_taylor_via_translated_wp_mem_phi_series_ring.md). Also $`x=X^2+O(X^3)`$, since $`\xi(0)=\xi'(0)=0`$, $`\xi''(0)=2`$, and $`Z=X+O(X^2)`$. Taking Taylor series of (9.1), using $`\sigma_C^2=\xi\vartheta^2`$, and substituting $`Z`$ gives

```math
Q^{\iota_p}(x)=v_Z^2x(g),                            \qquad\text{(9.5)}
```

because $`Z(g)=aZ`$ and $`\Theta`$ has constant one, so its factors can be canceled. If $`g`$ had no unit coefficient in degrees at most $`q`$, its integral reduction would have order at least $`q+1`$ (or be zero). Then the right side of (9.5) would have order at least $`2(q+1)`$. But $`\overline Q`$ is nonzero by $`Q_q^2=1`$ and has degree at most $`q`$, while $`\overline x`$ has order exactly two. If $`b`$ is the least degree with $`\overline Q_b\ne0`$, the left side has order $`2b\le2q`$; its leading term cannot cancel against larger powers of $`\overline x`$. This contradiction proves the required unit coefficient. Part 8 therefore applies unconditionally, with all its stated parameter norms and congruences.

### 10. The two exceptional logarithmic degrees

Write $`e=2`$ in the inert case and $`e=1`$ in the ramified case, $`q=p^e`$, $`m=q-1`$, and $`r=|\theta|_p=p^{-e/2}`$. Keep $`Z,\varpi,S`$ from parts 7–9. Thus $`Z'`$ is integral, $`Z`$ is supported in degrees $`1`$ modulo $`m`$, $`[X^q]Z=-\theta^{-1}`$, and $`Z(\varpi S(X))=\varpi X`$. This step proves the coefficient estimate needed below without a Hasse-invariant assertion.

Let $`M,N`$ be any series with $`M_0=M_1=M_2=0`$, $`N_0=0`$, $`N'`$ integral, and $`M'=NZ'`$. For a series $`F`$ write $`P_mF`$ for its part in degrees congruent to $`p+1`$ modulo $`m`$. Define

```math
\mu=p\varpi^{-(p+1)}(P_mM)(\varpi X).
```

Then $`\mu`$ is integral, its coefficients at $`p+1`$ and $`p+q`$ have norm at most one, and every other coefficient is divisible by $`\theta`$. To check this directly, a potentially nonzero degree greater than two has the form $`k=p+1+mI`$ with $`I\ge0`$. (For $`e=1`$ the only smaller nonnegative representative is two, whose coefficient is zero; for $`e=2`$ the displayed representative is already least.) Put $`d_J=[X^{mJ}]Z'`$. All other coefficients of $`Z'`$ vanish, $`|d_J|_p\le1`$, and

```math
d_0=1,\qquad |d_1|_p=|q\theta^{-1}|_p=r.
```

Since $`N'`$ is integral and $`N_0=0`$, $`|N_i|_p\le p^{v_p(i)}`$ for $`i\ge1`$. The coefficient identity $`kM_k=\sum_{i+mJ=k-1}N_i d_J`$ therefore bounds each term of $`\mu_k`$ by

```math
p^{-1}r^I p^{v_p(k)+v_p(i)}|d_J|_p,
\qquad i=p+m(I-J)\ge1.                             \qquad\text{(10.1)}
```

Here $`0\le J\le I`$ if $`e=2`$, and $`0\le J\le I+1`$ if $`e=1`$. For $`I=0`$, $`k=p+1`$ is a unit: $`J=0`$ has $`i=p`$ and bound one; the only other possible term is $`e=1,J=1,i=1`$, whose bound is at most one. For $`I=1`$, $`k=p+q`$ has $`v_p(k)=1`$. At $`J=0`$ the index $`i=p+m`$ is a unit and (10.1) is at most $`r`$; at $`J=1`$ the index is $`p`$ and $`|d_1|_p=r`$, giving $`pr^2=p^{1-e}\le1`$. The only further possibility, $`e=1,J=2,i=1`$, also has bound $`r`$. Thus the two exceptional coefficients are integral.

If $`2\le I< p`$, then $`k\equiv1-I\not\equiv0\pmod p`$. Also $`i\equiv J-I\pmod p`$ in the displayed range for $`J`$, so $`p\mid i`$ only when $`J=I`$; there $`i=p`$. Consequently $`v_p(k)+v_p(i)\le1`$, and (10.1) is at most $`r^I\le r`$.

For $`I\ge p`$, both positive integers $`k,i`$ are at most $`q(I+2)`$, so

```math
v_p(k)+v_p(i)\le2e+2\log_p(I+2)
\le2e+(I-3)/2\le1+e(I-1)/2.                        \qquad\text{(10.2)}
```

For the second inequality, $`I+2\le p^{(I-3)/4}`$ holds at $`I=p\ge13`$, since $`p+2\le p^2`$ and $`(p-3)/4\ge2`$. It propagates to successive integers because $`(I+3)/(I+2)\le16/15<3/2< p^{1/4}`$. The final inequality in (10.2) is equality when $`e=1`$, and when $`e=2`$ reduces to $`I\ge5`$. Inserting (10.2) into (10.1), and using $`|d_J|_p\le1`$, again gives a bound $`r`$. This proves the assertion in every degree, since the ultrametric inequality bounds the finite coefficient sum by its largest summand.

Apply this assertion with $`L_1=L-L_2X^2/2`$, $`M=L_1(Z)`$, $`N=L_1'(Z)`$. The normalized logarithm gives $`L_1''=\Xi`$, so $`N'=\Xi(Z)Z'`$ is integral. Also $`N_0=0`$, $`L_1`$ has zero coefficients through degree two, and hence $`M`$ does as well. The hypotheses just proved all apply. We obtain integral $`b_1,b_2,R_1`$ with

```math
p\varpi^{-(p+1)}(P_m(L_1(Z)))(\varpi X)
=b_1X^{p+1}+b_2X^{p+q}+\theta R_1(X).              \qquad\text{(10.3)}
```

Put $`A=P_mL`$, $`\kappa_0=\varpi^{p+1}/p`$, and $`\psi=\kappa_0^{-1}A(\varpi X)`$. Projection commutes with substitution by $`Z`$: since $`Z(\zeta X)=\zeta Z(X)`$, each monomial $`Z^j`$ has all its degrees congruent to $`j`$ modulo $`m`$. Substitute $`S`$ in (10.3) and use $`Z(\varpi S)=\varpi X`$. In the inert case the projection of $`Z^2`$ is zero, because $`m=p^2-1`$ and $`2\not\equiv p+1\pmod m`$. In the ramified case every degree of $`Z^2`$ is congruent to $`2\equiv p+1\pmod m`$. It follows that

```math
\psi=u_0X^2+b_1S^{p+1}+b_2S^{p+q}+\theta R_1(S),
```

where $`u_0=0`$ in the inert case, and $`u_0=p\theta^{-1}L_2/2`$ in the ramified case. The latter is integral: $`|\iota_p(i\sqrt d)L_2|_p\le1`$ gives $`|L_2|_p\le p^{1/2}`$ when $`p=d`$, so $`|p\theta^{-1}L_2/2|_p\le p^{-1}p^{1/2}p^{1/2}=1`$. Thus $`\psi`$ has precisely the integral normal form stated at the beginning of the one-variable construction. Its constant is zero by definition, and

```math
|\kappa_0|_p=p^{1-\rho(p+1)}=p^{-\omega-1/(p-1)}.  \qquad\text{(10.4)}
```

For the last equality, $`\rho=1/(p^2-1),\omega=-1`$ in the inert case, and $`\rho=1/(2(p-1)),\omega=-1/2`$ in the ramified case. No coefficient is asserted to be a unit.

### 11. A common exponential for all prime-to-p torsion translates

This finishes the one-variable claim. Let $`\zeta`$ be the primitive $`m`$-th root used in part 7, and put $`\mathcal B=\mathfrak o[[\Phi]]`$. For every $`0\le i< m`$, the normalized logarithm and the closure pairs verified in part 7 give

```math
\exp(\zeta^{-i(p+1)}L(X)-L(\zeta^{-i}X))\in\mathcal B.
```

Substitute $`\zeta^iX`$; this preserves $`\mathcal B`$, since $`\Phi(\zeta^iX)\in\mathcal B`$ and substitution of an integral series preserves its image ring. Thus

```math
H_i=\exp(\zeta^{-i(p+1)}L(\zeta^iX)-L(X))\in\mathcal B.
```

Finite geometric summation, valid since $`p\nmid m`$, gives $`\sum_{i=0}^{m-1}\zeta^{-i(p+1)}L(\zeta^iX)=mA`$. Therefore

```math
H=\prod_{i=0}^{m-1}H_i=\exp(mA-mL)\in\mathcal B.    \qquad\text{(11.1)}
```

Let $`n>0`$ be prime to $`p`$ and set $`\delta=nm\in\mathbb Z_{>0}`$. This is prime to $`p`$, so $`u=\delta^{-1}`$ is a $`p`$-adic unit. For $`ny\in\Lambda`$, also $`\delta y\in\Lambda`$, and multiplication by $`\bar\delta=\delta`$ is an isogeny of degree $`\delta^2`$. The [rescaled torsion-translate formula](../assets/grh_rescale_translate_eq_theta_pow_mul.md), with exactly these data, gives $`U_y\in\mathcal B`$ such that, writing $`G_y=T_{\iota_p}(\mathrm{sh}^{(1)}_y\vartheta)`$,

```math
G_y(\delta X)=\exp(-\delta^2L(X))U_y(X)
=\exp(-\delta^2A(X))H(X)^{n^2m}U_y(X).              \qquad\text{(11.2)}
```

The second equality follows from (11.1), since $`n^2m\cdot m=\delta^2`$; the exponent $`n^2m`$ is a nonnegative integer. Put $`F_y=H^{n^2m}U_y\in\mathcal B`$. Then $`V_y(X)=F_y(\varpi X)`$ is integral. In fact $`F_y(Z)\in\mathfrak o[[X]]`$ by part 7, and

```math
F_y(\varpi X)=(F_y(Z))(T(\varpi X))
=(F_y(Z))(\varpi S(X))\in\mathfrak o[[X]],
```

since $`S`$ is integral with zero constant and $`|\varpi|_p<1`$. Rescale (11.2) by $`\varpi/\delta`$ and set $`\kappa=-\delta^2\kappa_0`$. Using the definition of $`\psi`$ gives exactly

```math
G_y(\varpi X)=\exp(\kappa\psi(uX))V_y(uX),\qquad
|u|_p=1,\qquad |\kappa|_p=p^{-\omega-1/(p-1)}.
```

The scalars $`u,\kappa`$ depend on $`n`$ and the fixed curve and parameter, and are independent of $`y`$. Thus every quantifier and every norm in the one-variable assertion has been established. The next two parts use this assertion to establish theta-product null-cone integrality and the charged Schur estimate; part 14 then concludes the gauge estimate.

### 12. Tight-frame transfer of a one-variable normal form

We now restore $`\Phi`$ as the finite set of infinite places, $`X,Y`$ as the input and output row sets, and $`r=r_p`$. The finite marked set is again $`\Lambda`$; the period lattice in this part is denoted $`\Lambda_C`$.

We apply the one-variable assertion proved in the preceding parts. Let $`\chi=\chi_K(p)\ne1`$, put $`\omega=(\chi-1)/2`$, and use $`e_0,\varpi,\theta,S,\psi`$ and, for each prime-to-$`p`$ torsion order, the common unit $`u`$ and scalar $`\kappa`$ supplied there. Thus $`e_0=2`$ in the inert case and $`e_0=1`$ in the ramified case; set $`q=p^{e_0}`$.

Let $`I`$ be a finite coordinate set (in the kernel application, $`I=Y\times X`$). Take a product from the $`\delta=1`$ family in [the theta-product definition](../assets/grh_gap_theta_products.md), with witnesses $`J,w,M,n,b,y`$ and $`|\iota_p(b)|_p\le1`$. The witness condition $`n\delta y_{j,c}\in\Lambda_C`$ then gives $`ny_{j,c}\in\Lambda_C`$ for every $`(j,c)\in J\times I`$, with the same $`n`$ coprime to $`p`$. Part 11 therefore supplies a single pair $`u,\kappa`$ for all these shifts. Substitution in each factor gives

```math
\Theta(\varpi X)=\exp(\kappa\Psi(X))V(X),\qquad
\Psi=\sum_{(j,c)\in J\times I}\psi(L_{j,c}),\qquad
L_{j,c}=\sum_\sigma z_{\sigma,j}X_{\sigma,c},
```

where $`z_{\sigma,j}=\beta\iota_p(\overline{\Phi_\sigma(w_j)})`$, $`\beta=u\iota_p(b)`$, $`V`$ has integral coefficients, and $`\Psi(0)=0`$. The exponential identity is formal, since all its exponents have zero constant coefficient. All $`z_{\sigma,j}`$ are integral. To check this from the frame condition, put $`N_1=N_1(s)`$. With $`\delta_{E/K}`$ the relative different generator, the identity

```math
X^{N_1}-1=\Phi_{N_1}(X)G(X)
```

and differentiation at the primitive root $`\zeta`$ give $`N_1/\delta_{E/K}=\zeta^{1-N_1}G(\zeta)\in\mathcal O_E`$. Hence $`N_1\alpha`$ is integral componentwise, and the frame condition $`\alpha^{-1}w_j\in\widehat{\mathcal O}_E`$ implies $`N_1w_j\in\mathcal O_E`$. Every prime dividing $`N_1`$ splits in $`K`$, as proved in part 1. Since $`p`$ is nonsplit, $`p\nmid N_1`$; dividing by $`N_1`$ preserves $`p`$-integrality. Finally $`|\beta|_p\le1`$.

Put $`\mathrm{pr}_e\sigma=\sigma_{-(p^e)}\sigma`$. For any homomorphism $`g:\mathfrak o\to Q`$ to a characteristic-$`p`$ ring that kills $`\theta`$, and every $`e`$ odd or $`p=d`$, the frame rows satisfy

```math
\sum_jg(z_{\sigma,j})^{p^e}g(z_{\tau,j})
=\begin{cases}
g(\beta)^{p^e+1}M,&\tau=\mathrm{pr}_e\sigma,\\
0,&\text{otherwise}.
\end{cases}
```

Here is the Frobenius check, including the ramified case. Apply the [two-generator criterion](../assets/grh_frob_ext.md) to integral elements $`N_1w_j`$ and then divide by the prime-to-$`p`$ integer $`N_1`$. The automorphism corresponding to $`-p^e`$ sends $`\zeta`$ to $`\zeta^{-p^e}`$, so the cyclotomic condition in that criterion holds. In the inert case $`\chi^e(-1)=1`$ because $`e`$ is odd, so the quadratic condition holds without restriction. In the ramified case the image of $`\sqrt{-d}`$ is zero: its norm is $`p^{-1/2}=|\theta|_p`$, so it is an integral multiple of $`\theta`$; the same remains true under any embedding, because its square is $`-p`$. Thus the quadratic condition also holds when $`\chi=0`$, including $`e=0`$. The criterion gives

```math
g\bigl(\iota_p(\overline{\Phi_\sigma(w_j)})\bigr)^{p^e}
=g\bigl(\iota_p(\Phi_{\mathrm{pr}_e\sigma}(w_j))\bigr).
```

Multiplication by the other row and summation now uses the defining tight-frame equality
$`\sum_j\Phi_\eta(w_j)\overline{\Phi_\tau(w_j)}=M[\eta=\tau]`$ and proves the displayed row identity.

We use the following precise null-cone property, with $`B`$ any nonnegative integer. Let $`\mathcal A`$ be any finite set of auxiliary variables and let $`Z_{\sigma,c}\in\mathfrak o[[\mathcal A]]`$ have zero constants. Suppose that, for each $`e\le\lfloor\log_pB\rfloor`$ with $`e`$ odd or $`p=d`$, every unital homomorphism $`\varphi:\mathfrak o\to R`$ into a characteristic-$`p`$ ring killing $`\theta`$ satisfies the coefficientwise formal identity

```math
\sum_{\sigma,c}\varphi(Z_{\sigma,c})^{p^e}\varphi(Z_{\mathrm{pr}_e\sigma,c})=0.
```

We prove that every coefficient of total degree at most $`B`$ of $`\Theta(\varpi Z)`$ is integral. In the following quotient construction $`\mathfrak o[[A]]`$ is shorthand for $`\mathfrak o[[\mathcal A]]`$. Fix a multi-index $`m`$ with $`|m|\le B`$. Form the quotient ring

```math
Q_m=\mathfrak o[[A]]\Big/\bigl(\theta,\ X^a:\ a\nleq m\bigr),
```

where $`a\le m`$ means coordinatewise inequality. Membership in the ideal in this display is equivalent to the coefficients at all $`a\le m`$ being multiples of $`\theta`$: the finite rectangular truncation has basis the monomials $`X^a`$, $`a\le m`$, over $`\mathfrak o/\theta`$. In particular $`Q_m`$ has characteristic $`p`$, because $`|p|_p\le|\theta|_p`$, and its ideal of variables is nilpotent. Write an overline for the images in this ring. The row identity gives, for every relevant $`e`$,

```math
\sum_{j,c}\overline{L_{j,c}(Z)}^{p^e+1}
=\overline\beta^{p^e+1}M
\sum_{\sigma,c}\overline Z_{\sigma,c}^{p^e}\overline Z_{\mathrm{pr}_e\sigma,c}=0.
```

For $`e\le\lfloor\log_pB\rfloor`$ this is the assumed null condition applied to the quotient map. For larger $`e`$ it is automatic, since $`Z`$ has zero constant and $`p^e>B\ge|m|`$, so $`\overline Z^{p^e}=0`$. Thus the equality holds for all odd $`e`$ in the inert case and all $`e\ge0`$ in the ramified case.

Put $`t_{j,c}=\overline{S(L_{j,c}(Z))}`$ and $`l_{j,c}=\overline{L_{j,c}(Z)}`$. The one-variable parameter relation gives $`t-t^q=l`$. Because all these elements are in the nilpotent variable ideal, iteration gives the finite sum

```math
t=\sum_{a\ge0}l^{q^a}.
```

Consequently $`\sum_{j,c}t_{j,c}^{p+1}=0`$ and $`\sum_{j,c}t_{j,c}^{p+q}=0`$. Indeed, expand both expressions using this sum and Frobenius additivity. In the inert case each resulting pairing has exponents $`p^{2a+1}`$ and $`p^{2b}`$, or $`p^{2a+1}`$ and $`p^{2b+2}`$. Their difference in exponents is odd. Factor out the smaller Frobenius power; the remaining sum is a Frobenius power of one of the null forms $`\sum l^{p^e+1}`$ with odd $`e`$, so vanishes. In the ramified case the same argument has exponents $`p^{a+1},p^b`$ or $`p^{a+1},p^{b+1}`$. Their difference may be any nonnegative integer, and every required null form is available, including $`e=0`$. Commutativity interchanges the two factors when needed.

In the inert case the quadratic coefficient $`u_0`$ in the one-variable normal form is zero. In the ramified case $`\sum l_{j,c}^2=0`$ is the $`e=0`$ null form. The two higher sums just proved, and the fact that $`\theta R`$ vanishes in $`Q_m`$, therefore imply $`\overline{\Psi(Z)}=0`$. Equivalently,

```math
|[X^a]\Psi(Z)|_p\le|\theta|_p\qquad(a\le m).
```

Since $`|\kappa\theta|_p=p^{-1/(p-1)}`$, each coefficient at $`X^m`$ of $`(\kappa\Psi(Z))^r/r!`$ has norm at most

```math
p^{-r/(p-1)}|r!|_p^{-1}\le1,
```

using $`v_p(r!)\le r/(p-1)`$. Only finitely many $`r`$ contribute, since $`\Psi(Z)`$ has zero constant. Thus $`[X^m]\exp(\kappa\Psi(Z))`$ is integral. The same reasoning applies to all $`a\le m`$, and $`V(Z)`$ is integral. Their product has an integral coefficient at $`m`$. This proves the desired theta-product null-cone coefficient assertion to degree $`B`$, using the one-variable assertion already proved.


### 13. Charged Schur divisibility from null-cone integrality

We first prove the charged jet estimate for an arbitrary series satisfying the null-cone coefficient property established in the preceding part. Retain the finite place set $`\Phi`$, input row set $`X`$, output row set $`Y`$ of cardinality $`n`$, and multiplicities $`\kappa`$ that fit these ranks. In this part $`S`$ denotes the finite exponent set $`\{e\le\lfloor\log_pB\rfloor:e\text{ odd or }p=d\}`$, rather than the one-variable parameter series, and $`\mathrm{pr}_e\sigma=\sigma_{-(p^e)}\sigma`$. Put

```math
B=\sum_{\sigma\in\Phi}\sum_{h< n}h\kappa_\sigma(h),\qquad
L=\lfloor\log_pB\rfloor+1,\qquad
C=\sum_{e\in S}\sum_{\sigma\in\Phi}c_e(\sigma,\mathrm{pr}_e\sigma).
```

When $`B=0`$, the base-$`p`$ natural-number logarithm is zero by item 10 of the [total-function conventions](../definitions/grh_formalization_conventions.md), so $`L=1`$. Let $`\Theta`$ be a series in variables $`z_{\sigma,b,a}`$, $`b\in Y`$, $`a\in X`$, satisfying null-cone integrality to degree $`B`$ with parameters $`\varpi,\theta`$, where

```math
|\varpi|_p=p^{-\rho},\qquad |\theta|_p=p^\omega>0.
```

Let $`\gamma_\sigma(h,b)`$ be a nonnegative integral charge such that

```math
\sigma\in\mathrm{ev}\ \text{or}\ (h=1\text{ and }\mathrm{pr}_e\sigma\in\mathrm{ev})
\quad\Longrightarrow\quad
\gamma_\sigma(1,b)>0\ \text{or}\ \gamma_{\mathrm{pr}_e\sigma}(h,b)>0
```

for every $`e\in S,\sigma,h,b`$. Fix an output filling $`T`$ and write $`m(T)`$ for the sum of its charges over all occupied slots.

For arbitrary integral scalars $`y_{\sigma,a,t}\in\mathfrak o`$, let $`F_T(y)`$ be the jet of $`\Theta`$ along the output tableau polynomial after the row substitution $`z_\sigma y_\sigma`$. The [Schur row-substitution identity](../assets/grh_sum_schur_smul_nabla_basis.md) gives

```math
F_T(y)=\sum_U\mathcal J_\kappa(\Theta)_{T,U}\,b_U(y)D(y).
```

Here $`b_U`$ is the input tableau polynomial and $`D`$ the input determinant power from that identity. This is an identity of polynomials in the finitely many $`y`$ variables occurring. Jets in the $`z`$ variables commute with this coefficient extension because each is a finite coefficient sum.

We first bound every value $`F_T(y)`$. Choose the frames $`M_{\sigma,h}`$ from part 5 for these $`y`$, with

```math
\mathcal D=\prod_{\sigma,h< n}(\det M_{\sigma,h})^{\kappa_\sigma(h)},\qquad
|\mathcal D|_p\ge p^{\omega C}>0.
```

Introduce auxiliary variables $`x_{h,i,\sigma,b}`$ with $`h< n`$, $`i< h`$, $`\sigma\in\Phi`$, and $`b\in Y`$. The total number $`s_{\mathrm{aux}}`$ of such variables is

```math
s_{\mathrm{aux}}=|\Phi|\,n\sum_{h< n}h\le |\Phi|n^3.
```

Define linear forms with integral coefficients

```math
Z_{\sigma,b,a}(x)=\sum_{h< n}\sum_{i< h}
 p^{\gamma_\sigma(h,b)}
 \left(\sum_{t< h}M_{\sigma,h}(i,t)y_{\sigma,a,t}\right)x_{h,i,\sigma,b}.
```

Their constants are zero. They satisfy every required null coupling modulo $`p`$ and $`\theta`$. Indeed, expand $`\sum_{\sigma,b,a}Z_{\sigma,b,a}^{p^e}Z_{\mathrm{pr}_e\sigma,b,a}`$ after any homomorphism to a characteristic-$`p`$ ring killing $`\theta`$. Frobenius makes the $`p^e`$-th power additive. A coefficient indexed by two height-and-row pairs contains the pairing of their two frame vectors. It vanishes by part 5 unless the first height is one and either the first place is even or the partner height is one and the partner place is even. In each exempt case the charge condition gives a positive charge at one end, so that coefficient has a factor $`p`$ and vanishes as well. This checks every coefficient, including the case $`e=0`$.

Consequently the coefficients of total degree at most $`B`$ of $`\Theta(\varpi Z(x))`$ are integral. In the auxiliary variables put

```math
Q_T(x)=\prod_{\sigma\in\Phi}\prod_{h< n}\prod_{j<\kappa_\sigma(h)}
\det\bigl(x_{h,i,\sigma,T_\sigma(h,j,b)}\bigr)_{0\le b,i< h}.
```

It is homogeneous of degree $`B`$ with integral coefficients. The chain rule for constant-coefficient differential operators, or directly the multinomial formula in the factorial-weighted coefficient pairing, gives

```math
\mathrm{jet}\bigl(Q_T,\Theta(\varpi Z)\bigr)
=\varpi^B p^{m(T)}\mathcal D\,F_T(y).
```

For clarity, each column minor on the left becomes the corresponding minor of $`z_\sigma y_\sigma`$ after the linear chain rule. Its row $`b`$ contributes $`p^{\gamma_\sigma(h,T_\sigma(h,j,b))}`$, its $`h`$ derivative directions contribute $`\varpi^h`$, and multiplication of the directions by $`M_{\sigma,h}`$ contributes $`\det M_{\sigma,h}`$. Multiplying these factors over columns gives exactly the displayed identity; no number of columns or tableaux is a numerical factor. The convention for a size-zero determinant is $`1`$ on both sides.

If $`\nu`$ is any auxiliary multi-index of total degree $`B`$, the jet of $`x^\nu`$ is $`\nu!`$ times the corresponding coefficient. For $`a\le B`$, the base-$`p`$ expansion gives

```math
v_p(a!)=\sum_{r\ge1}\left\lfloor\frac a{p^r}\right\rfloor
=\frac{a-s_p(a)}{p-1},\qquad s_p(a)\le(p-1)L.
```

The second inequality follows because $`a`$ has at most $`L`$ base-$`p`$ digits. It also holds for $`a=0`$, with digit sum zero. Thus

```math
v_p(\nu!)=\sum_vv_p(\nu(v)!)
\ge\frac B{p-1}-s_{\mathrm{aux}}L,
\qquad
|\nu!|_p\le p^{-B/(p-1)+s_{\mathrm{aux}}L}.
```

All coefficients of $`Q_T`$ and the relevant coefficients of $`\Theta(\varpi Z)`$ are integral. The ultrametric inequality for their finite pairing therefore gives

```math
|\mathrm{jet}(Q_T,\Theta(\varpi Z))|_p
\le p^{-B/(p-1)+s_{\mathrm{aux}}L}.
```

Dividing by the three nonzero factors in the chain-rule identity, and using the lower bound on $`|\mathcal D|_p`$, yields, uniformly in integral $`y`$,

```math
|F_T(y)|_p
\le p^{m(T)-(1/(p-1)-\rho)B-\omega C+|\Phi|n^3L}=:R_T.
```

To recover each Schur coefficient from these values, two elementary facts suffice. First, for a polynomial over $`\mathbb C_p`$ in finitely many variables, its largest coefficient norm is attained by evaluation on integral arguments. If the polynomial is nonzero, divide it by one coefficient of largest norm, reduce modulo the maximal ideal, and choose an argument where its nonzero residue polynomial does not vanish. Such an argument exists because the residue field $`\overline{\mathbb F}_p`$ is infinite: induction on the number of variables reduces this assertion to the finite root set of a nonzero one-variable polynomial. Lift that argument to $`\mathfrak o`$. The polynomial then has norm equal to its largest coefficient norm there. The zero polynomial satisfies the assertion trivially.

Second, the largest coefficient norm of $`\sum_Ua_Ub_U(y)D(y)`$ is $`\max_U|a_U|_p`$. The inequality at most follows from integrality of $`b_U,D`$. For the reverse inequality divide all $`a_U`$ by one of largest norm and reduce modulo the maximal ideal. At least one reduced $`a_U`$ is nonzero. [The standard tableau set property of the chosen fillings](../assets/grh_is_std_tableau_set_epsilon.md) and its independence over every commutative ring imply independence of the $`b_U`$ over this residue field; blockwise products remain independent by successively comparing coefficients in disjoint blocks. The determinant-power polynomial $`D`$ is nonzero over this field, so multiplication by $`D`$ preserves independence, since the polynomial ring over the field is a domain. Hence the reduced polynomial is nonzero and some coefficient has norm one before reduction. This argument is needed only when some $`a_U\ne0`$; otherwise the assertion is immediate.

Apply these facts to $`F_T`$. Its evaluation bound implies its coefficient bound, which in turn implies

```math
|\mathcal J_\kappa(\Theta)_{T,U}|_p
\le p^{m(T)-((1/(p-1)-\rho)B+\omega C-|\Phi|n^3(\lfloor\log_pB\rfloor+1))}
```

for every input filling $`U`$. This is the charged Schur estimate for a theta product. The transfer to every standard datum is given below.


For a standard datum $`f\in\mathcal S^{\mathrm{std}}_1(V)`$ and fixed $`T,U`$, apply [the linear-functional bound for scaled jets](../assets/grh_norm_jet_series_le.md) with $`\delta=1`$, $`c=\bar\pi_G`$, and $`L(\Theta)=\mathcal J_\kappa(\Theta)_{T,U}`$. This is a complex-linear functional because a polynomial jet is a finite linear combination of coefficients. Its bound on every theta product of norm $`|\iota_p(c\varpi_s)|_p`$ follows from part 12 and the estimate above, since part 6 gives that norm at most one. The nonnegative bound required by that lemma is the positive real number $`p^{m(T)-J_{p,j}(\mathrm{ev})}`$. Here $`B=N`$, $`\rho=w_{\mathrm{ns}}(p)`$, $`\omega=(\chi_K(p)-1)/2`$, $`S=\{e\le\lfloor\log_pN\rfloor:e\text{ odd or }p=d\}`$ and $`\mathrm{pr}_e\sigma=\sigma_{-(p^e)}\sigma`$. Thus the exponent is exactly the target's $`J_{p,j}(\mathrm{ev})`$. We obtain, for every standard datum and every pair of fillings,

```math
\left|\iota_p\!\left(\mathcal J_\kappa(T_{V,\bar\pi_G\mathrm{per}_P(s)}f)_{T,U}\right)\right|_p
\le p^{m(T)-J_{p,j}(\mathrm{ev})}.
```

The argument applies to all standard data, as required by the gauge reduction, rather than just the original support vectors.

### 14. Exact exponent and conclusion

The charged analytic estimate established in the preceding part, for a standard datum $`f`$, output filling $`T`$ and input filling $`U`$, reads

```math
\left|\iota_p\!\left(\mathcal J_\kappa(T_{V,\bar\pi_G\mathrm{per}_P(s)}f)_{T,U}\right)\right|_p
\le p^{m(T)-J_{p,j}(\mathrm{ev})}.
```

This scale is the kernel's scale, exactly as specified in its definition. Combining it with part 3 gives a weighted entry bound with exponent

```math
\sum_\sigma\bigl(s_\sigma(T)+m_\sigma(T)\bigr)-J_{p,j}(\mathrm{ev}),
```

where $`m_\sigma`$ is the contribution of $`\sigma`$ to $`m`$. We bound the summand place by place.

If neither $`\ell_\sigma`$ nor $`\bar\ell_\sigma`$ is marked, both counts vanish. If $`\bar\ell_\sigma\in\Lambda`$, each occupied slot has signed multiplier $`-[b\in J_{\bar\ell_\sigma}]`$ and charge $`[b\in J_{\bar\ell_\sigma}]`$, so the counts cancel term by term, for every height. If $`\ell_\sigma\in\Lambda`$, then at height one the multiplier $`[b\in J_{\ell_\sigma}]`$ and charge $`[b\notin J_{\ell_\sigma}]`$ add to one. These columns contribute $`\kappa_\sigma(1)`$, and at height other than one they contribute the number of entries lying in $`J_{\ell_\sigma}`$, without additional charge.

By [the standard tableau set property of the chosen fillings](../assets/grh_is_std_tableau_set_epsilon.md), applicable to the finite row sets here, each column of a chosen standard filling has distinct entries. Indeed, a repeated entry makes that column minor, hence its entire tableau polynomial, zero, which contradicts linear independence over $`\mathbb Z`$ in the [standard tableau set condition](../definitions/grh_is_std_tableau_set.md). Therefore the number of entries lying in $`J_{\ell_\sigma}`$ in any one column is at most $`|J_{\ell_\sigma}|=i_{\ell_\sigma}\le r`$. Summing over all non-height-one columns gives

```math
s_\sigma(T)+m_\sigma(T)
\le\begin{cases}
\kappa_\sigma(1)+r\,r_j(\sigma),&\ell_\sigma\in\Lambda,\\
0,&\ell_\sigma\notin\Lambda.
\end{cases}
```

Write $`k`$ for [the rank of the data](../definitions/grh_data_k.md) and $`t=5r_D`$ for [the rank spacing parameter](../definitions/grh_data_t.md), with $`r_D`$ the stored row rank, distinct from $`r=r_p`$. By [positivity of the rank](../assets/grh_k_pos.md) and the formula for $`n_{j+1}`$, $`n\ge k+(t+1)\ge2`$, so the height-one column is indeed included in the cutoff. Its multiplicity is $`\kappa_\sigma(1)=a[\sigma\in\mathrm{Tops}]`$. Partitioning the marked places by their inducing tops gives

```math
\sum_{\sigma\in\mathrm{ev}}\kappa_\sigma(1)
=a\,\#\{\sigma\in\mathrm{Tops}:\ell_\sigma\in\Lambda\}
=\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}.
```

Thus the weighted entry exponent is at most

```math
\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}
+r\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)-J_{p,j}(\mathrm{ev})
=\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}+\lambda_j.
```

Since $`p>1`$, taking real powers preserves this inequality, even if $`J_{p,j}(\mathrm{ev})`$ or $`\lambda_j`$ is negative. The resulting bound is uniform in $`f,T,U`$ and in the original support point $`x`$. The weighted Schur-jet reduction, with the hypotheses checked in part 1 and 2, gives the required membership in $`S^{\le c}_{k_j}(1,1)`$. Its matrix-vector estimate uses the ultrametric inequality for each finite row sum, so no factor counting input indices or support terms appears.

## Formalization

```lean
lemma Data.IsGoodDatum.mem_raises {x} (h : x ∈ Ψ.support) j {g} (hc : ∀ l, ∃ i ≤ D.ceilLogM p,
  g l ∈ basicDoubleCoset _ _ i) : (D.liftKernel ϑ j).ω (1, atSplits hΛ.1 g) (translateDatum x j) ∈
  (D.liftKernel ϑ j).raises 1 1 (p ^ (∑ l ∈ Λ, markExponent l + liftLoss Λ j))
```

The section hypotheses are `H : Data.IsGoodDatum ϑ Ψ`, `hQ : p.Coprime ϑ.levelNorm` and `hΛ : D.IsMarked Λ`; `Data.liftLoss` (New/Columns/LocalStatement.lean:42-43) is $`\lambda_j`$ and `Data.markExponent` (New/Exchange/CrudeModularData.lean:98) is $`A_{\mathfrak l}`$.
