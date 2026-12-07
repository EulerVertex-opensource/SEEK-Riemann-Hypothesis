---
type: lemma
title: "Twisted theta forms lie on one line"
status: draft
source:
  kind: note
depends_on: [grh_dense_range_poly_vector, grh_exchange_theorem, grh_exists_mod_kernel_neg_left, grh_integral_eq_class_integral_of_is_level, grh_is_std_tableau_set_epsilon, grh_mem_rapid_functions, grh_mod_datum_factor, grh_mod_kernel_reindex, grh_mod_kernel_sum_left, grh_mod_kernel_sum_right, grh_omega_zpow_ne_one, grh_pair_theta_mod_datum_decay, grh_pair_weil_integrated, grh_pair_weil_integrated_right, grh_pair_weil_mod_datum_kf, grh_real_pair_weil_poly_vector, grh_reduction_k0_lift_mod, grh_std_class_sum_det_mod_kernel_eq, grh_theta_integral_pair_weil, grh_theta_kernel_exists_clm_lift, grh_weighted_norm_poly_vector_ne_top, grh_weyl_gram_mul_fock_pairing, lib_adelic_finite_volume, grh_card_neg_signs_w, grh_card_row_index, grh_mod_kernel_bilin_apply, grh_places_modulus_eq_union, grh_nonempty_modulus_places, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_aux_pair, grh_aux_pair_a, grh_big_char, grh_char_of_tame_part, grh_coset_kernel_sum, grh_data_2, grh_data_chi, grh_data_h, grh_data_h2, grh_data_k, grh_data_pair, grh_data_t, grh_data_twist, grh_data_u1d52a, grh_data_w, grh_f_natural, grh_fock_space, grh_g, grh_has_weight, grh_hook_number, grh_is_partner, grh_is_std_tableau_set, grh_is_tame_for, grh_l_value_prod, grh_letter_poly, grh_lift_char, grh_lift_index, grh_line_multiplier, grh_member_index, grh_mod_datum, grh_mod_kernel, grh_mu_flat, grh_nabla_basis, grh_norm_neg_one_idele, grh_parameters_2, grh_poly_vector, grh_prim_add_char, grh_rapid_functions, grh_real_pair_weil, grh_reduced_half_gap, grh_row_fixing_level, grh_row_index, grh_row_parameter, grh_signs_w, grh_space_neg, grh_space_quot_measure, grh_space_sum, grh_space_w, grh_std_class_sum, grh_std_space_2, grh_std_tableau, grh_to_poly, grh_untwisted_modulus, grh_upsilon_u1, grh_weighted_norm, grh_weyl_gram, lib_fischer_pairing, grh_line_pair, grh_big_index, grh_incl_matrix, grh_mod_kernel_i, grh_data_basis_vec, grh_data_e, grh_data_mu_0, grh_mod_kernel_bilin, grh_pos_rank, grh_space_reindex, grh_chosen_equiv, grh_formalization_conventions]
tags: [lean]
formal:
  system: lean4
  decl: "Data.cosetKernelSum_eq_fNatural"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "107-155"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with [row index set](../definitions/grh_row_index.md) $`R`$, $`j`$ in the [lift index set](../definitions/grh_lift_index.md), and $`a`$ a finite index set. Let $`C`$, $`B_j`$ and $`\mathcal M_j`$ be the carrier index set, the big index set and the set of [member choices](../definitions/grh_member_index.md). Let $`M`$ be the set of chosen finite places of $`E`$ and $`\mathfrak M=\prod_{v\in M}\mathfrak p_v`$ the product of their prime ideals. Then $`R_0=\mathcal O_E/\mathfrak M^2`$ is the residue ring of the [untwisted modulus](../definitions/grh_untwisted_modulus.md) $`\mathfrak m_{\mathrm{unt}}(2)`$. Write $`e:R\hookrightarrow B_j`$, $`e(x)=\mathrm{inl}(\mathrm{inl}x)`$. For a [twist](../definitions/grh_data_twist.md) $`\vartheta`$ (with underlying character $`\mu_\vartheta`$ and set of places $`Q_\vartheta`$) let $`O_{\vartheta,j}`$ be the [auxiliary pair](../definitions/grh_aux_pair.md), $`\beta_{\vartheta,j}`$ the [big character](../definitions/grh_big_char.md) and $`y_{\vartheta,j,i}`$ the [line multipliers](../definitions/grh_line_multiplier.md), all at the tame character of $`\vartheta`$; write $`\mathrm{CKS}_{O}`$ for the [coset kernel sum](../definitions/grh_coset_kernel_sum.md) (the residue ring of the chosen modulus squared of $`O_{\vartheta,j}`$ is $`R_0`$) and $`F^\natural_{j,i}`$ for the [member function](../definitions/grh_f_natural.md). Let $`W_j`$ be the [space](../definitions/grh_space_w.md) with [signs](../definitions/grh_signs_w.md) $`\varepsilon_j`$ and $`G(E,\varepsilon_j)`$ its [adelic unitary group](../definitions/grh_g.md).

*Hecke value product.* Let $`p_i=(\nu_i,c_i,\psi_i,z_i)`$, $`i\in\{\varnothing,+1,-1\}`$, be the three line [pairs](../definitions/grh_data_pair.md) of $`D`$ at $`j`$, put $`\epsilon_\varnothing=\epsilon_{+1}=1`$ and $`\epsilon_{-1}=-1`$. Define
```math
J_j(\vartheta)=\prod_{i}\mathcal L\bigl(M\cup Q_\vartheta,\ (\nu_i\mu_\vartheta^{\epsilon_i})^{-1},\ z_i\bigr)\in\mathbb C,
```
with $`\mathcal L`$ the $`L`$-value [product](../definitions/grh_l_value_prod.md).

Then there exist $`C_0\in\mathbb C`$ and a function $`\kappa`$ from twists to $`\mathbb C`$ such that for every twist $`\vartheta`$:

1. $`|\kappa_\vartheta|^2=C_0/J_j(\vartheta)`$ in $`\mathbb C`$, with division as in item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md);
2. for every $`u\in\mathrm{Mat}_{C\times a}(R_0)`$, every $`i=(i_1,i_2)\in\mathcal M_j`$, every $`g\in G(E,\varepsilon_j)`$ and every $`w\in\mathrm{Mat}_{a\times B_j}(R_0)`$ with $`uw=i_1`$,

   $`\displaystyle F^\natural_{j,i}(g)=\kappa_\vartheta\cdot\mathrm{CKS}_{O_{\vartheta,j}}\bigl(\beta_{\vartheta,j},w,e,y_{\vartheta,j,i}\bigr)(g).`$

## Proof

The three line pairs and their product use exactly [the pinned line-pair definition](../definitions/grh_line_pair.md).

All statements of cited draft prerequisite results and all draft definitions used below are assumed conditionally. The matching, carrier and row-stabilizer identities needed for this result are proved inline.

**1. Rank and character calculations.** Use the target's notation and put $`B=B_j`$, $`\upsilon=\upsilon_{U(1)}`$, $`\mu=\mu_\vartheta`$, $`c=\chi^j\mu`$, and $`e_j=j+(t+k-1)/2`$. Here $`\chi`$ is the [chosen weight-zero character](../definitions/grh_data_chi.md) and $`h_2=r^8`$ is the [half-gap](../definitions/grh_data_h2.md). The last division is integral: $`r`$ and $`t=5r`$ are odd, whereas $`m`$ and $`k`$ are even, as checked next.

Write $`L=\log x`$. Admissibility gives $`r\ge3`$ and $`r\le3\exp(5L)`$, hence $`L\ge0`$. Put $`y=\exp(L/2)\ge1`$; then $`m\le2y`$ and $`r\ge y^{10}`$. If $`m=2`$, then $`r\ge3>m`$. Otherwise $`m`$ is a power of two at least $`4`$, so $`y\ge2`$ and $`y^{10}\ge2y\ge m`$. Thus $`r\ge m`$. Since $`r`$ is odd and $`m`$ even, $`r+1-m\ge2`$ is even. Therefore the truncation in $`k=(r+1)\mathbin{\dot{-}} m`$ disappears, $`k\ge2`$, and $`r=k+m-1`$. The other natural subtraction in the unsigned line pair also does not truncate. Indeed, choose $`e_m\in\mathbb N`$ with $`m=2^{e_m+1}`$ and $`s=22(e_m+1)`$ by admissibility. Then $`s\ge22`$ and $`s\le32L`$ give $`L\ge11/16`$. Thus $`\exp(9L/2)\ge\exp(99/32)>\exp(3)>5`$, so $`r\ge\exp(5L)>5y\ge(5/2)m`$. Consequently $`t=5r>(25/2)m\ge11m+1`$, using $`m\ge2`$. Hence $`\max(t-11m-1,0)=t-11m-1`$, exactly as required by the unsigned character formula below.

For $`1\le j\le m`$, put $`p=k+j-1`$. The positive and negative ranks of $`W_j`$ are $`p`$ and $`m-j`$. The positive padding has size $`3m-j`$, the negative padding has size $`j`$, and the flat block has size $`6m+1`$. Consequently

```math
|C|=3m,\qquad |B|=r+9m+1=k+10m,\qquad |L_j|=12m-j+1.
```

The space on $`C\sqcup B`$ obtained by adjoining the definite carrier block to the padded $`W_j`$ has rank $`N=k+13m`$ and exactly $`m`$ negative signs. Its smaller complementary space is the carrier space of rank $`3m`$ and signature $`(2m,m)`$; its larger complementary space is definite of rank $`|B|`$. Put

```math
d_0=\frac{k+7m}{2}=\frac{k}{2}+7\frac m2.
```

Then $`|B|=3m+2d_0`$, $`N=2(3m+d_0)`$, and $`N\ge2m+2`$ because $`m\ge2`$ and $`k\ge2`$.

For completeness, the determinant count in the member polynomial has the required weight. Fix an infinite place $`\tau`$, write $`a(q)`$ for its row parameter and $`T=\lfloor t/2\rfloor-w_j(\tau)`$. The half-gap $`h_2=r^8`$ satisfies $`h_2>(t+1)/2`$ since $`r\ge3`$. For $`0\le q< p`$, the row-parameter formula gives $`a(q)>T`$. Indeed, for $`q< k-1`$, $`a(q)\ge1-k/2`$, whereas $`T\le\lfloor t/2\rfloor-3h_2<1-k/2`$; for $`q\ge k-1`$, $`a(q)=h_2-w_{q+2-k}(\tau)\ge h_2-w_j(\tau)>T`$. Here $`w_j\ge3h_2`$, $`k\le r+1`$, and $`w_v=w_0+vh`$ with $`w_0\ge h_2`$ and $`h=2h_2`$.

