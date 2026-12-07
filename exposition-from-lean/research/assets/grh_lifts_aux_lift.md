---
type: lemma
title: "Hecke eigenvalue transfer for the auxiliary adjoint theta lift"
status: draft
source:
  kind: note
depends_on: [grh_fits_params_aux_pair, grh_places_level_modulus, grh_adjoint_theta_eq_form_lift, grh_inner_aux_lift, grh_is_spherical_with_to_alg_form_iff, grh_is_spherical_with_form_lift, grh_char_unramified_at, grh_proj_on_name_vac_elem, grh_is_spherical_with_of_mem_eigen_part, grh_is_hc_param_param_v, grh_proj_on_integrated, grh_diagram_weight_apply, grh_lowest_k_type_eq, grh_staircase_harmonic_highest, grh_gap_exists_is_joint_harmonic, grh_gap_unique, grh_is_edge_of_is_joint_harmonic, grh_pair_weil_integrated, grh_exists_level_pair_weil, grh_pair_weil_integrated_fin, grh_lift_mul_right, grh_gap_mem_rapid_functions, grh_splitting_char_u1_weights, grh_to_poly_weyl_eval, grh_exists_norm_mul_height_pow_le, grh_gap_inst_weil_data_e, grh_is_std_tableau_set_epsilon, grh_pair_weil_integrated_all]
uses_definitions: [grh_aux_pair, grh_aux_lift, grh_rank_diff, grh_aux_datum, grh_data_level_places, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_lift_index, grh_row_index, grh_space_w, grh_principal_forms, grh_hecke_operator, grh_form_v, grh_aux_pair_lifts, grh_hecke_poly_op, grh_hecke_poly_eval, grh_trivial_hecke, grh_frob_value, grh_aux_pair_a, grh_aux_pair_b, grh_param_w, grh_space_petersson, grh_form_lift, grh_pair_theta_kernel, grh_type_kernel, grh_fock_datum, grh_highest_vector, grh_param_v, grh_to_alg_form, grh_is_split_off_level, grh_eigen_part, grh_space_hom, grh_std_space_2, grh_proj_on, grh_poly_vector, grh_harmonic_poly, grh_integrated, grh_shape_z, grh_is_edge_2, grh_real_pair_weil, grh_has_weight, grh_space_finite_part, grh_is_arrow, grh_mixed_cartan_embedding, grh_aux_pair_det_exp, grh_aux_pair_kappa, grh_tensor_poly, grh_fock_letters, grh_data_e, grh_ds_kernel, grh_highest_poly, grh_is_cusp_kernel, grh_is_half_edge, grh_is_joint_harmonic, grh_is_match_2, grh_is_std_tableau_set, grh_lowest_k_type, grh_params_correspond, grh_rapid_functions, grh_space_2, grh_space_height, grh_space_is_form, grh_splitting_char, grh_staircase_weight, grh_std_tableau, grh_tableau_poly, grh_theta_kernel, grh_to_poly, grh_uniformizer_2, grh_weyl_eval, grh_weyl_gram, grh_weyl_kernel, grh_two_rho]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.lifts_auxLift"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "137-143"
  statement_hash: "ff61a960280e"
  proof_hash: "62dd7697318d"
---

## Statement

Let $`P`$ be a parameter object, $`D`$ an admissible datum over $`P`$, $`\vartheta\in \mathrm{Tame}(D)`$, and $`j\in J_{\mathrm{lift}}`$. Put $`E=E_D`$, $`R=I_{Y_0}`$, $`N=R\sqcup\{0,\ldots,t_{\mathrm{aux},D}-1\}`$, $`W=W^{(D)}(j)`$, and $`O=O_D(\vartheta,j)`$. Write $`r=|R|`$, $`n=|N|`$, and $`k=\Delta_O=n-r`$. This natural-number subtraction is not truncated here, since it is required of $`O`$ that $`r<n`$.

For every function $`p:\Sigma_f(E)\times\mathbb N\to\mathbb C`$ and every $`y\in \mathcal F_D(W)`$ satisfying

```math
y\in\bigcap_{x\in\Sigma_f(E)\times\mathbb N}\ker\bigl(T_x-p(x)\,\mathrm{id}\bigr),
```

where for $`x=(u,i)`$, $`T_x`$ is the action of $`T_{u,i}`$ for $`D`$ on $`\mathcal F_D(W)`$, zero unless $`u`$ is split and off the level of $`D`$, put $`z=\theta_D^{*}(\vartheta,j)(y)\in \mathcal F_V(O)`$. Then $`\mathrm{Lifts}_O(z,(w,i)\mapsto p(w,i))`$.

Explicitly, for every split finite place $`w`$ of $`E`$ outside the closure $`\Sigma_O\cup\overline{\Sigma_O}`$ under complex conjugation of the set $`\Sigma_O`$ of chosen and twist places of $`O`$, the underlying function $`z_0`$ of $`z`$ is spherical at $`w`$ for the right regular representation $`\rho`$, and, for every $`T\in\mathbb C`$,