Successive row parameters strictly decrease, by $`1`$ in the initial block, by $`2h_2`$ in the tail, and by more than $`1`$ across the transition. Thus the plus count is zero at $`q=0`$ and is $`a(q-1)-a(q)-1`$ at $`1\le q< p`$. Since $`a(0)=k/2-1`$ and $`a(p-1)=h_2-w_j(\tau)`$, telescoping gives

```math
\sum_{q< p}k^+(\tau,q)=w_j(\tau)-h_2+k/2-p.
```

The [reduced half-gap](../definitions/grh_reduced_half_gap.md) is $`H=h_2-(t+1)/2`$. Hence the number $`I_\tau`$ of determinants at $`\tau`$ is

```math
I_\tau=\sum_{q< p}k^+(\tau,q)+H=w_j(\tau)-e_j.
```

The carrier character appearing in the member integral, using the [flat character](../definitions/grh_mu_flat.md), is

```math
\eta_j=\mu_{\mathrm{flat}}\upsilon^{m+e_j-jh}.
```

The definitions of the [lifted character](../definitions/grh_lift_char.md) and big character give, by multiplying their factors,

```math
\alpha:=c\eta_j=\beta_{\vartheta,j}\upsilon^m.
```

Its weight is $`m+e_j-w_j(\tau)=m-I_\tau`$. Its finite tame part is the same as that of $`c`$, since $`\eta_j`$ has trivial finite tame part. This verifies the weight equality for matching; item 7 verifies exact tame support at the places of the modulus.

The exchange character for the complementary ranks is

```math
\alpha^{-1}\upsilon^{3m+d_0}
=\left(\mu_j^0\mu\upsilon^{e_j-2m-d_0}\right)^{-1}.
```

Since

```math
e_j-2m-d_0=j+\frac{t-11m-1}{2},
```

this is exactly $`(\nu_\varnothing\mu)^{-1}`$, the inverse of the twisted character in the target's unsigned pair. The other two character calculations are

```math
c^{-1}\upsilon^m=(\nu_{+1}\mu)^{-1},\qquad
c\upsilon^{m/2}=(\nu_{-1}\mu^{-1})^{-1},
```

because $`\nu_{+1}=\upsilon^{-m}\chi^j`$ and $`\nu_{-1}=\upsilon^{-m/2}\chi^{-j}`$. Their indices are respectively $`d_0,m,m/2`$, precisely the target's three indices.

**2. The averaged finite partners.** This is an algebraic assertion requiring no exchange theorem. Let $`R,S`$ be commutative rings, $`S`$ finite, $`\phi:R\to S`$ a unital homomorphism, and $`\xi:R\to\mathbb C`$ a multiplicative character extended by zero on nonunits. Let the two ordered blocks have sizes $`b,a`$. For any function $`f`$ on $`a\times b`$ matrices over $`S`$, put

```math
F(Z)=\sum_{v\in\mathrm{GL}_b(S)}f(\phi(Z)v),
```

where $`Z`$ is an $`a\times b`$ matrix over $`R`$ and $`\phi`$ acts entrywise. For an $`a\times(b+a)`$ matrix $`X=[X_1\ X_2]`$ define

```math
\Phi(X)=\begin{cases}
\xi(\det X_2)F(X_2^{-1}X_1),&X_2\text{ invertible},\\
0,&\text{otherwise},
\end{cases}
```

and for a $`(b+a)\times b`$ matrix $`Y=\left[\begin{smallmatrix}Y_1\\Y_2\end{smallmatrix}\right]`$ define $`\Psi(Y)=\xi(\det Y_1)F(Y_2)`$. These are [partners](../definitions/grh_is_partner.md) for $`\xi^{-1}`$ and the block decomposition $`b\sqcup a`$.

To verify the value identity, let $`k\in\mathrm{GL}_{b+a}(R)`$, let $`Y`$ be its first $`b`$ columns, and let $`X`$ be the last $`a`$ rows of $`k^{-1}`$. The complementary-minor identity gives

```math
\det X_2=\det Y_1\,(\det k)^{-1}. \qquad\text{(P1)}
```

This identity holds over every commutative ring. For the universal matrix over the integers it follows on the open locus where the leading block and full matrix are invertible by eliminating that leading block and taking the determinant of its Schur complement. Clearing powers of the full determinant makes both sides polynomial expressions in the entries; equality in the localization of the integral polynomial ring implies their equality in that ring. Specializing and using invertibility of the full determinant proves the formula over $`R`$.

If $`Y_1`$ is noninvertible, (P1) makes $`X_2`$ noninvertible as well and both partner values are zero. If $`Y_1`$ is invertible, so is $`X_2`$, and the bottom-left block of $`k^{-1}k=1`$ gives $`X_1Y_1+X_2Y_2=0`$. Hence

```math
X_2^{-1}X_1=-Y_2Y_1^{-1}.
```

The change of index $`v\mapsto-\phi(Y_1)^{-1}v`$ is a bijection of $`\mathrm{GL}_b(S)`$, so $`F(X_2^{-1}X_1)=F(Y_2)`$. Applying $`\xi`$ to (P1) now proves

```math
\Phi(X)=\xi(\det k)^{-1}\Psi(Y).
```

The support conditions are also explicit. If $`\Phi(X)\ne0`$, then $`X_2`$ is invertible, and $`X`$ is the last block of rows of the invertible matrix $`\left[\begin{smallmatrix}1&0\\X_1&X_2\end{smallmatrix}\right]`$; take its inverse to obtain the required $`k`$. If $`\Psi(Y)\ne0`$, then $`Y_1`$ is invertible, and $`Y`$ is the first block of columns of $`\left[\begin{smallmatrix}Y_1&0\\Y_2&1\end{smallmatrix}\right]`$. This proves all partner conditions, including singular cases. In the intended application $`b=|C|`$, $`a=|B|`$, $`R=R_\vartheta`$, $`S=R_0`$, and $`f(Z)=\psi_0(\mathrm{tr}(Zi_1))`$, where $`\psi_0`$ is the fixed [primitive additive character](../definitions/grh_prim_add_char.md) of $`R_0`$ at $`\mathfrak m_{\mathrm{unt}}(2)`$ used in the definition of $`F^\natural_{j,i}`$. In this application, $`\phi:R_\vartheta\to R_0`$ is the quotient map.

**3. Row stabilization and column cutting.** Set $`i_1=uw`$ as in the target and define

```math
F(Y)=\sum_{v\in\mathrm{GL}_C(R_0)}
\psi_0\bigl(\mathrm{tr}(\phi(Y)vuw)\bigr).
```

Here $`Y`$ has rows indexed by $`B`$ and columns indexed by $`C`$. Let $`A\in\mathrm{GL}_B(R_\vartheta)`$ satisfy $`w\phi(A)=w`$. For each summand, cyclicity of rectangular traces gives

```math
\mathrm{tr}(\phi(A)\phi(Y)vuw)
=\mathrm{tr}(w\phi(A)\phi(Y)vu)
=\mathrm{tr}(w\phi(Y)vu)
=\mathrm{tr}(\phi(Y)vuw).
```

Rectangular cyclicity follows by writing the trace as the finite sum over the repeated row and column indices and permuting those indices. Thus $`F(AY)=F(Y)`$, with no division and no change of the summation variable.

Let $`E=\mathrm{Inc}(e)`$ and $`P=EE^{\mathsf T}`$, so $`E^{\mathsf T}E=1`$. Define $`H`$ to consist of invertible $`A`$ such that $`A(1-P)=1-P`$ and $`w\phi(A)=w`$. For any square matrix $`z`$ satisfying $`z(1-P)=1-P`$, one has $`z=1+(z-1)P`$. The determinant identity $`\det(1+UV)=\det(1+VU)`$, proved by taking the determinant of $`\left[\begin{smallmatrix}1&U\\-V&1\end{smallmatrix}\right]`$ in either block order, yields

```math
\det z=\det\bigl(E^{\mathsf T}zE\bigr). \qquad\text{(C1)}
```

Furthermore

```math
w\phi(zE)=w\phi(E)\quad\Longleftrightarrow\quad w\phi(z)=w. \qquad\text{(C2)}
```

Indeed, the forward implication follows by multiplying $`(w\phi(z)-w)\phi(E)=0`$ by $`\phi(E)^{\mathsf T}`$ and using $`\phi(z)-1=(\phi(z)-1)\phi(P)`$; the reverse implication is multiplication by $`\phi(E)`$.

Let $`\mathrm{Col}_{\xi,w,e}`$ be the column datum from the target. Equations (C1) and (C2), and invariance of $`F`$ under $`H`$, prove the pointwise identity

```math
\mathrm{Col}_{\xi,w,e}(zE)\,
\mathbf 1_{z(1-P)=1-P}\,F(Y)
=\begin{cases}
\xi(\det z)F(z^{-1}Y),&z\in H,\\
0,&\text{otherwise}.
\end{cases} \qquad\text{(C3)}
```

If the fixed-column condition fails, the left side is zero and $`z`$ cannot belong to $`H`$. If it holds, (C1) identifies its character factor with $`\xi(\det z)`$ and (C2) identifies its support condition. A singular $`z`$ has nonunit determinant and hence character value zero; an invertible $`z`$ meeting both conditions belongs to $`H`$, and $`F(z^{-1}Y)=F(Y)`$ because $`z^{-1}\in H`$. This checks every case of (C3). Item 7 converts (C3) into the corresponding equality of class sums at the exact level.

**4. Final scalar algebra, conditional on the analytic identities.** Denote by $`L_\varnothing,L_+,L_-`$ the three factors in the target's $`J_j(\vartheta)`$, identified in item 1, and put $`G_0=\#\mathrm{GL}_C(R_0)>0`$. Suppose the analytic identities established in items 5–7 supply constants $`A_0,B_0`$ independent of the twist, and scalars $`a_\vartheta,b_\vartheta`$ independent of $`u,i,g,w`$, with

```math
|a_\vartheta|^2=A_0/L_\varnothing,\qquad
|b_\vartheta|^2=B_0/(L_+L_-),
```

such that their two kernel identities combine to give the member integral as $`a_\vartheta b_\vartheta/G_0`$ times the target coset kernel sum. Taking the choices

```math
\kappa_\vartheta=\frac{a_\vartheta b_\vartheta}{G_0},\qquad
C_0=\frac{A_0B_0}{G_0^2}.
```

Their squared norm is $`C_0/J_j(\vartheta)`$. This follows by multiplicativity of squared complex modulus and the field identity $`(A/x)(B/y)=AB/(xy)`$. That identity remains true for totalized division: if either denominator is zero both sides are zero, and otherwise it is ordinary cancellation. Thus this scalar calculation introduces no nonvanishing assumption and does not accidentally remove the possible zero common line.

### Archimedean matching assertion

The following archimedean matching assertion is now proved, including its arbitrary-row case. It is needed twice: first for the ambient space on $`C\sqcup B`$, and then for the smaller carrier normalization. The full assertion and its base case are proved below, without using the source's intermediate declaration as a prerequisite.

Let $`T_n`$ be the signed space on $`n=M\sqcup l`$ with signs $`(+1,-1)`$, let $`T_b`$ be the signed space on $`b=p\sqcup l`$ with signs $`(+1,-1)`$, assume $`|n|\ge2|l|`$, and fix a bijection $`\epsilon:p\sqcup a\simeq M`$. Let $`d_\tau`$ be nonnegative integers, let $`\gamma_\tau=|l|-d_\tau`$, and let $`\eta_{\tau,t}`$, $`1\le t\le d_\tau`$, be $`p\times M`$ complex matrices. On matrices with rows $`a`$ and columns $`M`$, define

```math
D_\eta(X)=\prod_{\tau,t}\det\!\begin{pmatrix}\eta_{\tau,t}\\X_\tau\end{pmatrix}_{\epsilon}.
```

Regard its polynomial vector as a vector for $`\mathrm{Hom}(T_n,I_a)`$ by giving it no variables from the negative $`l`$ block. On matrices with rows $`n`$ and columns $`b`$, define

```math
Q_\eta(Z)=\prod_\tau\det(Z_{\tau,l,l})^{d_\tau+|n|-2|l|}
\prod_{\tau,t}\det(\eta_{\tau,t}Z_{\tau,M,p}).
```

Let $`\eta^0_{\tau,t}`$ be the same coordinate projection onto the $`\epsilon(p)`$ columns for every $`\tau,t`$, and put $`Q_0=Q_{\eta^0}`$. Write $`\Omega_{\gamma,0}`$ for the [real pair Weil action](../definitions/grh_real_pair_weil.md) of these weights on each relevant Fock space. For every vector $`v`$ in the first Fock space there is a scalar $`a(v)`$ such that the following holds for every family $`\ell_g`$ of continuous linear functionals on that space, indexed by the archimedean group of $`T_n`$, and every linear functional $`\ell'`$ on polynomials on $`\mathrm{Hom}(T_b,T_n)`$:

```math
\ell_g(\Omega_{\gamma,0}(h,k)z)=\ell_{gh}(z),
```

for all $`g,h,k,z`$, and

```math
\Omega_{\gamma,0}(1,x)v_{Q_0}=v_Q
\quad\Longrightarrow\quad
\ell_x(v)=\ell'(Q)
```

for all $`x,Q`$, imply

```math
a(v)\,\ell_1(v_{D_\eta})=\ell'(Q_\eta)\qquad\text{for every }\eta.
```

The polynomial vector on the left includes the stated positive-block embedding. This assertion requires more than applying the exchange theorem: that theorem supplies an arbitrary rapid vector $`v`$, whereas the target needs the entire explicit family $`D_\eta`$ with one scalar independent of $`\eta`$ and the tame triple. The determinant-span argument following the base case proves the assertion for arbitrary $`\eta`$ with exactly the scalar constructed in that base case. In the first application use $`|l|=m`$, $`|p|=2m`$, $`|a|=|B|`$, $`|n|=k+13m`$, and $`d_\tau=I_\tau`$ from item 1. The required negative-minor exponent is then $`I_\tau+|B|+m`$, exactly the exponent in the member polynomial. Items 5–7 below specialize the exchange theorem and make all kernel, measure and coefficient comparisons.

**Proved base case of item 5.** Use the notation in the preceding claim, and identify the positive columns $`M`$ with $`p\sqcup a`$ through $`\epsilon`$. Coordinates of the first Fock space split into matrices $`X_p`$ of shape $`a\times p`$, $`X_a`$ of shape $`a\times a`$, and $`Y`$ of shape $`a\times l`$. For $`|z|=1`$, let $`t_z`$ on $`M`$ be diagonal, equal to $`z^{-2}`$ on $`\epsilon(p)`$ and $`z^{-1}`$ on $`\epsilon(a)`$, and extend it by the identity on the negative block of $`n`$. Let $`o_z=z^{-1}1_a`$. Define

```math
T_z=\left(\prod_\tau\det(o_z)^{d_\tau}\right)
\Omega_{\gamma,0}(t_z,o_z).
```

By the [real polynomial action formula](../assets/grh_real_pair_weil_poly_vector.md), the determinant prefactor cancels the target determinant multiplier $`\det(o_z)^{-d_\tau}`$, and

```math
T_zv_P=v_{P((zX_p)_\tau,(X_a)_\tau,(zY)_\tau)}. \qquad\text{(B1)}
```

Indeed, in positive columns the substitution is $`o_z^{\mathsf T}Xt_z^{-1}`$, giving factors $`z`$ on $`p`$ and $`1`$ on $`a`$. In negative columns the substitution is $`o_z^{-1}Y`$, giving factor $`z`$. All source determinant multipliers are one because the source character weight is zero and $`t_z`$ is the identity on the negative block. This proves (B1) directly, with no negative-degree variables. Circle averaging therefore projects a polynomial onto its part independent of $`X_p`$ and $`Y`$.

Let $`A`$ be Haar probability averaging over the target compact group $`K=\prod_\tau U(a)`$ in the representation $`\Omega_{\gamma,0}(1,u)`$, and let $`B`$ be Haar probability averaging over $`T_z`$ on the circle. Both actions are isometric in the Fock $`L^1`$ norm: their coordinate substitutions are unitary, preserve Gaussian and Lebesgue measure, and their scalar factors have modulus one. They are strongly continuous on polynomials and, by [density of polynomial vectors](../assets/grh_dense_range_poly_vector.md) and the isometric bound, on all Fock vectors. The space is complete: an $`L^1`$-Cauchy sequence has an $`L^1`$ limit; apply the reproducing integral to that limit. The reproducing kernel has modulus at most one, so point evaluations of the reproduced function differ from those of the sequence by at most the $`L^1`$ distance. An almost-everywhere convergent subsequence identifies that function with the $`L^1`$ limit. Thus it satisfies the reproducing identity and is the Fock-space limit. These facts justify both Bochner averages as bounded operators. The two actions commute, since $`t_z`$ acts on the source and $`o_z`$ is central on the target.

For polynomials independent of $`X_p,Y`$, fixedness under $`K`$ is precisely

```math
P((u_\tau^{\mathsf T}X_{a,\tau})_\tau)
=\left(\prod_\tau\det u_\tau^{d_\tau}\right)P((X_{a,\tau})_\tau).
```

This forces $`P`$ to be a scalar multiple of $`\prod_\tau\det(X_{a,\tau})^{d_\tau}`$. To check it without an invariant-theory premise, differentiate this covariance along skew-Hermitian matrices. The differential equation is complex linear in the matrix, and skew-Hermitian matrices complexly span all complex matrices. Hence covariance holds along the exponential of every complex matrix. Every invertible complex matrix has a logarithm, by choosing logarithms of the eigenvalues in Jordan form and using the finite nilpotent logarithm on each block. Covariance therefore holds for all invertible matrices. Evaluating initially at identity matrices proves the asserted formula on the open set of invertible $`X_a`$, and polynomial identity proves it everywhere.

The image under $`AB`$ of a polynomial vector consequently lies on the line generated by

```math
v_*=v_{\prod_\tau\det(X_{a,\tau})^{d_\tau}}=v_{D_{\eta^0}}.
```

The equality follows by taking the determinant of the block matrix $`\left[\begin{smallmatrix}1&0\\X_p&X_a\end{smallmatrix}\right]`$ with columns ordered by $`\epsilon`$. This vector is nonzero, as seen at $`X_a=1`$. Its line is closed; boundedness of $`AB`$ and density now show that for every Fock vector $`v`$ there is a scalar $`a(v)`$ such that $`ABv=a(v)v_*`$. This scalar depends only on the fixed archimedean data and $`v`$.

Apply any functionals satisfying the two hypotheses of the matching assertion. Target invariance gives $`\ell_1(Aw)=\ell_1(w)`$. Equivariance gives

```math
\ell_1(T_zv)=\left(\prod_\tau z^{-|a|d_\tau}\right)\ell_{t_z}(v).
```

In the second Fock space the same real polynomial action formula gives

```math
\Omega_{\gamma,0}(1,t_z)v_{Q_0}
=\left(\prod_\tau z^{|a|d_\tau}\right)v_{Q_0}. \qquad\text{(B2)}
```

In fact its determinant multiplier at $`\tau`$ is $`\det(t_z)^{-d_\tau}=z^{(2|p|+|a|)d_\tau}`$, its positive minor is multiplied by $`z^{-2|p|d_\tau}`$, and the negative minor is unchanged. These are all its factors. The second functional hypothesis and (B2) therefore make $`\ell_1(T_zv)=\ell'(Q_0)`$ for every $`z`$. Passing the continuous functional through the two Bochner integrals yields

```math
a(v)\ell_1(v_{D_{\eta^0}})=\ell_1(ABv)=\ell'(Q_0).
```

This proves the full base case, including uniformity of its scalar and the required passage from polynomial vectors to arbitrary Fock vectors. The following argument extends it to arbitrary independent matrices $`\eta_{\tau,t}`$.


**Arbitrary determinant rows, with the same scalar.** Write $`E_p`$ for the $`M\times p`$ coordinate inclusion and $`\eta^0=E_p^{\mathsf T}`$, using $`\epsilon`$ to order $`M=p\sqcup a`$. Fix any tuple $`k=(k_\tau)_\tau\in\prod_\tau U(M)`$ and let $`g`$ be its positive-block embedding in $`G_\infty(T_n)`$, acting identically on $`l`$. Define a family of continuous functionals and a polynomial functional by

```math
\widetilde\ell_h=\ell_{gh},\qquad
\widetilde\ell'(P)=\ell'(S_gP),\qquad
\Omega_{\gamma,0}(1,g)v_P=v_{S_gP}.
```

The operator $`S_g`$ is a linear polynomial substitution with a determinant multiplier by the real polynomial action formula; both $`1`$ and $`g`$ commute with the sign matrices. The first functional hypothesis is inherited because $`\ell_{gh}(\Omega(x,u)z)=\ell_{ghx}(z)`$. If $`\Omega(1,x)v_{Q_0}=v_Q`$, the representation law gives $`\Omega(1,gx)v_{Q_0}=v_{S_gQ}`$, and the original second hypothesis gives $`\widetilde\ell_x(v)=\widetilde\ell'(Q)`$. Thus the already proved base case applies to these new functionals with the *same* $`a(v)`$; its construction from $`ABv`$ did not depend on any functional. Equivariance gives

```math
a(v)\ell_1(\Omega(g,1)v_{D_{\eta^0}})
=\ell'(S_gQ_0).                                                   \qquad\text{(R1)}
```