```math
\mathcal H_{\mathrm{split}}(\rho,h_w,T)z_0=F_w(T)z_0,
```

where $`h_w`$ denotes the splitting condition and

```math
F_w(T)=\left(\prod_{l=0}^{k-1}(1-q_w^{l}a_wT)\right)
\mathrm{Hecke\,evaluation}(R,w,p_w)\!\left(\frac{q_w^k a_w}{b_w}T\right),
\qquad p_w(i)=p(w,i),
```

```math
a_w=\mathrm{frob\,value}(a_O,R,w),\qquad
b_w=\mathrm{frob\,value}(b_O,N,w),\qquad q_w=|\mathcal O_E/w|.
```

Here the product is the trivial Hecke polynomial, $`a_O`$ and $`b_O`$ are the two characters of $`O`$, and the Hecke operations and Frobenius values have exactly the normalizations of their definitions. Division is complex division, with $`x/0=0`$. No nonvanishing assumption on $`y`$ or its lift is imposed.

## Proof

Fix $`p`$ and $`y`$ as in the statement and put $`z=\theta_D^*(\vartheta,j)(y)`$. Use the prescribed CM type and Weil datum on $`E=E_D=E(P,s_D)`$ ([Definition A.351](../definitions/grh_data_e.md), the proof of Theorem 7.29 of the paper, and [Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md)). The middle tag in $`I_Y(D)`$ makes $`R`$ nonempty, and $`R\hookrightarrow N`$ makes $`N`$ nonempty ([Definition A.311](../definitions/grh_row_index.md) and [Definition A.443](../definitions/grh_aux_pair.md)). Write $`V=I_\bullet(E,N)`$, $`H=\mathrm{Hom}(W,V)`$, $`e_W=e^{\mathrm{type}}(l_W,\varepsilon_O)`$ and $`e_V=e^{\mathrm{type}}(l_V,\mathbf 1)`$. The source signs in $`O`$ are those of $`W`$, so $`y`$ is in $`\mathcal A(W,e_W)`$ by the definition of principal-level forms ([Definition A.432](../definitions/grh_principal_forms.md)). Since $`j\in J_{\mathrm{lift}}`$, we have $`1\le j\le m_D`$ and $`l_W`$ fits $`O`$ ([Definition A.309](../definitions/grh_lift_index.md) and [Lemma A.465](grh_fits_params_aux_pair.md)). The adjointness identity gives

```math
\langle z,\Xi\rangle_{\mathbb C}=P_W(y,\theta_O\Xi)
\qquad(\Xi\in\mathcal F_V(O)).
```

Here $`\theta_O`$ is the auxiliary theta map, the left pairing is the auxiliary level pairing at the identity automorphism of $`\mathbb C`$, and the right pairing is Petersson ([Definition A.561](../definitions/grh_aux_lift.md) and [Adjointness of the auxiliary theta lift](grh_inner_aux_lift.md)). Let $`v^+=v^+(\kappa_O,l_V)`$ and $`f=\phi_O(v^+)=I_H(\Phi)\Upsilon_O`$, where $`\Phi`$ is the Fock vector of the harmonic polynomial attached to $`v^+`$ ([The adelic Fock datum of an auxiliary pair](../definitions/grh_fock_datum.md)). Write $`\mathcal K_O`$ for the pair theta kernel with characters $`a_O,b_O`$.

Fix a split finite place $`w`$ outside $`\Sigma_O\cup\overline{\Sigma_O}`$. The chosen places of $`D`$ are among the places of $`O`$, so neither $`w`$ nor $`\bar w`$ is chosen for $`D`$ ([Definition A.443](../definitions/grh_aux_pair.md) and Split finite places of $`E`$ away from the chosen places and their conjugates [↗](../definitions/grh_is_split_off_level.md)). The source eigenspace condition therefore gives sphericity at $`w`$ with polynomial eigenvalue $`P_w(X)=\mathrm{Hecke\,evaluation}(R,w,p_w)(X)`$, where $`p_w(i)=p(w,i)`$ ([Spherical Hecke polynomial action on principal-level eigenforms at split places](grh_is_spherical_with_of_mem_eigen_part.md)). Also $`r<n`$ gives $`n=r+k`$.