Put $`\eta^k_{\tau,t}=\eta^0k_\tau^{\mathsf T}`$ for every $`t`$ and $`c(k)=\prod_\tau\det(k_\tau)^{-d_\tau}`$. On the positive variables of the first space, $`\Omega(g,1)`$ substitutes $`X_\tau\mapsto X_\tau(k_\tau^{-1})^{\mathsf T}`$ and has multiplier one. Multiplying the stacked matrix on the right by $`k_\tau^{\mathsf T}`$ shows

```math
\Omega(g,1)v_{D_{\eta^0}}=c(k)v_{D_{\eta^k}}.
```

For the second space, $`\Omega(1,g)`$ substitutes $`Z_{M,p}\mapsto k_\tau^{\mathsf T}Z_{M,p}`$, leaves $`Z_{l,l}`$ unchanged, and has multiplier $`\det(k_\tau)^{\gamma_\tau-|l|}=\det(k_\tau)^{-d_\tau}`$. Consequently $`S_gQ_0=c(k)Q_{\eta^k}`$. Since $`c(k)\ne0`$, (R1) proves

```math
a(v)\ell_1(v_{D_{\eta^k}})=\ell'(Q_{\eta^k})\quad\text{for every }k.       \qquad\text{(R2)}
```

We now prove the simultaneous span statement needed to pass from (R2) to independent rows. Use variable matrices $`Y_\tau`$ of shape $`M\times p`$ and put

```math
R_\eta(Y)=\prod_{\tau,t}\det(\eta_{\tau,t}Y_\tau).
```

Let $`H`$ be the finite-dimensional space of polynomials homogeneous of degree $`|p|d_\tau`$ in each place's variables satisfying

```math
P((Y_\tau A_\tau)_\tau)=\prod_\tau\det(A_\tau)^{d_\tau}P(Y)
\quad\text{for all }A_\tau\in\mathrm{GL}_p(\mathbb C).
```

Every $`R_\eta`$ belongs to $`H`$. We claim that $`H`$ is spanned by the $`R_{\eta^k}`$ appearing in (R2). Give its ambient polynomial space the positive Hermitian form

```math
\langle P,Q\rangle=\pi^{-s}\int_{\mathbb C^s}
P(Y)\overline{Q(Y)}e^{-\|Y\|^2}\,dY,
```

where $`s`$ is the total number of entries of all $`Y_\tau`$. This converges for polynomials and is positive definite. Direct one-variable polar integration shows that distinct monomials are orthogonal and the squared norm of $`Y^\alpha`$ is $`\alpha!`$. In particular pairing against a polynomial using only the first $`p`$ rows ignores every monomial involving the other rows. For $`P\in H`$, covariance and evaluation on $`Y_\tau=E_pW_\tau`$ give

```math
P((E_pW_\tau)_\tau)=P((E_p)_\tau)\prod_\tau\det(W_\tau)^{d_\tau}.          \qquad\text{(R3)}
```

First this holds for invertible $`W_\tau`$, and polynomial identity extends it to all $`W_\tau`$. If $`R_0(Y)=\prod_\tau\det(E_p^{\mathsf T}Y_\tau)^{d_\tau}`$, monomial orthogonality and (R3) yield

```math
\langle P,R_0\rangle=K P((E_p)_\tau),\qquad
K=\left\|\prod_\tau\det(W_\tau)^{d_\tau}\right\|^2>0.                   \qquad\text{(R4)}
```

Here the norm defining $`K`$ is on the square variables $`W`$, so the Gaussian integrals in the unused rows contribute one. For any tuple of orthonormal $`p`$-frames $`V_\tau`$ in $`\mathbb C^M`$, extend each frame to a unitary basis. Unitary invariance of the Gaussian inner product, with the substitution carrying $`E_p`$ to $`V_\tau`$, turns (R4) into

```math
\left\langle P,\prod_\tau\det(V_\tau^*Y_\tau)^{d_\tau}\right\rangle
=K P((V_\tau)_\tau).                                                \qquad\text{(R5)}
```

As $`k`$ varies, the rows $`E_p^{\mathsf T}k_\tau^{\mathsf T}`$ run through all matrices $`V_\tau^*`$ of this kind. Thus a $`P\in H`$ perpendicular to every $`R_{\eta^k}`$ vanishes on all orthonormal frames. Each full-rank $`Y_\tau`$ has a Gram–Schmidt factorization $`Y_\tau=V_\tau A_\tau`$ with $`A_\tau`$ invertible. Covariance makes $`P`$ vanish on every tuple of full-rank matrices. Those tuples form a dense open set, so $`P=0`$. The orthogonal complement of the span in $`H`$ is therefore zero, proving the claim. Empty $`p`$ causes no exception: the matrix variable space is a point, all determinants are one, and $`H`$ consists of constants.

It remains to show that passage from $`R_\eta`$ to the *pair* $`(D_\eta,Q_\eta)`$ preserves linear relations. For the second component this is immediate from

```math
Q_\eta(Z)=\left(\prod_\tau\det(Z_{\tau,l,l})^{d_\tau+|n|-2|l|}\right)
R_\eta((Z_{\tau,M,p})_\tau).                                        \qquad\text{(R6)}
```

For the first, fix numerical matrices $`X_\tau`$ of shape $`a\times M`$. There exist a matrix $`Y_{X,\tau}`$ of shape $`M\times p`$ and a scalar $`b_{X,\tau}`$, independent of $`\eta`$, such that

```math
\det\begin{pmatrix}\eta\\X_\tau\end{pmatrix}_{\epsilon}
=b_{X,\tau}\det(\eta Y_{X,\tau})\quad\text{for every }\eta.             \qquad\text{(R7)}
```

If $`X_\tau`$ has deficient row rank, its rows are dependent and the left side is identically zero; take $`b_{X,\tau}=0`$ and any $`Y_{X,\tau}`$. Otherwise choose an invertible $`G`$ with $`X_\tau G=[0\ I_a]`$. Taking the determinant after multiplication by $`G`$ gives (R7) with $`Y_{X,\tau}=GE_p`$ and $`b_{X,\tau}=(\det G)^{-1}`$. This includes $`a=0`$ and $`p=0`$ with empty matrices and determinants interpreted as above. Multiplying (R7) for the independent rows gives

```math
D_\eta(X)=\left(\prod_\tau b_{X,\tau}^{d_\tau}\right)
R_\eta((Y_{X,\tau})_\tau).                                         \qquad\text{(R8)}
```

The exponent-zero convention is $`b^0=1`$, including $`b=0`$. Hence any finite linear relation among the $`R_\eta`$ gives a relation among the numerical values of $`D_\eta`$ at every $`X`$, and therefore among the polynomials $`D_\eta`$ themselves. Equations (R6) and (R8) prove that there is a well-defined linear map on their span sending $`R_\eta`$ to $`(D_\eta,Q_\eta)`$. The span result gives, for each arbitrary independent family $`\eta`$, finitely many unitary tuples $`k_i`$ and scalars $`r_i`$ such that

```math
(D_\eta,Q_\eta)=\sum_i r_i(D_{\eta^{k_i}},Q_{\eta^{k_i}}).
```

Linearity of polynomial vectors and of the two functionals now extends (R2) to $`\eta`$. This establishes the full matching assertion, with precisely the base-case scalar $`a(v)`$ and without any extra representation-theoretic premise.

**5. The analytic explicit matching identity.** Keep the signed spaces and polynomials of the matching assertion. Let $`W`$ be any framed Hermitian space on the ambient signed indices $`n`$, let $`V'`$ be a framed space on the signed indices $`b=p\sqcup l`$, and let $`I_a`$ be standard definite. Fix any bijection $`\sigma:b\sqcup a\simeq n`$ for the finite partner relation; it need not be the positive-block bijection $`\epsilon`$. Suppose

```math
|a|=|b|+2d,\quad |n|=2(|b|+d),\quad 2|l|+2\le |n|,\quad d\in\mathbb N.
```

For each [tame triple](../definitions/grh_is_tame_for.md) $`(\mathfrak m,\alpha,\chi)`$ of weight $`\gamma_\tau=|l|-d_\tau`$, there is a scalar $`c_\alpha`$, chosen independently of the partners, the row family, the second character and the evaluation point, such that

```math
|c_\alpha|^2=\frac{C}{\mathcal L(S,\alpha^{-1}\upsilon^{|b|+d},d)},          \qquad\text{(E1)}
```

Here $`C`$ is a scalar independent of the tame triple, and $`S`$ denotes the set of finite places dividing $`\mathfrak m`$. Write $`\mathrm{CS}_{K}`$ for the [standard class sum](../definitions/grh_std_class_sum.md) at level $`K`$. For every $`\chi^{-1}`$-partner pair $`(\Phi,\Psi)`$ for $`\sigma`$, every row family $`\eta`$, every character $`\beta`$ and every $`g\in G(W)`$,

```math
c_\alpha\mathrm{CS}_{K_0(I_a)}
 \left[h\mapsto\theta^{W,I_a}_{\alpha,\beta}[\Phi,D_\eta](g,(1,h))\right]
=\int_{G(V')}\theta^{V',W}_{\alpha/\beta,\alpha}[\Psi,Q_\eta](x,g)
\,d\mu_{V'}(x).                                                       \qquad\text{(E2)}
```

The positive-block embedding of $`D_\eta`$ in the first datum is understood. We prove (E1)–(E2) from the existing draft prerequisite statements, rather than assuming an explicit matching result.

The exchange input vector is $`v_{Q_0}`$. It is rapid by [finite weighted norms of polynomial vectors](../assets/grh_weighted_norm_poly_vector_ne_top.md). Put $`\nu=\alpha^{-1}\upsilon^{|b|+d}`$ and $`\mu_\tau=|b|+d-|l|+d_\tau`$. Inverting tameness and multiplying its character identity by the Weil-datum identity for the indicated power of $`\upsilon`$ shows that $`\nu`$ is tame of weight $`\mu`$ and residue character $`\chi^{-1}`$. Indeed, on integral finite norm-one ideles the splitting character has trivial finite tame part. Inversion replaces every residue character by its inverse and preserves its nontrivial support, and multiplication by that trivial finite part preserves the same support. The required weight inequality is

```math
2\mu_\tau+2|l|=|n|+2d_\tau\ge |n|.
```

The negative counts are $`|l|=0+|l|`$ and the rank hypotheses are precisely those stated above. Thus [exchange of theta integrals](../assets/grh_exchange_theorem.md) provides a fixed real $`D`$ and rapid $`v\in\mathcal F(W,I_a)`$ before the tame triple is chosen, and for each triple a single $`z\ne0`$ satisfying

```math
|z|^2=D\mathcal L(S,\nu,d),\qquad
\mathcal I_g(v)=z\int_{G(V')}
\theta^{V',W}_{\alpha,\alpha}[\Psi,Q_0](x,g)\,d\mu_{V'}(x),              \qquad\text{(E3)}
```

where $`\mathcal I_g(w)`$ is the theta integral for $`(W,I_a)`$ with characters $`(\alpha,1)`$ and finite datum $`\Phi`$, and with real vector $`w`$. The exchange rank-twist character equals $`\alpha`$, since $`|n|/2=|b|+d`$.

Fix partners and $`g`$ temporarily. The maps $`w\mapsto\mathcal I_{g(h,1)}(w)`$ are continuous complex-linear functionals for every $`h\in G_\infty(W)`$. In fact the constant function $`1`$ on the definite integrated group is automorphic and rapid by [rapid decay for definite groups](../assets/grh_mem_rapid_functions.md). Apply [continuous dependence of the theta lift on the datum](../assets/grh_theta_kernel_exists_clm_lift.md) to the swapped kernel and that constant, and compose its continuous functional with archimedean integration on the fixed named finite vector. Define

```math
\ell_h(w)=\mathcal I_{g(h,1)}(w),\qquad
\ell'(Q)=z\int_{G(V')}\theta^{V',W}_{\alpha,\alpha}[\Psi,Q](x,g)
\,d\mu_{V'}(x).
```

The last map is linear on all polynomials. To check actual integrability, the partner support makes every $`Y`$ with $`\Psi(Y)\ne0`$ the first $`b`$ columns of some invertible matrix, so those columns have a left inverse. By [rapid decay of modular theta kernels](../assets/grh_pair_theta_mod_datum_decay.md) and finite weighted norms, the displayed function of $`x`$ is rapid, and in particular bounded (take the rapid exponent zero). It is continuous because the theta action and its functional are continuous. The rational adelic quotient has finite Haar volume by [finite adelic quotient volume](../library/borel_finiteness_properties/assets/lib_adelic_finite_volume.md): a unitary group is connected and has no nontrivial character over its totally real ground field. For the latter assertion, over an algebraic closure its character group is generated by the determinant of $`\mathrm{GL}_b`$; the nontrivial automorphism of the CM extension sends this generator to its negative, so its fixed subgroup is zero. Write $`G=G(V')`$ and let $`\Gamma`$ be its conjugated rational unitary subgroup. This subgroup is discrete because conjugation back to rational matrix coordinates gives a continuous injection into the discrete set of rational adelic matrices. The group $`G`$ is locally compact, second countable and Hausdorff with its Borel structure, so part 3 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) gives a counting-measure cutoff. By item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the selected density $`\rho`$ is therefore measurable and satisfies $`\sum_{\gamma\in\Gamma}\rho(\gamma x)=1`$ for every $`x\in G`$. Since $`V'`$ is a framed Hermitian space of finite rank over the CM field $`E`$, part 5 of the same result gives finite total mass for the measure $`d\mu_{V'}(x)=\rho(x)\,dx`$ used in $`\ell'`$, where $`dx`$ is the designated Haar measure on $`G`$. Thus bounded continuity gives integrability for every polynomial, and linearity follows from linearity of the datum, theta functional and integral.

[Archimedean equivariance of integrated vectors](../assets/grh_pair_weil_integrated.md), with weights $`(\gamma,0)`$ for $`(\alpha,1)`$, and [theta-integral equivariance](../assets/grh_theta_integral_pair_weil.md) give

```math
\ell_h(\Omega_{\gamma,0}(x,u)w)=\ell_{hx}(w).
```

If $`\Omega_{\gamma,0}(1,x)v_{Q_0}=v_Q`$ in the second Fock space, apply (E3) at $`g(x,1)`$. [Right archimedean integrated equivariance](../assets/grh_pair_weil_integrated_right.md), with first character $`\alpha`$ of weight $`\gamma`$, changes the target translate $`(x,1)`$ on $`W`$ into precisely the datum $`v_Q`$. The representation law then gives $`\ell_x(v)=\ell'(Q)`$. These are the two hypotheses of the full functional matching assertion proved above. Therefore, with its fixed scalar $`a(v)`$,

```math
a(v)\mathcal I_g(v_{D_\eta})
=z\int_{G(V')}\theta^{V',W}_{\alpha,\alpha}[\Psi,Q_\eta](x,g)
\,d\mu_{V'}(x).                                                       \qquad\text{(E4)}
```

We next compute the left integral's class-sum factor. For $`u\in\prod_\tau U(a)`$, the real polynomial action on the first space has multiplier $`\prod_\tau\det(u_\tau)^{-d_\tau}`$ and substitutes $`X_\tau\mapsto u_\tau^{\mathsf T}X_\tau`$. Each of the $`d_\tau`$ stacked determinants contributes $`\det u_\tau`$, so $`v_{D_\eta}`$ is fixed. The unused negative variables introduce no factor because $`u`$ has no negative block. Hence the theta integrand is constant in the target archimedean variable.

For $`A\in\mathrm{GL}_a(R)`$, where $`R=\mathcal O_E/\mathfrak m`$, partner covariance gives

```math
\Phi(A^{-1}X)=\chi(\det A)^{-1}\Phi(X).                                \qquad\text{(E5)}
```

To verify it rather than assume it, write a supported $`X`$ as the last inverse rows of $`k`$. Replacing $`k`$ by $`k\mathrm{diag}(1_b,A)`$ in the order $`\sigma`$ multiplies its determinant by $`\det A`$, leaves its first $`b`$ columns unchanged, and replaces those inverse rows by $`A^{-1}X`$. The two partner value identities give (E5). Multiplication by $`A^{-1}`$ preserves the set of matrices completable to inverse rows, so off that support both sides are zero. For $`k\in K_0(I_a)`$ put $`A=\mathrm{red}_{\mathfrak m}(k)`$. The [integral finite action on modulus data](../assets/grh_pair_weil_mod_datum_kf.md) changes $`\Phi`$ to $`\Phi(A^{-1}\cdot)`$ and multiplies by $`\alpha(\det_f k)=\chi(\det A)`$ by tameness. Equation (E5) cancels those scalars. Thus the full datum is fixed by the target $`K_\infty\times K_0`$.

Let $`V_a>0`$ be the Haar volume of $`K_\infty=\prod_\tau U(a)`$ with the measure fixed in the quotient setup. The definite standard-level class set is finite, as can be checked directly from the recorded finite-volume premise without assuming finiteness of a finitary sum. First, each rational stabilizer $`\Gamma_h=\Gamma_f\cap hK_0h^{-1}`$ is finite: letting $`\Gamma\le G(I_a)`$ be the full adelic image of the rational unitary group of $`I_a`$ (which is closed and discrete, as in the preceding paragraph), both $`G_\infty(I_a)`$ and $`hK_0h^{-1}`$ are compact, so $`\Gamma\cap(G_\infty(I_a)\times hK_0h^{-1})`$ is finite; since the finite-adelic projection is injective on rational points, it identifies this intersection with $`\Gamma_h`$. (Equivalently, part 6 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) applied to the definite space $`I_a`$ and its open integral level $`K_0`$ directly gives both stabilizer finiteness and class-set finiteness.) To see class-set finiteness directly from the finite-volume premise as well, in positive rank choose a place $`v`$ over an odd rational prime $`p`$. The local congruence group $`1+p\mathrm{Mat}_a(\mathcal O_v)`$ has no nontrivial torsion: if $`I+X`$ has prime order $`q`$ and $`0<\|X\|\le p^{-1}`$, the term $`qX`$ in $`(I+X)^q-I`$ strictly dominates all later terms. For $`q\ne p`$ this follows from $`\|q\|=1`$; for $`q=p`$ the intermediate binomial coefficients have norm $`p^{-1}`$ and $`\|X\|^p<\|X\|/p`$ since $`p\ge3`$. A general nontrivial finite-order element would yield one of prime order. Since each $`\Gamma_h`$ is finite, its transport $`h^{-1}\Gamma_h h\le K_0`$ is a finite group embedding faithfully in its $`v`$-component, so reduction modulo $`p`$ injects it into the fixed finite group $`\mathrm{GL}_a(\mathcal O_v/p\mathcal O_v)`$. Its order is therefore bounded uniformly by that group's order. The compact double-coset pieces of the definite adelic quotient have volumes $`V_a/\#\Gamma_h`$, by quotienting $`K_\infty\times K_0`$ by this finite stabilizer, with finite Haar volume of $`K_0`$ normalized to one. They are disjoint open pieces. Countable additivity and finite quotient volume imply that there are only finitely many, since their volumes have a uniform positive lower bound. In rank zero the groups and the class set are singletons. This argument applies to each definite standard-level class set used below.  The integrand is continuous, rational-invariant, and right $`K_0`$-invariant, so [adelic quotient integration at a level](../assets/grh_integral_eq_class_integral_of_is_level.md) applies. Its level index at $`K_0`$ is one, and the stabilizer intersection in the finite class integral is $`K_0`$ itself, again of index one. Its infinite integral is the constant value times $`V_a`$. Therefore

```math
\mathcal I_g(v_{D_\eta})=V_a\mathrm{CS}_{K_0(I_a)}
 [h\mapsto\theta^{W,I_a}_{\alpha,1}[\Phi,D_\eta](g,(1,h))].              \qquad\text{(E6)}
```

The volume is finite and nonzero since $`K_\infty`$ is nonempty compact with nonzero Haar measure. Put

```math
c_\alpha=\frac{a(v)V_a}{z},\qquad C=\frac{|a(v)|^2V_a^2}{D}.
```

For every existing tame triple, $`z\ne0`$ and (E3) force both $`D\ne0`$ and $`\mathcal L(S,\nu,d)\ne0`$. Substituting its squared norm proves (E1), and (E4)–(E6) prove (E2) for $`\beta=1`$. All fixed factors in $`C`$ were chosen before the triple. If there are no tame triples, totalized division defines a harmless $`C`$ and there is no identity to check. Finally replacing $`1`$ by $`\beta`$ in the first kernel and $`\alpha`$ by $`\alpha/\beta`$ as first character in the second kernel multiplies both sides by the same scalar $`\beta(\det g)^{-1}`$. This follows directly from the determinant factors in the pair Weil representation and proves (E2) for arbitrary $`\beta`$, without an extra weight hypothesis on $`\beta`$.

**6. Carrier normalization, including its phase.** Let $`m>0`$ be even, put $`J=I_m`$, $`A=I_{3m}`$ and let $`H`$ be the signed space of signature $`(2m,m)`$. Use the fixed frames of these spaces throughout. Let $`\mathfrak 1`$ be the unit-ideal modulus, let $`P_H`$ on $`\mathrm{Hom}(J^-,H)`$ be the product over infinite places of the negative-negative $`m\times m`$ determinant raised to $`2m`$, and define

```math
\mathcal F_H(x)=\int_{G(J^-)}
\theta^{J^-,H}_{\upsilon^m,1}[1,P_H]_{\mathfrak1}(y,x)\,d\mu_{J^-}(y),
```