Let $`r_\eta`$ count columns of sign $`\eta\in\{+,-\}`$, and let $`\eta_0=\upsilon_{U(1)}`$ be the restriction of the splitting character. If a norm-one idèle $`u`$ has integral finite part, its inverse $`\bar u`$ also has integral finite part. Its finite part is then an integral unit, and $`\eta_0(u)=\prod_\tau u_\tau`$ by the unit formula and $`|u_\tau|=1`$. Thus $`\eta_0`$ has weight one and trivial tame part. Taking the $`r_-`$-th power gives $`a_O`$ weight $`\gamma_\tau=r_-`$ and trivial tame part. The formula $`b_O=\mu_O\eta_0^{\lfloor n/2\rfloor}`$ gives $`b_O`$ weight $`\gamma'_\tau=\lfloor n/2\rfloor+\mathrm{wt}_O(\tau)`$ and the same tame part as $`\mu_O`$ ([Splitting character of a CM number field](../definitions/grh_splitting_char.md), [Definition A.200](../definitions/grh_has_weight.md), [Definition A.443](../definitions/grh_aux_pair.md), and [Definition A.419](../definitions/grh_aux_pair_lifts.md)). At $`w`$ and $`\bar w`$ both tame parts are trivial. For the idèle $`u`$ of a local unit at $`w`$, with component $`1`$ elsewhere, $`u/\bar u`$ has finite unit components supported at $`w,\bar w`$ and all infinite components equal to $`1`$. The weight formula gives $`a_O(u/\bar u)=b_O(u/\bar u)=1`$. Both base changes are therefore unramified at $`w`$ in the local-unit sense required for transfer ([Definition A.200](../definitions/grh_has_weight.md), [Definition A.295](../definitions/grh_frob_value.md), and [Spherical Hecke eigenvalue transfer under the theta lift](grh_is_spherical_with_form_lift.md)).

The supporting places of $`\mathfrak m_S(2)`$ for the level datum of $`O`$ are exactly $`\Sigma_O`$ ([Lemma A.230](grh_places_level_modulus.md)). The vacuum datum $`\Upsilon_O`$ is named from those places. The projection away from their conjugation closure fixes it. Commutation with the integrated action then gives

```math
P_H^{\{w\}} f
=I_H(\Phi)\bigl(P_H^{\{w\}}\Upsilon_O\bigr)
=I_H(\Phi)\Upsilon_O=f.
```

These are the named-vacuum and integration identities in [Projections away from the conjugation closure fix named vacuum vectors](grh_proj_on_name_vac_elem.md) and [Finite-place projection commutes with the integrated archimedean Heisenberg action](grh_proj_on_integrated.md), applied to the datum in [Auxiliary finite datum on the Hermitian space of homomorphisms](../definitions/grh_aux_datum.md).

To establish the arrow condition, fix an infinite place $`\tau`$. Fitting supplies the matched parameters $`(l_V(\tau),-l_W(\tau))`$ for the standard Fock pair with rows $`N`$ of sign $`\mathbf1`$, columns $`R`$ of signs $`\varepsilon_O`$, and weight arguments $`(\gamma_\tau,-\gamma'_\tau)`$. Let $`k^\eta(\tau,h)=k_O^\eta(\tau,h)`$. Fitting makes the order label of a sign-$`\eta`$ column its decreasing rank in $`\eta l_W(\tau,\cdot)`$ within that sign. Both parameters are injective and the heights satisfy $`k^\eta(\tau,h)=0`$ for $`h>r_\eta`$. Thus any two occurring opposite-sign heights sum to at most $`r<n`$. Write $`c_{\eta,q}`$ for the column of sign $`\eta`$ with rank $`q<r_\eta`$ ([Lemma A.465](grh_fits_params_aux_pair.md), [Correspondence of doubled Harish-Chandra parameters at every infinite place](../definitions/grh_params_correspond.md), and [Matching of doubled Harish–Chandra parameters for a Fock dual pair](../definitions/grh_is_match_2.md)).

Let $`\iota\colon N\to\{0,\ldots,n-1\}`$ be the fixed enumeration used to define $`l_V`$. The target parameter satisfies

```math
l_V(\tau,a)=H_\tau(\iota(a)),\qquad
H_\tau(s)=2\left(e_O(\tau)+\sum_{s<h<n}\kappa_O(\tau,h)\right)+n-1-2s.
```

For $`s+1<n`$ we have $`H_\tau(s)-H_\tau(s+1)=2+2\kappa_O(\tau,s+1)>0`$. Thus the decreasing ranks for $`l_V(\tau,\cdot)`$ and $`-l_V(\tau,\cdot)`$ are $`d_+(a)=\iota(a)`$ and $`d_-(a)=n-1-\iota(a)`$. Put $`Y^\eta_{\tau,a,i}=\mathbf 1_{\{i=d_\eta(a)\}}`$ for $`i\in\mathbb N`$. The highest-vector definition gives $`v^+=b_{\kappa_O}(Y^+)`$ (Doubled Harish–Chandra parameter on $`V`$ [↗](../definitions/grh_param_v.md) and [Definition A.130](../definitions/grh_highest_vector.md)). See the [Target enumeration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L72-L74).

The Cartan matrix $`M`$ in the harmonic-polynomial definition uses the mixed weight $`\kappa_O(\tau,h)=k^+(\tau,h)+k^-(\tau,\max(n-h,0))`$. Its top-vector identity uses the same enumeration $`\iota`$ and the identity and reversal permutations, so its evaluation arrays are $`Y^+`$ and $`Y^-`$. Putting $`x=b_{k^+}(Y^+)`$ and $`y^-=b_{k^-}(Y^-)`$, the identity over $`\mathbb C`$ gives $`(Mv^+)_{(u,v)}=x_u y^-_v`$. The outer product is indexed by $`(v,u)`$ and vectorization takes its $`(v,u)`$ entry at coordinate $`(u,v)`$. Hence