```math
\Xi_c(u)=\mathrm{CS}_{K_0(J)}
 [h\mapsto\theta^{J,A}_{c,1}[1,1]_{\mathfrak1}((1,h),(1,u))].
```

These are the fixed carrier function and the carrier coefficient needed here. The unit-modulus kernels have constant finite datum. That datum can be moved to any modulus without changing it: apply [compatibility with reduction between moduli](../assets/grh_mod_datum_factor.md) with the smaller ideal contained in the unit ideal and with residue function $`1`$. We shall use this to apply both direct-sum identities at the same modulus. The integral defining $`\mathcal F_H`$ exists, since the integrated space $`J^-`$ is definite, its constant function is rapid by the definite-group prerequisite, and continuous theta lifting against a rapid function is integrable.

For $`c`$ tame of weight zero with residue character $`\chi`$ at $`\mathfrak m`$, there is $`b_c`$, chosen before $`x`$, with

```math
|b_c|^2=\frac{B_0}
 {\mathcal L(S,c^{-1}\upsilon^m,m)\mathcal L(S,c\upsilon^{m/2},m/2)},      \qquad\text{(K1)}
```

```math
b_c\mathrm{CS}_{K_0(A)}
 [u\mapsto\Xi_c(u)\,
 \theta^{H,A}_{\upsilon^m,c}[\chi\circ\det,1]_{\mathfrak m}(x,(1,u))]
=\mathcal F_H(x).                                                     \qquad\text{(K2)}
```

Here $`B_0`$ depends only on the fixed spaces, field and $`m`$, not on $`c`$ or its tame triple. We now prove this assertion from the determinant normalization and item 5.

Apply [determinant-kernel normalization](../assets/grh_std_class_sum_det_mod_kernel_eq.md) to $`J`$, determinant weight zero, and the inverted tame character $`c^{-1}`$ with residue character $`\chi^{-1}`$. It gives a fixed real $`B_1`$ and $`\gamma_1`$ satisfying

```math
|\gamma_1|^2=\frac{B_1}{\mathcal L(S,c\upsilon^{m/2},m/2)},\qquad
\gamma_1\mathrm{CS}_{K_0(J)}
 [h\mapsto\theta^{J,J}_{c^{-1},c^{-1}}[\chi^{-1}\circ\det,1](z,(1,h))]=1
                                                                            \qquad\text{(K3)}
```

for every $`z\in G(J)`$. The tame inversion hypotheses were checked in item 5. Let $`n`$ be the unit scalar supplied by [negating the first space](../assets/grh_exists_mod_kernel_neg_left.md) for $`(J,J)`$, and let $`\eta_{\mathfrak m}`$ be the reduction of the fixed finite adelic norm-minus-one unit. The residue character has modulus one at every unit: the units of the finite residue ring form a finite group, so its nonzero character values are roots of unity. At nonunits both it and its inverse are zero. Therefore the conjugated residue datum in that negation identity is, for every square matrix $`X`$,

```math
\overline{\chi^{-1}(\det(\eta_{\mathfrak m}^{-1}X))}
=\chi(\eta_{\mathfrak m})^{-m}\chi(\det X).
```

The polynomial $`1`$ is unchanged by conjugating its coefficients. Conjugate (K3), use the real rational stabilizer weights in the class sum, and identify $`z^-`$ with an arbitrary $`y\in G(J^-)`$. With

```math
\alpha=c\upsilon^m,\qquad
\delta=\overline{\gamma_1}\,n\,\chi(\eta_{\mathfrak m})^{-m},
```

the exact resulting identity is

```math
\delta\mathrm{CS}_{K_0(J)}
 [h\mapsto N(y,h)]=1,\quad
N(y,h)=\theta^{J^-,J}_{\alpha,\alpha}[\chi\circ\det,1](y,(1,h)).          \qquad\text{(K4)}
```

In particular $`\delta\ne0`$, and $`|\delta|^2=|\gamma_1|^2`$.

Now use item 5 with ambient $`W=J\oplus H`$, larger definite space $`A=I_{3m}`$, smaller space $`J^-`$, $`|l|=m`$, $`p=\varnothing`$, $`d_\tau=0`$ and $`d=m`$. The positive block has size $`3m`$, so its bijection from $`p\sqcup a`$ is the identity after the stated ordering. All size hypotheses hold: $`|W|=4m=m+3m`$, the negative count is $`m`$, and $`4m\ge2m+2`$ as $`m\ge2`$. The character $`\alpha=c\upsilon^m`$ is tame of weight $`m`$ and residue character $`\chi`$, since $`\upsilon^m`$ has weight $`m`$ with trivial finite tame part and preserves the exact support. The first polynomial $`D`$ is $`1`$. The matched polynomial is $`P_H`$ embedded in the $`H`$ rows of $`J\oplus H`$, since its negative determinant exponent is $`4m-2m=2m`$. The exchange input character in (E1) is

```math
\alpha^{-1}\upsilon^{m+m}=c^{-1}\upsilon^m.
```

Thus there is $`\gamma_2`$, uniform in all evaluation points, with

```math
|\gamma_2|^2=\frac{B_2}{\mathcal L(S,c^{-1}\upsilon^m,m)},               \qquad\text{(K5)}
```

where $`B_2`$ is fixed independently of the tame triple.

For the finite bijection use $`b\sqcup a=J\sqcup H`$ in its actual ambient order. Define

```math
\Phi([X_J\ X_H])=\chi(\det X_H),\qquad
\Psi\!\begin{pmatrix}Y_J\\Y_H\end{pmatrix}=\chi(\det Y_J).
```

They are $`\chi^{-1}`$-partners. Indeed, (P1) gives their value identity, and nonzero values make the respective square blocks invertible, so the triangular completions already written in item 2 give both support conditions. The unaveraged functions here have constant factor one; no carrier general-linear-group cardinality occurs in this application.

At an ambient point $`((1,h),x)`$, apply (E2) with second character $`1`$. [Factorization under a source direct sum](../assets/grh_mod_kernel_sum_left.md) and the constant-modulus comparison above identify its left integrand as

```math
T(h,u)K(x,u),\quad
T(h,u)=\theta^{J,A}_{c,1}[1,1]_{\mathfrak1}((1,h),(1,u)),\quad
K(x,u)=\theta^{H,A}_{\upsilon^m,1}[\chi\circ\det,1]_{\mathfrak m}(x,(1,u)).
```

Here the source characters multiply to $`c\upsilon^m=\alpha`$, both second characters are $`1`$, the first finite datum is $`1`$, and the second is $`\chi(\det X_H)`$; both real polynomials are $`1`$. These verify all inputs of the source-sum identity. [Factorization under a target direct sum](../assets/grh_mod_kernel_sum_right.md) identifies the right integrand as

```math
N(y,h)\,L_c(y,x),\qquad
L_c(y,x)=\theta^{J^-,H}_{\alpha,1}[1,P_H]_{\mathfrak1}(y,x).
```

Both factors have first character $`\alpha`$, their second characters multiply to $`\alpha`$, their finite data multiply to $`\chi(\det Y_J)`$, and the second polynomial occupies exactly the negative $`H`$ rows. Thus we have proved

```math
\gamma_2\mathrm{CS}_{K_0(A)}[u\mapsto T(h,u)K(x,u)]
=\int_{G(J^-)}N(y,h)L_c(y,x)\,d\mu_{J^-}(y).                           \qquad\text{(K6)}
```

Take the class sum at $`K_0(J)`$ over $`h`$ and multiply by $`\delta`$. The definite class sets at these standard levels are finite, as in the quotient-to-class-sum argument of item 5. Their weights are the same reciprocal rational stabilizer orders, independent of the other variables, so the two finite sums commute. The sum over $`h`$ is well defined on its double cosets $`\Gamma_{J,f}\backslash G_f(J)/K_0(J)`$: in the left expression, $`T(h,u)`$ is right $`K_0(J)`$-invariant by the [integral finite action on modulus data](../assets/grh_pair_weil_mod_datum_kf.md) with second character $`1`$ and constant datum $`1`$. For left invariance under the finite projection $`\gamma_f`$ of a rational element $`\gamma=(\gamma_\infty,\gamma_f)\in\Gamma_J`$, apply the [real polynomial action formula](../assets/grh_real_pair_weil_poly_vector.md) to the source element $`\gamma_\infty\in G_\infty(J)`$, the target element $`1\in G_\infty(A)`$, and $`P=1`$: since $`A=I_{3m}`$ has no negative signs and the second character is trivial (weight $`0`$), the source determinant exponent on the positive block is $`0`$, the negative block is empty, and the substitution fixes $`1`$. By [archimedean equivariance of integrated vectors](../assets/grh_pair_weil_integrated.md), inserting $`\gamma_\infty`$ at the source point $`(1,\gamma_f h)`$ leaves the value unchanged, so $`T(\gamma_f h,u)=\theta^{J,A}_{c,1}[1,1]_{\mathfrak 1}((\gamma_\infty,\gamma_f h),(1,u))=\theta^{J,A}_{c,1}[1,1]_{\mathfrak 1}(\gamma(1,h),(1,u))=T(h,u)`$ by full adelic left $`\Gamma_J`$-invariance of the theta kernel. On the right, $`N(y,h)`$ is right $`K_0(J)`$-invariant because $`\alpha`$ is tame with residue $`\chi`$ and its determinant factors cancel, and its real target action fixes $`P=1`$ because its weight $`m`$ equals the negative source count $`m`$, so the same insertion of $`\gamma_\infty`$ and full adelic target $`\Gamma_J`$-invariance give $`N(y,\gamma_f h)=N(y,h)`$. All functions in (K6) are integrable in $`y`$: the combined datum has full-column-rank support by the partner condition, so the same decay and finite-volume argument used in item 5 applies. Finite summation can therefore pass through this integral. Using (K4) gives

```math
\delta\gamma_2\mathrm{CS}_{K_0(A)}[u\mapsto\Xi_c(u)K(x,u)]
=\int_{G(J^-)}L_c(y,x)\,d\mu_{J^-}(y).                                 \qquad\text{(K7)}
```

Finally the first character in $`L_c`$ is $`c\upsilon^m`$ rather than $`\upsilon^m`$, so its pair-character factor gives

```math
L_c(y,x)=c(\det x)\,
\theta^{J^-,H}_{\upsilon^m,1}[1,P_H]_{\mathfrak1}(y,x).
```

Likewise replacing second character $`1`$ by $`c`$ in $`K(x,u)`$ multiplies it by $`c(\det x)^{-1}`$. Multiplying (K7) by that nonzero scalar gives (K2) with

```math
b_c=\gamma_2\overline{\gamma_1}\,n/\chi(\eta_{\mathfrak m})^m.
```

This proves the phase as well as its uniformity. Taking squared norms and using (K3) and (K5) proves (K1) with $`B_0=B_1B_2`$. The products and divisions here use the totalized convention of item 4; for every actual tame triple, (K4) already forces the first normalization scalar to be nonzero. No independent source carrier theorem is assumed.


**7. Specialization, finite averaging, and the row-level coefficient identity.** Let $`\mathfrak a=\mathfrak m(\vartheta,2)`$, let $`R_\vartheta=\mathcal O_E/\mathfrak a`$, and write $`\phi:R_\vartheta\to R_0`$ for reduction. Write $`\xi`$ for the residue character of $`c=\chi^j\mu_\vartheta`$. Its residue-field factors are $`\omega_v^j\psi_{\vartheta,v}`$. These have exact support $`S=M\cup Q_\vartheta`$. Indeed, $`1\le j\le m\le8m`$, so [small nonzero powers detect the chosen places](../assets/grh_omega_zpow_ne_one.md) makes $`\omega_v^j`$ nontrivial precisely on $`M`$. The coprimality in the twist definition makes $`Q_\vartheta`$ disjoint from $`M`$ and its conjugate: a prime above either chosen rational prime divides $`g(0)g(1)`$, whereas every residue norm in $`Q_\vartheta`$ is coprime to that product. Thus on $`M`$ the twist factor is trivial, on $`Q_\vartheta`$ the $`\omega`$ factor is trivial and the twist factor is nontrivial, and elsewhere both factors are trivial. Since the exponent is $`2\ne0`$, the [prime divisors of the level modulus](grh_places_modulus_eq_union.md) are exactly $`S`$, with exponent two on $`M`$ and one on $`Q_\vartheta`$. Its conjugate disjointness is part of the level datum. By transitivity of the norm, $`\overline{\pi_G}`$ has absolute norm $`(g_0g_1)^{[E:K]}>1`$. It is a nonzero nonunit, so it belongs to a nonzero prime ideal, which contains $`\pi_G\overline{\pi_G}=g_0g_1`$ and hence some $`g_i`$. This gives a chosen place. The [chosen-place bijection](../definitions/grh_chosen_equiv.md) above $`g_0`$ sends the identity infinite place of $`E`$ to a place $`v_0\in M`$. For the underlying tame character of $`\vartheta`$ and exponent $`2\ne0`$, this is the witness in the [nonemptiness of the modulus places](grh_nonempty_modulus_places.md). Indeed, $`\mathfrak a\subseteq\mathfrak M^2\subseteq\mathfrak p_{v_0}`$, so $`v_0\in S`$ even if $`Q_\vartheta`$ is empty. The weight formula for $`\chi`$ and the twist gives weight zero for $`c`$, with residue character $`\xi`$. Multiplying by $`\eta_j`$ gives the tame triple $`(\mathfrak a,\alpha,\xi)`$ of weight $`m-I_\tau`$ required in item 5. Inversion and multiplication by a character with trivial finite tame part preserve this support. In (E1) and (K1) the argument of $`\mathcal L`$ is $`S=M\cup Q_\vartheta`$. Its norm prefactor runs over $`S`$, and its partial Hecke $`L`$-function omits the Euler factors at $`S\cup\bar S`$, where $`\bar S`$ consists of the conjugates of the places in $`S`$.

Put $`T=T_j`$ as in the member-function definition and $`U=I_C\oplus T`$, in this order. Regroup its positive indices as $`\mathrm{Fin}(p)\sqcup L_j`$, where $`L_j=A\sqcup(F\sqcup C)`$ and $`A=\mathrm{Fin}(3m-j)`$. Its negative indices are the $`m`$ indices $`\nu^-`$ from that definition. The regrouping sends the positive basis vector numbered $`q< p`$ of $`W_j`$ to $`q`$, leaves each padding and flat coordinate in its indicated block, and moves the definite carrier block to the final $`C`$ block of $`L_j`$. Since all frames are the diagonal frames specified in the space definitions, this is a sign-preserving reindexing of the spaces and their group points. The [kernel reindexing identity](../assets/grh_mod_kernel_reindex.md) applies. Use the same positive-block ordering bijection $`\epsilon`$ as the line-multiplier definition, and take its row family $`\eta=\eta_{\tau,\iota}`$. Denote its stacked determinant product by $`D_i`$.

The polynomial $`Q_\eta`$ in item 5 becomes exactly $`Q_{j,i}`$, extended independently of the $`I_C`$ rows. To check every factor, its negative minor has rows $`\nu^-`$ and columns the negative carrier coordinates, and exponent

```math
I_\tau+|U|-2m=I_\tau+|B|+m.
```

Each row family indexed by $`(q,c')`$ is the coordinate projection onto the ordered rows $`\nu_q^+`$: multiplying it by the positive-row variable matrix gives exactly $`\Delta^+_{\tau,q}`$ of the member definition. There are $`\kappa^+(\tau,q)`$ copies. Each of its remaining $`H`$ matrices is supported on $`F`$, and its product with the variable matrix gives precisely the selected short-row minor in $`\Pi_{(d,\lambda)}`$. The definite carrier rows never occur in any of these matrices. These checks prove equality as polynomials, with the determinant order fixed by $`\epsilon`$ on both sides, so no sign is absorbed into a member-dependent scalar.

Let $`f(Z)=\psi_0(\mathrm{tr}(Zi_1))`$ for $`Z`$ of shape $`B\times C`$. Use item 2 with $`b=C`$, $`a=B`$, $`R=R_\vartheta`$, $`S=R_0`$ and this $`f`$, obtaining partners $`\Phi_i,\Psi_i`$. Let $`\widetilde g_i(g)`$ be the point of $`T`$ with component $`g`$ on $`W_j`$, identity on the padding, and $`g_d`$ on $`F`$. Item 5 supplies $`a_\vartheta`$, before $`i,u,w,g`$ are chosen, such that

```math
a_\vartheta\mathrm{CS}_{K_0(B)}
 [h\mapsto\theta^{U,I_B}_{\alpha,\beta}[\Phi_i,D_i]
 (( (1,c'),\widetilde g_i(g)),(1,h))]
=\int_{G(S_{\mathrm{car}})}
 \theta^{S_{\mathrm{car}},U}_{\upsilon^m,\alpha}
 [\Psi_i,Q_{j,i}](x,((1,c'),\widetilde g_i(g)))\,d\mu(x),              \qquad\text{(S1)}
```

for every $`c'\in G_f(C)`$, where $`\beta=\beta_{\vartheta,j}`$. Moreover $`|a_\vartheta|^2=A_0/L_\varnothing`$ by (E1) and item 1.

Here is the precise effect of the finite general-linear-group average. Set $`G_0=\#\mathrm{GL}_C(R_0)>0`$ and $`\Psi_0(Y)=\xi(\det Y_C)f(\phi(Y_B))`$. For each $`v\in\mathrm{GL}_C(R_0)`$ choose $`k_v\in K_0(C)`$ reducing to $`v`$ at the untwisted modulus. Such lifts exist by [reduction of the chosen lift](../assets/grh_reduction_k0_lift_mod.md). Let $`A_v`$ be the reduction of $`k_v`$ at $`\mathfrak a`$. Then $`\phi(A_v)=v`$, tameness gives $`\alpha(\det k_v)=\xi(\det A_v)`$, and direct substitution proves

```math
\Psi_i(Y)=\sum_v\xi(\det A_v)^{-1}\Psi_0(YA_v).                       \qquad\text{(S2)}
```

For singular $`Y_C`$ both sides are zero; otherwise multiplicativity of its determinant cancels $`\xi(\det A_v)^{-1}`$ against $`\xi(\det A_v)`$, leaving $`\xi(\det Y_C)\sum_v f(\phi(Y_B)v)=\Psi_i(Y)`$. By the finite integral action formula, the $`v`$th theta summand on the right of (S1) is the kernel with datum $`\Psi_0`$ evaluated at $`xk_v`$. The polynomial has not changed, since $`k_v`$ has identity archimedean component. Since the target splits as $`U=I_C\oplus T`$ and $`\Psi_0(Y)=\xi(\det Y_C)f(\phi(Y_B))`$ factors across this decomposition, target direct-sum factorization splits the kernel at $`\mathfrak a`$ into the $`I_C`$-factor with datum $`\xi\circ\det`$ at $`\mathfrak a`$ and the $`T`$-factor with datum $`f\circ\phi`$ at $`\mathfrak a`$; since $`f\circ\phi`$ is the pullback of $`f`$ along $`\phi\colon\mathcal O_E/\mathfrak a\to R_0`$, modulus reduction places the second factor at the untwisted modulus $`\mathfrak m_{\mathrm{unt}}(2)`$, giving

```math
\theta^{S_{\mathrm{car}},I_C}_{\upsilon^m,c}
 [\xi\circ\det,1](xk_v,(1,c'))\,
\theta^{S_{\mathrm{car}},T}_{\upsilon^m,\eta_j}
 [f,Q_{j,i}](xk_v,\widetilde g_i(g)).                                 \qquad\text{(S3)}
```

The second datum in (S3) is reduced to the untwisted modulus by [modulus reduction](../assets/grh_mod_datum_factor.md). The characters multiply correctly because $`c\eta_j=\alpha`$.

Multiply (S1) by $`b_c\Xi_c(c')`$ and take its class sum over $`K_0(C)`$, where $`b_c\in\mathbb C`$ is the fixed scalar supplied by item 6 for the tame triple $`(\mathfrak a,c,\xi)`$. Pulling the $`c'`$-independent second factor of (S3) out of the class sum over $`K_0(C)`$ and substituting the multiplied identity (K2) at $`xk_v`$ replaces $`b_c\mathrm{CS}_{K_0(C)}[c'\mapsto\Xi_c(c')\,\theta^{S_{\mathrm{car}},I_C}_{\upsilon^m,c}[\xi\circ\det,1](xk_v,(1,c'))]`$ directly by $`\mathcal C_m(xk_v)`$ (writing $`\mathcal C_m=\mathcal F_H`$ for the carrier function of item 6), requiring no division by $`b_c`$. The carrier $`\mathcal C_m`$ is right $`K_0(C)`$-invariant: its finite datum is constant and $`\upsilon^m`$ is trivial on finite integral norm-one units, so the finite action formula fixes its datum. Right translation by $`k_v`$ preserves the quotient integral. This follows either by Haar change of variables in a fundamental domain or directly from the cutoff construction: translating the cutoff again sums to one on each rational orbit, and the compact right-translation modulus is one. Thus each of the $`G_0`$ summands has the same integral $`F^\natural_{j,i}(g)`$. All preceding exchanges are finite sums of integrable functions. For integrability before factorization, the supported $`Y_C`$ is invertible and gives a left inverse to the full column matrix, so the decay and finite-volume argument of item 5 applies. This also applies to each translated $`\Psi_0`$ term and justifies linearity without assuming an otherwise unproved product-integrability assertion. We obtain