```math
Mv^+=b_{k^+}(Y^+)\otimes b_{k^-}(Y^-)
```

with scalar $`1`$ ([Definition A.412](../definitions/grh_harmonic_poly.md) and [Integral mixed Cartan embedding of Weyl lattices](../definitions/grh_mixed_cartan_embedding.md)). See also the [Cartan matrix and top-vector identity](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Dual/MixedCartan.lean#L20-L26) and the [Matrix vectorization](https://github.com/leanprover-community/mathlib4/blob/56a005855ea17e0b0958f73ec801ae140b0a1679/Mathlib/LinearAlgebra/Matrix/Vec.lean#L38-L41) convention.

The tensor polynomial at these coordinates factors as

```math
\sum_{u,v}x_u y^-_v L_{1,k^+,u}L_{-1,k^-,v}
=\left(\sum_u x_u L_{1,k^+,u}\right)
 \left(\sum_v y^-_v L_{-1,k^-,v}\right).
```

This is the product of the two signed letter polynomials in [Definition A.412](../definitions/grh_harmonic_poly.md).

To evaluate either signed letter polynomial, fix $`\lambda=k^\eta`$ and let $`\mathcal I`$ be the finite set of infinite places of $`E`$. Use independent arrays $`y,u`$ with rows $`(\tau,a)`$ for $`\tau\in\mathcal I`$, $`a\in N`$, and columns in $`\mathbb N`$. Put $`A=\mathbb Z[y]`$ and $`K(y,u)=f^+_\lambda(y^{\mathsf T}u)`$, with blockwise products and height bound $`n`$. Write $`b_i`$ for the products across blocks of the minor products of the chosen standard tableaux ([Finite Type of Tableaux in the Chosen Standard Set](../definitions/grh_std_tableau.md) and [Tableau polynomial associated with a row map](../definitions/grh_tableau_poly.md)). The Gram matrix uses the two indexed linear combination maps

```math
C_A(\xi)=\sum_i\xi_i b_i(u),\qquad
C_{\mathbb Z}(\zeta)=\sum_j\zeta_j b_j(y)
```

over $`A`$ and $`\mathbb Z`$, respectively (the indexed minor-product maps in [Definition A.34](../definitions/grh_to_poly.md) and [Weyl Gram matrix of the minor-product kernel](../definitions/grh_weyl_gram.md)).

For $`0\le h<n`$, put $`[h]=\{0,\ldots,h-1\}`$. Order $`N`$ once and take submatrices with that row order on subsets $`S`$. Cauchy–Binet in each block gives

```math
\det\bigl((y_\tau^{\mathsf T}u_\tau)_{[h],[h]}\bigr)
=\sum_{\substack{S\subset N\\|S|=h}}
\det\bigl((y_\tau)_{S,[h]}\bigr)
\det\bigl((u_\tau)_{S,[h]}\bigr).
```

In the determinant expansion of the matrix product, terms with repeated row indices from $`N`$ cancel by alternation. Grouping the remaining terms by their underlying ordered subset gives the two determinants in each summand. For $`h=0`$ the single summand is $`1`$. Multiplying over places, heights, and the $`\lambda(\tau,h)`$ copies of each height expands $`K`$ into a sum of products of two tableau minor products, each of shape $`\lambda_\tau`$ in block $`\tau`$. The standard-tableau spanning result applies to each $`(N,n,\lambda_\tau)`$ because $`N`$ is finite and the signed shape has natural multiplicities with all used heights below $`n`$. Its standard-set property gives spanning of every tableau polynomial and independence of the chosen polynomials over any commutative coefficient ring ([standard tableau spanning result](grh_is_std_tableau_set_epsilon.md), [Finite Type of Tableaux in the Chosen Standard Set](../definitions/grh_std_tableau.md), and [Standard tableau sets](../definitions/grh_is_std_tableau_set.md)).

Expand the tableau products in $`y`$ and $`u`$ separately in the chosen block bases over $`\mathbb Z`$. Multiplying over blocks gives integers $`c_{ij}`$ such that

```math
K(y,u)=\sum_i b_i(u)\sum_j c_{ij}b_j(y).
```

Thus $`K`$ belongs to the range of $`C_A`$. The products $`b_i(u)`$ are linearly independent over $`A`$. In a relation, group by the tableau index of one block and use its independence over $`A`$ with the other blocks' $`u`$ variables adjoined. Repeating for the other blocks makes every coefficient zero. The first section must therefore select $`\sum_j c_{ij}b_j(y)`$ at index $`i`$. This polynomial lies in the range of $`C_{\mathbb Z}`$, so the second section expresses it as $`\sum_j(G_\lambda)_{ij}b_j(y)`$. Substituting these expressions gives

```math
K(y,u)=\sum_{i,j} b_i(u)(G_\lambda)_{ij}b_j(y).
```

Now evaluate $`y`$ at $`Y^\eta`$ over $`\mathbb C`$, keeping $`u=U`$ polynomial. The Weyl evaluation and Gram polynomial definitions identify the two sides as

```math
\mathrm{poly}_\lambda\bigl(b_\lambda(Y^\eta)\bigr)(U)
=\sum_{i,j}b_i(U)(G_\lambda)_{ij}b_j(Y^\eta)
=f^+_\lambda\bigl((Y^\eta)^{\mathsf T}U\bigr).
```

This applies to both signs, including shapes with no positive-height factors ([Evaluation of Weyl basis minor products](../definitions/grh_weyl_eval.md), [Definition A.34](../definitions/grh_to_poly.md), and [Weyl kernel polynomial](../definitions/grh_weyl_kernel.md)).

For a positive height $`h`$ with $`k^\eta(\tau,h)>0`$, the minor entry at $`i,q<h`$ is $`U_{\tau,d_\eta^{-1}(i),q}`$. The sign-$`\eta`$ Fock substitution makes it $`Z_{\tau,d_\eta^{-1}(i),c_{\eta,q}}`$, since $`q<h\le r_\eta`$ and the rank labels are unique. Thus the polynomial for $`\Phi`$ is the product over $`\tau`$ of

```math
P_\tau=\prod_{\eta\in\{+,-\}}
\prod_{\substack{0\le h<n\\ k^\eta(\tau,h)>0}}
\det\!\left(Z_{\tau,d_\eta^{-1}(i),c_{\eta,q}}\right)_{0\le i,q<h}^{\,k^\eta(\tau,h)}.
```

Height zero contributes $`1`$ ([Highest polynomial as a product of leading principal minors](../definitions/grh_highest_poly.md) and [Definition A.125](../definitions/grh_fock_letters.md)).

At a row of decreasing rank $`s=\iota(a)`$, the lowest $`K`$-type of $`l_V(\tau)`$ equals the diagram weight plus the determinant exponent. Writing $`e_O=e_O(\tau)`$ in the next display, the mixed weight gives

```math
\begin{aligned}
e_O+\sum_{s<h<n}\kappa_O(\tau,h)
&=\sum_{s<h<n}k^+(\tau,h)-\sum_{1\le j<n}k^-(\tau,j)
 +\sum_{1\le j<n-s}k^-(\tau,j)\\
&=\sum_{s<h<n}k^+(\tau,h)-\sum_{n-1-s<j<n}k^-(\tau,j).
\end{aligned}
```

This is the staircase row weight because the vacuum term is $`\gamma_\tau-r_-=0`$ and the reverse rank is $`n-1-s`$ (lowest-$`K`$-type formula for the all-positive compact parameter [↗](grh_lowest_k_type_eq.md), [Coordinate formula for the diagram weight](grh_diagram_weight_apply.md), [Mixed weight of an auxiliary pair](../definitions/grh_aux_pair_kappa.md), and [Definition A.410](../definitions/grh_aux_pair_det_exp.md)). The staircase theorem applies with $`l'=l_V(\tau)`$, $`l=l_W(\tau)`$, and weights $`\gamma_\tau,-\gamma'_\tau`$. The rank labels and height bounds checked above give its hypotheses. It makes $`P_\tau`$ nonzero and harmonic on both sides, highest for the required row weight, and killed by the compact column raising operators. In particular, opposite-sign minors use disjoint row sets because their heights sum to less than $`n`$, so every mixed column derivative involving opposite signs in a common row vanishes ([Staircase products of minors are joint harmonic highest-weight vectors](grh_staircase_harmonic_highest.md)).

Fix a column $`c`$ at the same place $`\tau`$. Write $`L(c)=l_W(\tau,c)`$, $`d=r_-`$, $`\eta=\varepsilon_O(c)`$, and let $`q`$ be the order label of $`c`$ within its sign. The centred row and column parameters are

```math
X_a=l_V(\tau,a)-2d+r,\qquad Y_c=-L(c)+2\gamma'_\tau-n.
```

Because $`r<n`$, the matching alternative $`|Y_c|<r-n`$ is impossible. Each column therefore has a matched row $`a(c)`$ with $`X_{a(c)}=-Y_c`$ and $`\eta X_{a(c)}>n-r`$. The matching is one-to-one on the matched indices by injectivity of both parameters. All unmatched rows satisfy $`|X_a|<n-r`$. Thus the positive columns match the first $`r_+`$ rows in decreasing $`X_a`$ order, and the negative columns match the last $`d`$ rows in that order. The equality $`X_{a(c)}=L(c)-2\gamma'_\tau+n`$ preserves the order of $`L(c)`$. Therefore the decreasing row rank $`s=\iota(a(c))`$ is $`q`$ for $`\eta=1`$ and $`n-1-q`$ for $`\eta=-1`$. Also every positive column has larger $`L`$ than every negative column. These claims use the matching alternatives in [Lemma A.465](grh_fits_params_aux_pair.md) and the centred and matched-pair formulas in [Correspondence of doubled Harish-Chandra parameters at every infinite place](../definitions/grh_params_correspond.md).

Put $`A_\eta(q)=\sum_{q<h<n}k^\eta(\tau,h)`$. At the matched row, the rank for sign $`\eta`$ is $`q`$ and the opposite-sign rank is $`n-1-q\ge n-r_\eta>r_{-\eta}`$. The height bound makes the opposite-sign sum in the row weight zero. The row weight identity above, the parameter formula for $`H_\tau`$, and matching give

```math
\eta A_\eta(q)
=\frac{l_V(\tau,a(c))-n+1+2s}{2}
=\frac{L(c)-r+2d-2\gamma'_\tau+1+2s}{2}.
```

Substituting in the staircase theorem's column weight formula gives

```math
\begin{aligned}
W_{\rm col}(c)
&=-\gamma'_\tau+n\mathbf 1_{\{\eta=-1\}}-\eta A_\eta(q)\\
&=-\frac{L(c)}2+\frac{r-1}2-d-s+n\mathbf 1_{\{\eta=-1\}}\\
&=\begin{cases}
-\frac{L(c)}2+\frac{r-1}2-d-q,& \eta=1,\\
-\frac{L(c)}2+\frac{r-1}2-d+1+q,& \eta=-1.
\end{cases}
\end{aligned}
```

See [Staircase products of minors are joint harmonic highest-weight vectors](grh_staircase_harmonic_highest.md) and [Staircase weight](../definitions/grh_staircase_weight.md).

For the parameter $`-L`$, let $`D_{\rm all}(c)`$ and $`D_{\rm same}(c)`$ be the counts of strictly smaller entries minus strictly larger entries over all columns and over columns of sign $`\eta`$, respectively. Every positive column lies below every negative column in $`-L`$. On a positive column, $`q`$ is its increasing rank within the positive block, so $`(D_{\rm all},D_{\rm same})=(2q-r+1,2q-r_++1)`$. On a negative column, $`q`$ is its decreasing rank within the negative block, so $`(D_{\rm all},D_{\rm same})=(r-1-2q,d-1-2q)`$. The lowest $`K`$-type entry is

```math
\Lambda(-L)_c=\left\lfloor\frac{-L(c)+D_{\rm all}(c)}2\right\rfloor-D_{\rm same}(c).
```

Fitting gives $`-L(c)+r-1`$ even, and both formulas for $`D_{\rm all}(c)`$ are congruent to $`r-1`$ modulo two. Hence the floor leaves the quotient unchanged. Substitution gives the displayed value of $`W_{\rm col}(c)`$ in each case, using $`r_+=r-d`$. An empty sign block contributes no columns. This proves the column highest-weight condition at the required lowest $`K`$-type. Together with matching, nonvanishing, the row highest-weight condition, and harmonicity on both sides, it gives joint harmonicity of $`P_\tau`$ for $`(l_V(\tau),-l_W(\tau))`$. See [Definition A.573](../definitions/grh_two_rho.md), [Definition A.579](../definitions/grh_lowest_k_type.md), and [Joint harmonicity for a Fock dual pair](../definitions/grh_is_joint_harmonic.md).

Apply the archimedean edge theorem [Local joint harmonics give an edge for the archimedean Weil representation](grh_is_edge_of_is_joint_harmonic.md). Let $`S,T`$ have nonempty finite index sets, source and target signs $`s,t`$, and doubled parameters $`l,l'`$. Work over a CM field with its chosen CM type and Weil datum. Suppose that for each infinite place $`\tau`$, a polynomial $`Q_\tau`$ in the target-by-source matrix variables is joint harmonic for $`\mathrm{std}(t,s,\gamma_\tau,-\gamma'_\tau)`$ with ordered parameters $`(l'_\tau,-l_\tau)`$. Let $`\Psi`$ be the polynomial Fock vector of the product of the $`Q_\tau`$ in disjoint place blocks. The theorem supplies a forward half edge for the real pair Weil action $`\Omega`$ of weights $`(\gamma,\gamma')`$, from $`e^{\mathrm{type}}(l,s)`$ to $`e^{\mathrm{type}}(l',t)`$. The source type kernel is therefore a cusp kernel of order zero. Let $`H`$ be a framed Hermitian space with the target-by-source indices and signs $`t(a)s(c)`$. If a theta kernel on $`\mathcal S(H)`$ intertwines $`\Omega`$ on all integrated vectors, then for any source form of the source type and any adelic test vector $`g`$, the theta lift with datum $`I_H(\Psi)g`$ is a form of the target type whenever it is right invariant under an open subgroup of the target finite group. In the definition [Half-edge condition for theta lifts](../definitions/grh_is_half_edge.md), this conclusion is obtained by taking the polynomial test vector to be $`\Psi`$ and taking the form-membership part of the resulting implication. See also the definition [Edge condition for a Fock vector and two kernels](../definitions/grh_is_edge_2.md).

Here $`S=W`$ and $`T=V`$ have nonempty index sets $`R`$ and $`N`$ and signs $`s=\varepsilon_O`$ and $`t=\mathbf1`$. Their frames give the prescribed sign forms at infinity and the identity at finite places. The Hom space $`H`$ has the frame and signs of the pair kernel, with the sign at $`(a,c)`$ equal to $`\varepsilon_O(c)`$ ([Definition A.443](../definitions/grh_aux_pair.md), [Definition A.121](../definitions/grh_std_space_2.md), [Definition A.120](../definitions/grh_space_2.md), and [Theta kernel of the auxiliary pair with the standard definite space](../definitions/grh_pair_theta_kernel.md)). Take $`l=l_W`$, $`l'=l_V`$, and $`Q_\tau=P_\tau`$. The computation above gives all the joint-harmonic conditions and identifies $`\Psi`$ with $`\Phi`$ by the polynomial-vector formula ([Definition A.237](../definitions/grh_poly_vector.md) and [The adelic Fock datum of an auxiliary pair](../definitions/grh_fock_datum.md)). The source and target kernels are exactly $`e_W`$ and $`e_V`$, products of the kernels at the half-parameters $`l_W(\tau)/2`$ and $`l_V(\tau)/2`$ with their respective signs ([Definition A.152](../definitions/grh_type_kernel.md) and [Discrete-series kernel for a sign unitary group](../definitions/grh_ds_kernel.md)).

At $`(x,x')`$ the real pair acts on each coordinate block by the Fock operator for $`Z_\tau\mapsto x'_\tau Z_\tau x_\tau^{-1}`$, multiplied by the determinant twist $`\prod_\tau(\det x'_\tau)^{\gamma_\tau}(\det x_\tau)^{-\gamma'_\tau}`$ ([Definition A.255](../definitions/grh_real_pair_weil.md)). The pair kernel $`\mathcal K_O`$ belongs to $`\mathcal K^{W,V}(\mathcal S(H))`$. Its action is $`\omega_{a_O,b_O}`$, with twist $`a_O(\det h')b_O(\det h)^{-1}`$ at adelic group elements $`(h,h')`$. On real elements the weights computed above give exactly the stated real determinant twist, since the finite components of the determinants are identities. Thus the integrated Weil intertwining theorem with these characters and weights gives

```math
\omega_{\mathcal K_O}((x,1),(x',1)) I_H(v)g
=I_H(\Omega(x,x')v)g
```

for every real $`x,x'`$, every Fock vector $`v`$, and every $`g\in\mathcal S(H)`$ ([Theta kernel for two pointed Hermitian spaces](../definitions/grh_theta_kernel.md), [Theta kernel of the auxiliary pair with the standard definite space](../definitions/grh_pair_theta_kernel.md), and [archimedean action of the adelic Weil representation on integrated vectors](grh_pair_weil_integrated.md)).

Since $`\Upsilon_O`$ belongs to the finite part, there is an open subgroup $`K'`$ of the target finite group for which $`\omega_{\mathcal K_O}(1,(1,k'))\Upsilon_O=\Upsilon_O`$ for every $`k'\in K'`$. The integrated Weil factorization at identity real elements gives

```math
\omega_{\mathcal K_O}(1,(1,k'))f
=I_H(\Phi)\bigl(\omega_{\mathcal K_O}(1,(1,k'))\Upsilon_O\bigr)
=f.
```

Fix any $`u\in\mathcal A(W,e_W)`$ and set $`F_u=\Theta_{\mathcal K_O}(f,u)`$. Right-translation equivariance gives, for every target adelic element $`h`$ and every $`k'\in K'`$,

```math
F_u(h(1,k'))=\Theta_{\mathcal K_O}\bigl(\omega_{\mathcal K_O}(1,(1,k'))f,u\bigr)(h)=F_u(h).
```

This verifies the finite-level hypothesis of the forward half edge with $`g=\Upsilon_O`$. The half edge therefore gives $`F_u\in\mathcal A(V,e_V)`$. See [Auxiliary finite datum on the Hermitian space of homomorphisms](../definitions/grh_aux_datum.md), [Open-subgroup invariance of finite-part vectors in the dual-pair Weil representation](grh_exists_level_pair_weil.md), [Archimedean and finite factorization of the integrated Weil action for a unitary dual pair](grh_pair_weil_integrated_all.md), and [Right translation of the theta lift](grh_lift_mul_right.md).

For rapid decay, use the reproducing-kernel estimate [Uniform decay in height for forms of fixed cusp-kernel type and level](grh_exists_norm_mul_height_pow_le.md). If $`e`$ is a cusp kernel of order $`B`$ on the archimedean group of a framed Hermitian space $`S`$, then for every open finite subgroup $`K`$ and every $`A\in\mathbb N`$ there is $`C_{e,K,A}`$ such that every level-$`K`$ form $`U`$ of type $`e`$ bounded by $`M`$ satisfies

```math
|U(g)|\mathrm{ht}_S(g)^A\le M C_{e,K,A}\qquad(g\in G_S).
```

In this result $`A`$ is arbitrary for each fixed cusp-kernel order $`B`$. Apply it with $`S=W`$, $`e=e_W`$, and $`B=0`$ from the forward half edge. The definition of $`u\in\mathcal A(W,e_W)`$ supplies an open finite level $`K_u`$ and a bound $`M_u`$. Consequently for every $`A`$ the inequality holds for $`u`$, with $`C=M_u C_{e_W,K_u,A}`$. Together with its continuity, rational left invariance and finite level, this proves $`u\in\mathcal A^{\mathrm{rd}}(W)`$. See [Definition A.151](../definitions/grh_is_cusp_kernel.md), Bounded automorphic form of type $`e`$ [↗](../definitions/grh_space_is_form.md), [Height from the First Minimum Capped at One](../definitions/grh_space_height.md), and [Subrepresentation of rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md).

Since $`u`$ was arbitrary, these two conclusions give the forward arrow for $`f`$ from $`e_W`$ to $`e_V`$ for $`\mathcal K_O`$ ([Arrow Condition for a Theta-Lift Datum](../definitions/grh_is_arrow.md)).

Set $`L(y)=\Theta^{\mathrm{form}}(\mathcal K_O,e_W,e_V,f)(y)`$. The doubled Harish–Chandra parameter property of $`l_V`$ supplies the algebraic-form correspondence. The adjointness identity, fitting and the nonemptiness of $`R`$ now give $`\underline z=\phi_{L(y)}`$ as algebraic forms, with the normalization of that correspondence ([Harish–Chandra parameter of an auxiliary pair on V](grh_is_hc_param_param_v.md) and [The Petersson adjoint of the auxiliary theta map is the algebraic theta lift](grh_adjoint_theta_eq_form_lift.md)).

Apply spherical Hecke transfer to $`L(y)`$. The rank, splitting, character, projection, arrow and source eigenvalue conditions were checked above. For the idèle $`\xi_w`$ given by the chosen [uniformizer](../definitions/grh_uniformizer_2.md) at $`w`$ and $`1`$ elsewhere, the normalized values in that theorem are

```math
(\sqrt{q_w})^r a_O(\xi_w/\bar\xi_w)\upsilon(\xi_w)^{-r}=a_w,\qquad
(\sqrt{q_w})^n b_O(\xi_w/\bar\xi_w)\upsilon(\xi_w)^{-n}=b_w,
```

by the twisted base-change and Frobenius definitions and the chosen [uniformizer](../definitions/grh_uniformizer_2.md) convention ([Definition A.295](../definitions/grh_frob_value.md)). Thus $`L(y)`$ is spherical at $`w`$ with eigenvalue function

```math
T\longmapsto
\left(\prod_{\ell=0}^{k-1}(1-q_w^\ell a_wT)\right)
P_w\!\left(\frac{q_w^k a_w}{b_w}T\right)
=F_w(T).
```

Here $`b_w\ne0`$ since $`q_w>0`$ and the character values have modulus one ([Definition A.295](../definitions/grh_frob_value.md) and [Spherical Hecke eigenvalue transfer under the theta lift](grh_is_spherical_with_form_lift.md)). The algebraic-form correspondence carries sphericity and this eigenvalue to the right regular action on the underlying function of $`\phi_{L(y)}`$, which is $`z_0`$ by the adjoint identification. This works for every permitted $`w`$ and includes zero forms, giving $`\mathrm{Lifts}_O(z,(w,i)\mapsto p(w,i))`$ ([Sphericity and Hecke eigenvalues under the algebraic-form correspondence](grh_is_spherical_with_to_alg_form_iff.md) and [Definition A.419](../definitions/grh_aux_pair_lifts.md)).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L137-L143)

```lean
lemma Data.lifts_auxLift {p y} (hy : y ∈ D.eigenPart _ p) : (D.auxPair ϑ j).Lifts (D.auxLift ϑ j y)
  (p ⟨·, ·⟩) := fun w hw hS ↦ adjoint_theta_eq_formLift _ (D.fitsParams_auxPair ϑ j)
  (D.inner_auxLift ϑ y) ▸ (isSphericalWith_toAlgForm_iff ..).2 (isSphericalWith_formLift (by
    simp [AuxPair.rankDiff]) (HasWeight.charUnramifiedAt rfl rfl) (by grind
  [HasWeight.charUnramifiedAt, tame_eq_one]) hw (by simp_all [auxDatum, projOn_name_vacElem,
  places_levelModulus]) ((D.fitsParams_auxPair ϑ j).isEdge.isArrow _ _ (auxDatum _).2).1
  (D.isSphericalWith_of_mem_eigenPart _ hy ⟨hw, by simp_all [auxPair, levelPlaces]⟩))
```