```math
F^\natural_{j,i}(g)=\frac{a_\vartheta b_c}{G_0}
 \mathrm{CS}_{K_0(C)}\mathrm{CS}_{K_0(B)}
 [ (c',h)\mapsto\Xi_c(c')\,
 \theta^{U,I_B}_{\alpha,\beta}[\Phi_i,D_i]
 (((1,c'),\widetilde g_i(g)),(1,h))].                                 \qquad\text{(S4)}
```

It remains to identify the double class sum, with its exact weights. Fix $`uw=i_1`$ and let $`H_w`$ be the row stabilizer of item 3. On matrices $`[Y\ z]`$ of shape $`B\times(C\sqcup B)`$ put

```math
\mathcal D_w([Y\ z])=
 \mathrm{Col}_{\xi,w,e}(zE)\,
 \mathbf1_{z(1-P)=1-P}\,F(Y),\quad
F(Y)=\sum_v\psi_0(\mathrm{tr}(\phi(Y)vuw)).                       \qquad\text{(S5)}
```

Here $`E=\mathrm{Inc}(e)`$ and $`P=EE^{\mathsf T}`$. Item 3 proves its invariance under the appropriate twisted $`H_w`$ action. For $`K_w=\mathrm{red}_{\mathfrak a}^{-1}(H_w)`$, finite reduction identifies $`K_0(B)/K_w`$ with $`\mathrm{GL}_B(R_\vartheta)/H_w`$; surjectivity follows from the same lifting result. For coset representatives $`A`$ the finite Weil action gives the datum $`\xi(\det A)\mathcal D_w(A^{-1}[Y\ z])`$. Summing it over these cosets gives $`\Phi_i([Y\ z])`$. Indeed if $`z`$ is singular every term vanishes. If $`z`$ is invertible, (C3) shows that the only contributing coset is $`zH_w`$, and for $`A`$ in that coset the value is

```math
\xi(\det A)\xi(\det(A^{-1}z))F(A^{-1}Y)
=\xi(\det z)F(z^{-1}Y).
```

The last equality uses $`A=z h_0`$ with $`h_0\in H_w`$ and the invariance from item 3. This is exactly $`\Phi_i`$, including its singular case.

The real vector $`D_i`$ is fixed by the target compact group, as checked in item 5. Consequently these finite translations of its theta function give its ordinary right translates at $`h`$. The weighted class-sum identity is

```math
\mathrm{CS}_{K_0(B)}\theta[\Phi_i,D_i]
=\mathrm{CS}_{K_w}\theta[\mathcal D_w,D_i].                      \qquad\text{(S6)}
```

There is no index factor in (S6). To verify this explicitly, fix a $`K_0(B)`$ class represented by $`h`$ and set $`\Gamma_h=h^{-1}\Gamma h\cap K_0(B)`$, where $`\Gamma`$ is the finite-adelic rational subgroup of $`I_B`$, transporting its finite rational stabilizer into the standard compact level. This group acts on $`K_0(B)/K_w`$. The refined classes are its orbits. An orbit represented by $`kK_w`$ contributes $`\theta(hk)/\#(\Gamma_h\cap kK_wk^{-1})`$. Summing the coset trace with weight $`1/\#\Gamma_h`$ gives the same expression by orbit-stabilizer, since its orbit has $`\#\Gamma_h/\#(\Gamma_h\cap kK_wk^{-1})`$ elements. The theta function descends to these classes: rational equivariance follows from the theta functional; when a rational element has a nontrivial real component, compact invariance of $`D_i`$ removes it. Right $`K_w`$ invariance follows from (S5), (C3) and tameness. This proves (S6) at the definition's reciprocal stabilizer weights. The level $`K_w`$ is precisely the [row-fixing level](../definitions/grh_row_fixing_level.md) of the target auxiliary pair.

We finish the polynomial coefficient identification in (S6), rather than assuming an unrecorded line-coordinate assertion. Write $`y`$ for the positive $`W_j`$ variables and $`Z`$ for those on $`L_j`$. From the column-count formula, $`\kappa^+(\tau,p)=H`$ and $`\kappa^+(\tau,q)=0`$ for $`q>p`$. For the former, the two row parameters straddle $`T_\tau=\lfloor t/2\rfloor-w_j(\tau)`$ at $`p`$, so subtraction gives $`h_2-(t+1)/2=H`$; beyond $`p`$ the preceding row parameter is already at most $`T_\tau`$. By item 1 the count at $`q=0`$ is zero, and for $`1\le q< k-1`$ the consecutive row parameters differ by one, so $`\kappa^+(\tau,q)=0`$ there as well. The transition at $`q=k-1`$ contributes $`w_1(\tau)-h_2-k/2>0`$. Thus every $`q< p`$ with positive count satisfies $`k-1\le q< p`$, and $`p=k+j-1`$ gives $`p-q\le j\le m`$. In its stacked determinant, the top $`2m`$ coordinate rows therefore occupy precisely columns $`q,\ldots,p-1`$ of the positive block and their remaining distinct columns in $`A`$. Expand along these top coordinate rows, retaining their signs. The remaining determinant uses the first $`q`$ columns $`y`$ and only columns of $`Z`$. Its Laplace expansion in those $`q`$ columns is a $`\mathbb C[Z]`$-linear combination of the $`q\times q`$ minors in the first $`q`$ columns of $`y`$. A determinant belonging to one of the $`H`$ flat row families instead has all its top entries in $`Z`$; expanding in the first $`p`$ columns of $`y`$ gives a $`\mathbb C[Z]`$-linear combination of $`p\times p`$ flag minors. These Laplace identities include their permutation signs and do not require the selected short rows to be independent.

Multiplying the expansions shows that $`D_i`$ belongs to the span over $`\mathbb C[Z]`$ of the tableau minor products $`b_l`$ with multiplicities $`\kappa^+`$. By [the chosen standard tableau set theorem](../assets/grh_is_std_tableau_set_epsilon.md), these span exactly the span of the chosen $`b_l`$. Thus write $`D_i=\sum_l d_l(Z)b_l(y)`$. Let $`H_\kappa`$ be the hook number and $`G`$ the Weyl Gram matrix for this weight, and put $`P_{lm}=\langle b_l,b_m\rangle_F`$. The hook number is positive: the integer highest polynomial is nonzero (its value at the identity is one), and its self-pairing is the sum of its squared integer coefficients times positive monomial factorials. The [Gram–Fock identity](../assets/grh_weyl_gram_mul_fock_pairing.md) gives $`GP=H_\kappa I`$. The matrix $`P`$ is symmetric by its bilinear monomial formula, so if $`Q_l=\langle D_i,b_l\rangle_F/H_\kappa`$, then $`Q=P d/H_\kappa`$ and $`GQ=d`$. Therefore, over $`\mathbb C[Z]`$,

```math
D_i(y,Z)=\sum_l\mathrm{poly}_{\kappa^+}(\mathbf1_l)(y)\,
 Q_l(Z).                                                            \qquad\text{(S7)}
```

The $`Q_l`$ in (S7) are exactly the polynomials defining the line multiplier, since both use the same $`D_i`$, Fock pairing and hook number. Substituting the positive [Fock letters](../definitions/grh_letter_poly.md) sends $`y_{\tau,x,q}`$ to the variable with column the basis vector numbered $`q`$ of $`W_j`$: its sign is positive and its ordering is $`q`$. It gives the positive letter polynomial in the definition of $`\mathrm{CKS}`$, without a negative-letter contribution.

Under the earlier regrouping, the datum (S5) splits into the following three factors: the column datum $`\mathrm{Col}_{\xi,w,e}`$ on $`W_j`$; the single inclusion-matrix indicator on $`I^-_{\mathrm{Fin}(j)}`$; and the datum $`\Phi_{i_1}`$ of the line multiplier on $`I_{L_j}`$. The fixed-column condition in (S5) fixes exactly the padding and flat columns, while the unfixed $`C`$ block supplies the sum $`\sum_v\psi_0(\mathrm{tr}(\phi(z_C)v i_1))`$. This checks the split entry by entry, including its zero values. The [auxiliary first character](../definitions/grh_aux_pair_a.md) is $`a_O=\upsilon^{m-j}`$. Hence its product with the negative-padding character $`\upsilon^j`$ and the $`L_j`$ character $`\beta`$ is $`\upsilon^m\beta=\alpha`$, as required for source-sum factorization; the second character is $`\beta`$ for all three factors. The evaluation points on these blocks are respectively $`g`$, the identity, and $`(1,\mathrm{diag}(1_A,g_d,c'))`$. Apply source-sum factorization to each summand of (S7), use linearity in the polynomial, and take the finite $`c'`$ class sum against $`\Xi_c(c')`$. Its coefficient at $`l`$ is precisely the displayed definition of $`y_{\vartheta,j,i}(h)_l`$, including its negative-padding theta constant. Taking the remaining class sum at $`K_w`$ therefore identifies the double sum in (S4) with

```math
\mathrm{CKS}_{O_{\vartheta,j}}
 (\beta_{\vartheta,j},w,e,y_{\vartheta,j,i})(g).                       \qquad\text{(S8)}
```

Choose $`a_\vartheta`$ from item 5 and $`b_c`$ from item 6 for each twist, and put

```math
\kappa_\vartheta=a_\vartheta b_c/G_0,\qquad
C_0=A_0B_0/G_0^2.
```

Their choices precede every member, evaluation point and factorization $`uw=i_1`$. Equations (S4) and (S8) give the frozen function identity for all of them. The character and index equalities of item 1 identify the three factors in their squared norm with exactly $`J_j(\vartheta)`$; item 4 proves $`|\kappa_\vartheta|^2=C_0/J_j(\vartheta)`$ with the specified totalized division, including a possible zero common line. The argument used $`u,w`$ only through $`uw=i_1`$ and the trace identity in item 3. No rank or injectivity condition on these matrices is needed. In particular the same formulas apply when the target's middle index set $`a`$ is empty: then $`uw=0`$, every trace in $`F`$ is zero, and the same chosen scalars work. This proves both assertions of the statement.

## Formalization

```lean
lemma Data.cosetKernelSum_eq_fNatural {P} {D : Data P} {a} [Fintype a] j : ∃ C, ∃ c : D.Twist → ℂ,
  ∀ ϑ, ‖c ϑ‖ ^ 2 = C / heckeValueProd j ϑ ∧ ∀ (u : Matrix _ a (D.untwistedModulus 2).ResRing) i g
  (w : Matrix a _ (D.untwistedModulus 2).ResRing), u * w = i.1 → fNatural j i g = c ϑ *
  cosetKernelSum (D.auxPair ϑ j) (bigChar ϑ j) w (.trans .inl .inl) (lineMultiplier ϑ j i) g
```
