---
type: lemma
title: "Realization of the auxiliary theta lift in the space of principal-level forms"
status: draft
source:
  kind: note
depends_on: [grh_fits_params_aux_pair, grh_theta_eq_smul_star_lift_swap, grh_is_form_of_alg_form, grh_is_hc_param_param_v, grh_theta_mul_eq_theta_form_action, grh_mem_level_of, grh_to_poly_weyl_eval, grh_lowest_k_type_eq, grh_diagram_weight_apply, grh_staircase_harmonic_highest, grh_gap_exists_is_joint_harmonic, grh_gap_unique, grh_is_edge_of_is_joint_harmonic, grh_gap_mem_rapid_functions, grh_pair_weil_integrated_all, grh_exists_level_pair_weil, grh_pair_weil_integrated_fin, grh_lift_mul_right, grh_adelic_cutoff_finite_volume_level, grh_card_row_index, grh_card_v, grh_ds_coeff_neg, grh_exchange_theorem, grh_finite_level_space, grh_fixes_left_lift, grh_gap_inst_weil_data_e, grh_gap_integrable_norm_pow_smul_ds_kernel, grh_gap_integrated_rep_fix, grh_is_cusp_kernel_type_kernel, grh_is_std_tableau_set_epsilon, grh_mem_rapid_functions, grh_oscillator_pair_det_twist, grh_real_weil_pi_tensor, grh_space_mem_level_space_form_rep_iff, grh_theta_kernel_exists_clm_lift, grh_mem_ud4]
uses_definitions: [grh_principal_forms, grh_space_w, grh_lift_index, grh_aux_pair, grh_aux_pair_theta, grh_aux_datum, grh_data_tame_char, grh_row_index, grh_form_v, grh_aux_pair_det_exp, grh_aux_level_char, grh_data_chosen, grh_type_kernel, grh_param_w, grh_signs_w, grh_param_v, grh_of_alg_form, grh_is_hc_param_2, grh_highest_vector, grh_fits_params, grh_basis_number, grh_is_edge_2, grh_poly_vector, grh_harmonic_poly, grh_pair_theta_kernel, grh_integrated, grh_fock_datum, grh_is_arrow, grh_space_lift, grh_weyl_index, grh_std_level_index, grh_aux_pair_level_group, grh_data_level_places, grh_form_action, grh_mixed_cartan_embedding, grh_is_joint_harmonic, grh_is_half_edge, grh_aut_char, grh_aux_pair_2, grh_chosen_level, grh_data_2, grh_data_e, grh_data_phi, grh_ds_coeff, grh_ds_kernel, grh_fock_dual_pair_std, grh_formal_degree, grh_haar_u, grh_is_std_tableau_set, grh_letter_poly, grh_lowest_k_type, grh_nabla_basis, grh_oscillator_pair, grh_params_correspond, grh_pi_tensor_2, grh_real_conv, grh_real_pair_weil, grh_schur_2, grh_schur_det_exp, grh_space_form, grh_space_gamma, grh_space_hom, grh_space_quot_measure, grh_splitting_char, grh_staircase_weight, grh_std_space_2, grh_theta_kernel, grh_to_poly, grh_upsilon_u1, grh_weyl_eval, grh_weyl_gram, grh_weyl_kernel, grh_two_rho]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_theta_to_principalForms"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "216-222"
  statement_hash: "25960a3241fa"
  proof_hash: "031f798ca769"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be an admissible datum for $`P`$, let $`\vartheta`$ be a bundled tame character in $`\mathrm{Tame}(D)`$, and let $`j\in\mathbb N`$. Put $`E=E_D`$ and $`O=O_D(\vartheta,j)`$. Write $`W_j=W^{(D)}(j)`$ and let $`V_j`$ be the standard definite space of the pair $`O`$, with basis indexed by $`I_{Y_0}\sqcup\{0,\dots,t_{\mathrm{aux},D}-1\}`$, where $`t_{\mathrm{aux},D}=5r_D`$, with $`I_{Y_0}`$ the row index set and $`r_D`$ the row rank of $`D`$.

Let $`A_j=\mathcal F_V(O)`$ be the complex vector space of algebraic forms on $`V_j`$ of weight $`(\kappa_O,e_O)`$ on which the auxiliary level group acts by right translation through the pullback of $`\bar\chi_O`$, where $`\kappa_O`$ is the mixed weight of $`O`$. The auxiliary level group is the subgroup of the standard finite adelic lattice stabilizer whose reductions at the chosen places fix the basis vectors indexed by $`u_O`$ and whose reductions at the twist places preserve the span of the remaining basis vectors. Write $`\theta_j=\theta_O`$ for the complex-linear auxiliary theta map from $`A_j`$ to complex-valued functions on the adelic unitary group of $`W_j`$.

Let $`K_g`$ be the subgroup of the standard finite adelic lattice stabilizer for $`W_j`$ with identity reduction at every place in the family $`\mathop{w_D^{\mathrm{ch}}}`$ above the two primes $`g_0,g_1`$. Let $`B_j=\mathcal F_D(W_j)`$. Its elements are the bounded automorphic forms of type $`e_W=e^{\mathrm{type}}(l_W,\varepsilon_{\bullet}(j))`$ on $`W_j`$ that are fixed by right translation by $`K_g`$. The type condition requires that right convolution by $`e_W`$ fix the form whenever $`e_W`$ is integrable.

There exists a complex-linear map $`L:A_j\to B_j`$ such that if $`1\le j\le m_D`$, then for every $`\Xi\in A_j`$ the underlying function of $`L(\Xi)`$ is $`\theta_j(\Xi)`$.

## Proof

Fix $`P,D,\vartheta,j`$. If $`j\notin J_{\mathrm{lift}}=[1,m_D]\cap\mathbb N`$, take the zero
map from $`A_j`$ to $`B_j`$. Otherwise use the cyclotomic Weil datum on $`E=E_D`$. Write $`I_W=I_{Y_0}`$,
$`I_V=I_W\sqcup\{0,\ldots,t_{\mathrm{aux},D}-1\}`$, $`N_V=|I_V|`$, and $`\Phi`$ for the set of infinite places of
$`E`$. We have $`|I_W|=r_D=3^{f+1}>0`$ and $`N_V=r_D+5r_D>r_D`$. Let $`\epsilon=\varepsilon_O`$ and $`r_\eta=|\{c\in
I_W:\epsilon(c)=\eta\}|`$ for $`\eta\in\{1,-1\}`$. The fitting lemma applies because $`j`$ is a lift index (see
[Definition A.309](../definitions/grh_lift_index.md), [Definition A.351](../definitions/grh_data_e.md),
[Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md),
[Lemma A.312](grh_card_row_index.md), [Cardinality of the disjoint union of
row and auxiliary indices](grh_card_v.md), [Infinite places of the field attached to
admissible data](../definitions/grh_data_phi.md), [Definition A.373](../definitions/grh_data_2.md), Definition 2.11 of the paper, and
[Lemma A.465](grh_fits_params_aux_pair.md)).

Put $`e_V=e^{\mathrm{type}}(l_V,\mathbf 1)`$. For $`\Xi\in A_j`$, forget its level and character and let $`F_\Xi`$
be the highest-vector coefficient of the resulting algebraic form on the standard definite $`V_j`$. Since
$`l_V`$ is the doubled Harish–Chandra parameter for $`(\kappa_O,e_O)`$, the algebraic-form realization gives
$`F_\Xi\in\mathcal A(V_j,e_V)`$. Pointwise conjugation preserves continuity, rational left invariance, an open
right stabilizer, and boundedness. Conjugating the right convolution identity when the kernel is integrable
gives $`\overline{F_\Xi}\in\mathcal A(V_j,\overline{e_V})`$. The same conjugation argument applies on $`W_j`$
(see [Definition A.411](../definitions/grh_form_v.md), [Harish–Chandra
parameter of an auxiliary pair on V](grh_is_hc_param_param_v.md), [The adelic form of prescribed
type attached to an algebraic form](grh_is_form_of_alg_form.md), and [Complex vector space of adelic
automorphic forms of type $`e`$](../definitions/grh_space_form.md)).

Let $`\xi^+=v^+(\kappa_O,l_V)`$, and let $`\alpha:I_V\to\{0,\ldots,N_V-1\}`$ be the fixed enumeration used in
$`l_V`$. For $`p=\alpha(i)`$,

```math
l_V(\tau,i)=2\left(e_O(\tau)+\sum_{p<h<N_V}\kappa_O(\tau,h)\right)+N_V-1-2p.
```

The value at $`p`$ minus the value at $`p'>p`$ is $`2\sum_{p<h\le p'}\kappa_O(\tau,h)+2(p'-p)>0`$. Thus the
decreasing ranks of $`l_V(\tau,\cdot)`$ and $`-l_V(\tau,\cdot)`$ are $`d_+(i)=\alpha(i)`$ and
$`d_-(i)=N_V-1-\alpha(i)`$. Set $`Y^\eta_{(\tau,i),m}=\mathbf 1_{\{d_\eta(i)=m\}}`$ for $`\eta\in\{+,-\}`$. Write
$`b_\kappa`$ for $`b^{I_V,\kappa}`$, so $`\xi^+=b_{\kappa_O}(Y^+)`$ (see [Doubled
Harish–Chandra parameter on $`V`$](../definitions/grh_param_v.md), [Definition A.130](../definitions/grh_highest_vector.md), and
[Evaluation of Weyl basis minor products](../definitions/grh_weyl_eval.md)).

Take the matrix $`M`$ used in $`P_O^{\mathrm{harm}}`$. The harmonic polynomial definition uses the chosen mixed
Cartan embedding for $`I_V,k_O^+,k_O^-`$ and mixed weight $`\kappa_O`$. Let $`\beta:I_V\to\{0,\ldots,N_V-1\}`$ be
the enumeration of its top-vector axiom. Let $`Z^+`$ and $`Z^-`$ be the indicator arrays for $`\beta`$ and
$`N_V-1-\beta`$, respectively. The axiom over $`\mathbb C`$ says

```math
M_{\mathbb C}b_{\kappa_O}(Z^+)=b_{k_O^+}(Z^+)\otimes b_{k_O^-}(Z^-).
```

At every place let $`g_\tau`$ be the permutation matrix with $`(g_\tau u)_{i,m}=u_{\beta^{-1}(\alpha(i)),m}`$
for a local array $`u`$. Then $`gZ^+=Y^+`$, $`gZ^-=Y^-`$, and $`(g_\tau^{-1})^{\mathsf T}=g_\tau`$. For each of the
three shapes the Schur determinant exponent is zero, since the row sets agree. In each block the permutation
sends every tableau minor product to the minor product of the filling with its row labels permuted. The
standard tableau spanning property puts each such product in the range of the coordinate map's linear
combination, and the same holds for products across blocks. Thus the Schur coordinate selection reconstructs
the substituted basis polynomials. Evaluating their identities at an array $`u`$ gives
$`S_\kappa(g)b_\kappa(u)=b_\kappa(gu)`$. The mixed Cartan intertwining identity applied to $`b_{\kappa_O}(Z^+)`$
now gives

```math
D(g)M_{\mathbb C}\xi^+=b_{k_O^+}(Y^+)\otimes b_{k_O^-}(Y^-),
\qquad D(g)=\prod_{\tau\in\Phi}(\det g_\tau)^{e_O(\tau)}.
```

Here the determinant exponent is $`e_O(\tau)=-\sum_{1\le h<N_V}k_O^-(\tau,h)`$. Put $`s_\tau=(\det
g_\tau)^{-e_O(\tau)}`$ and $`s=\prod_\tau s_\tau=D(g)^{-1}`$. Every $`s_\tau`$ is nonzero, including $`s_\tau=1`$
when the two enumerations agree (see [Definition A.412](../definitions/grh_harmonic_poly.md),
[Integral mixed Cartan embedding of Weyl lattices](../definitions/grh_mixed_cartan_embedding.md),
[Schur matrix of a family of rectangular matrices](../definitions/grh_schur_2.md),
[Schur determinant exponent at a place](../definitions/grh_schur_det_exp.md), and
[Standard tableau sets](../definitions/grh_is_std_tableau_set.md)).

Write $`\mathrm{poly}_\kappa=\mathrm{poly}(I_V,\kappa)`$ and let $`S_\eta`$ substitute each
$`u_{(\tau,i),m}`$ by $`\sum_{\epsilon(c)=\eta,\ \mathrm{ord}_{O,\mathrm{src}}(c)=m}X_{(\tau,(i,c))}`$. In
the defining sum for $`P_O^{\mathrm{harm}}`$, the coefficient at $`(a,b)`$ is $`s`$ times the product of the two
Weyl coordinates by the identity for $`M_{\mathbb C}\xi^+`$. Expanding the product of the resulting two linear
combinations gives

```math
P_O^{\mathrm{harm}}(\xi^+)=
s\prod_{\eta\in\{1,-1\}} S_\eta\!\left(\mathrm{poly}_{k^\eta_O}\bigl(b^{I_V,k^\eta_O}(Y^\eta)\bigr)\right).
```

See [Definition A.412](../definitions/grh_harmonic_poly.md) and [Letter
substitution map for Weyl coordinates](../definitions/grh_letter_poly.md).

To compute each Gram polynomial, fix $`\kappa=k^\eta_O`$, take independent arrays of indeterminates $`y,u`$
indexed by $`(\Phi\times I_V)\times\mathbb N`$, and set $`A=\mathbb Z[y]`$. Write $`b_i(y)`$ and $`b_i(u)`$ for the
blockwise products of chosen tableau minors. At block $`\tau`$ and height $`h<N_V`$, Cauchy–Binet gives

```math
\det\bigl((y_\tau^{\mathsf T}u_\tau)_{p,q}\bigr)_{0\le p,q<h}
=\sum_{\substack{J\subset I_V\\ |J|=h}}
\det(y_{\tau,J,[0,h)})\,\det(u_{\tau,J,[0,h)}).
```

Use the same order of $`J`$ in the two determinants. At $`h=0`$ the formula has one term equal to $`1`$. Multiply
these expansions over all blocks and all copies of each height. Each term is one product of filling minors
in $`y`$ times one in $`u`$, with the prescribed multiplicities in both arrays. The chosen standard set in each
block spans the minor products of all fillings over $`\mathbb Z`$. Expanding both factors block by block thus
writes the universal kernel $`K=f^+_\kappa(y^{\mathsf T}u)`$ as

```math
K=\sum_{i,j}c_{ij}\,b_j(y)b_i(u),\qquad c_{ij}\in\mathbb Z.
```

The products $`b_i(u)`$ are linearly independent over $`A`$. Indeed, in any relation group the terms by the
tableau in one block and apply independence over the coefficient ring of polynomials in all the other
blocks. This makes each coefficient zero, and induction on the remaining blocks gives independence of the
product family. The empty family of blocks has the single product $`1`$. Thus the $`A`$-coordinate selection of
$`K`$ returns the coefficients $`\sum_j c_{ij}b_j(y)`$. Each of these coefficients lies in the range of the
$`\mathbb Z`$-linear combination map in the $`y`$ variables, so its selected coordinates reconstruct it. The
Gram definition identifies these coordinates as $`(G_{ij})_j`$. Consequently,

```math
K=\sum_{i,j}G_{ij}\,b_j(y)b_i(u).
```

Evaluate $`y`$ at $`Y^\eta`$ and extend coefficients to $`\mathbb C`$. Determinants and products commute with this
evaluation, and $`b_j(Y^\eta)`$ is exactly the $`j`$-th Weyl coordinate. The resulting identity is
$`\mathrm{poly}_{k^\eta_O}(b^{I_V,k^\eta_O}(Y^\eta))=f^+_{k^\eta_O}((Y^\eta)^{\mathsf T}u)`$ (see
[Weyl kernel polynomial](../definitions/grh_weyl_kernel.md),
[The chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md),
[Standard tableau sets](../definitions/grh_is_std_tableau_set.md),
[Blockwise product of tableau minors](../definitions/grh_nabla_basis.md), the linear combination map in
[Definition A.34](../definitions/grh_to_poly.md), [Weyl Gram matrix of the
minor-product kernel](../definitions/grh_weyl_gram.md), [Evaluation of Weyl basis minor products](../definitions/grh_weyl_eval.md), and
[Definition A.34](../definitions/grh_to_poly.md)).

In block $`\tau`$ the $`(q,m)`$ entry of $`(Y^\eta_\tau)^{\mathsf T}u_\tau`$ is $`u_{(\tau,d_\eta^{-1}(q)),m}`$.
Fitting makes $`\mathrm{ord}_{O,\mathrm{src}}(c)`$ the decreasing rank of $`\eta l_W(\tau,c)`$ among
columns of sign $`\eta`$ and makes $`-l_W(\tau,\cdot)`$ injective. For each $`m<r_\eta`$ let $`c_{\eta,m}`$ be the
unique column of sign $`\eta`$ of rank $`m`$ at this place. Every occurring height $`h`$ is at most $`r_\eta`$, so
every column $`m<h`$ in that minor substitutes to a single variable. It follows that
$`P_O^{\mathrm{harm}}(\xi^+)=s\prod_{\tau\in\Phi}S_\tau`$ in separate blocks of variables, where

```math
S_\tau=
\prod_{\eta\in\{1,-1\}}
\prod_{\substack{0\le h<N_V\\ k^\eta_O(\tau,h)>0}}
\det\!\left(X_{(\tau,(d_\eta^{-1}(q),c_{\eta,m}))}\right)_{0\le q,m<h}^{\,k^\eta_O(\tau,h)}.
```

See [Lemma A.465](grh_fits_params_aux_pair.md) and [Letter
substitution map for Weyl coordinates](../definitions/grh_letter_poly.md).

For fixed $`\tau`$, set $`\gamma=r_-`$ and $`\gamma'=\lfloor N_V/2\rfloor+\mathrm{wt}_O(\tau)`$. The
matching conditions from fitting are those for $`T^{\mathrm{std}}_{\gamma,-\gamma'}`$ and the parameters
$`l_V(\tau,\cdot),-l_W(\tau,\cdot)`$. In particular the shifts in the standard pair are $`\gamma`$ and
$`N_V-\gamma'`$. The row and signwise column rankings are bijections, and two occurring heights of opposite
signs sum to at most $`r_D<N_V`$. The row vacuum term in the staircase formula is $`\gamma-r_-=0`$. For row rank
$`q=d_+(i)`$ its weight is

```math
\sum_{q<h<N_V} k^+_O(\tau,h)-\sum_{N_V-1-q<h<N_V} k^-_O(\tau,h)
=e_O(\tau)+\sum_{q<h<N_V}\kappa_O(\tau,h).
```

The equality follows by reversing the index in the negative part of the mixed weight and subtracting the
full negative sum in $`e_O(\tau)`$. By the compact lowest-$`K`$-type formula the right side is the row lowest
$`K`$-type at $`i`$. The staircase lemma thus shows that $`S_\tau`$ is nonzero, satisfies both harmonicity
equations, has this row highest weight, and satisfies the compact column raising equations for
$`-l_W(\tau,\cdot)`$ (see [Lemma A.465](grh_fits_params_aux_pair.md),
[Definition A.584](../definitions/grh_fock_dual_pair_std.md), [Doubled
Harish–Chandra parameter on $`V`$](../definitions/grh_param_v.md), [Lowest $`K`$-type of a doubled
Harish–Chandra parameter with all signs $`+1`$](grh_lowest_k_type_eq.md), and [Staircase
products of minors are joint harmonic highest-weight vectors](grh_staircase_harmonic_highest.md)).

To identify the column weight, fix $`\tau`$ and put $`N=N_V`$, $`r=r_D`$, $`L(c)=-l_W(\tau,c)`$, and
$`o(c)=\mathrm{ord}_{O,\mathrm{src}}(c)`$. Let $`X(i)=l_V(\tau,i)-2\gamma+r`$ and $`Y(c)=L(c)+2\gamma'-N`$
be the centered parameters. Every column has a matched row since $`r-N<0`$, and injectivity of both parameters
makes the partners unique. Positive columns match exactly the rows with $`X(i)>N-r`$, and negative columns
exactly the rows with $`X(i)<-(N-r)`$. Indeed, a row satisfying either strict inequality cannot be unmatched,
and the matching sign is the sign of $`X(i)`$. For a matched pair, $`X(i)=-Y(c)`$, so increasing $`l_W(\tau,c)`$
increases $`X(i)`$ and hence $`l_V(\tau,i)`$. It follows that the decreasing row rank $`p=d_+(i)`$ of the partner
is $`o(c)`$ for a positive column and $`N-1-o(c)`$ for a negative column. Positive columns have smaller $`L`$ than
all negative columns, since $`Y(c)<-(N-r)`$ on positive columns and $`Y(c)>N-r`$ on negative ones (see
[Lemma A.465](grh_fits_params_aux_pair.md) and
[Correspondence of doubled Harish–Chandra parameters at every
infinite place](../definitions/grh_params_correspond.md)).

Write $`g(c)`$ for the decreasing rank of $`L(c)`$ among all columns and $`b(c)`$ for its decreasing rank within
its sign. The order just established gives

```math
(g(c),b(c))=
\begin{cases}
(r-1-o(c),\,r_+-1-o(c)),&\epsilon(c)=1,\\
(o(c),\,o(c)),&\epsilon(c)=-1 .
\end{cases}
```

The full and same-sign root counts in the lowest-$`K`$-type definition are $`r-1-2g(c)`$ and
$`r_{\epsilon(c)}-1-2b(c)`$ (see [Definition A.573](../definitions/grh_two_rho.md)). The gap condition gives
$`L(c)+r-1`$ even, so that

```math
\Lambda_{\mathrm{col}}(c)
=\frac{L(c)+r-1-2g(c)}2-\bigl(r_{\epsilon(c)}-1-2b(c)\bigr).
```

For the row $`i`$ matched to $`c`$, write $`\lambda(i)`$ for the row lowest $`K`$-type computed above. Then
$`l_V(\tau,i)=2\lambda(i)+N-1-2p`$. From $`X(i)+Y(c)=0`$ we obtain

```math
L(c)=2\bigl(\gamma-\gamma'-\lambda(i)+p\bigr)+1-r.
```

Inserting both rank formulas and $`\gamma=r_-`$ therefore gives

```math
\Lambda_{\mathrm{col}}(c)=
\begin{cases}
-\gamma'-\lambda(i),&\epsilon(c)=1,\\
N-\gamma'-\lambda(i),&\epsilon(c)=-1 .
\end{cases}
```

For a positive column, $`p=o(c)\le r_+-1`$, so $`N-1-p\ge N-r_+>r_-`$ and the negative tail in $`\lambda(i)`$
vanishes. For a negative column, $`p=N-1-o(c)\ge N-r_->r_+`$ and the positive tail vanishes. Thus in both
cases

```math
\lambda(i)=\epsilon(c)\sum_{o(c)<h<N}k_O^{\epsilon(c)}(\tau,h).
```

Consequently $`\Lambda_{\mathrm{col}}(c)`$ equals the staircase column weight $`-\gamma'+N\mathbf
1_{\{\epsilon(c)=-1\}}-\epsilon(c)\sum_{o(c)<h<N}k_O^{\epsilon(c)}(\tau,h)`$, where the staircase lemma's
second parameter is $`-\gamma'`$. Together with matching, nonvanishing, both harmonicity conditions and the
raising and row weight equations already proved, this shows that $`S_\tau`$ is jointly harmonic (see
[Definition A.579](../definitions/grh_lowest_k_type.md), [Lemma A.465](grh_fits_params_aux_pair.md),
[Staircase products of minors are joint harmonic highest-weight
vectors](grh_staircase_harmonic_highest.md), [Staircase weight](../definitions/grh_staircase_weight.md), and
[Joint harmonicity for a Fock dual pair](../definitions/grh_is_joint_harmonic.md)).

For each $`\tau`$, put $`Q_\tau=s_\tau S_\tau`$, $`\gamma_\tau=r_-`$ and $`\gamma'_\tau=\lfloor
N_V/2\rfloor+\mathrm{wt}_O(\tau)`$. Since $`s_\tau\ne0`$ and the harmonicity and highest-weight equations
are homogeneous and linear, $`Q_\tau`$ is nonzero and satisfies those same equations. The fitting conditions
supply the matching for the standard Fock pair with row and column signs $`(\mathbf1,\epsilon)`$,
standard-pair arguments $`(\gamma_\tau,-\gamma'_\tau)`$, and ordered parameters
$`(l_V(\tau,\cdot),-l_W(\tau,\cdot))`$. The pair has sign $`+1`$, integer entries $`\gamma_\tau`$ and
$`N_V-\gamma'_\tau`$, and identity variable indexing on $`I_V\times I_W`$. Thus each $`Q_\tau`$ meets the
joint-harmonic hypothesis for that pair. The calculation above gives $`P_O^{\mathrm{harm}}(\xi^+)=\prod_\tau
Q_\tau`$ in disjoint place blocks (see [Lemma A.465](grh_fits_params_aux_pair.md),
[Definition A.584](../definitions/grh_fock_dual_pair_std.md), and [Joint
harmonicity for a Fock dual pair](../definitions/grh_is_joint_harmonic.md)).

Put $`H=\mathrm{Hom}(W_j,V_j)`$ and $`d=N_Vr_D`$. The Hom frame gives signs $`\epsilon(c)`$ at $`(i,c)`$ and
the identity form at the finite places. Write $`v_\tau`$ for the polynomial Fock vector of $`Q_\tau`$. The
separate variable blocks and Gaussian factors give

```math
v=\bigotimes_\tau v_\tau=v_{P_O^{\mathrm{harm}}(\xi^+)}.
```

Write $`\Omega=R_{\gamma,\gamma'}`$ in the order $`(W_j,V_j)`$ and $`\Omega^{\mathrm{sw}}(y,x)=\Omega(x,y)`$. Let
$`\Pi_\tau(y)`$ be the local Weil operator for $`Z\mapsto yZ`$ multiplied by $`(\det y)^{\gamma_\tau}`$, and
$`\Pi'_\tau(x)`$ the local operator for $`Z\mapsto Zx^{-1}`$ multiplied by $`(\det x)^{-\gamma'_\tau}`$. These are
the row and column oscillator representations for $`T^{\mathrm{std}}_{\gamma_\tau,-\gamma'_\tau}`$ on the same
local signed Fock space. The operator norm of each action is bounded by a constant times the $`d`$th power of
the matrix norm. The block-diagonal Weil identity and multilinearity give the factorwise actions
$`\Pi_\tau(y_\tau)`$ and $`\Pi'_\tau(x_\tau)`$ on pure tensors for $`\Omega^{\mathrm{sw}}(y,1)`$ and
$`\Omega^{\mathrm{sw}}(1,x)`$, respectively (see [Definition A.430](../definitions/grh_space_w.md),
[Definition A.121](../definitions/grh_std_space_2.md), [Hermitian Hom space with
its adelic frame](../definitions/grh_space_hom.md), [Definition A.237](../definitions/grh_poly_vector.md),
[Definition A.255](../definitions/grh_real_pair_weil.md), [Commuting Row and
Column Oscillator Representations on a Fock Space](../definitions/grh_oscillator_pair.md), [Determinant
twists of the row and column Weil actions form an oscillator pair](grh_oscillator_pair_det_twist.md), and
[Block-diagonal equivariance of finite Fock tensors under the real
Weil representation](grh_real_weil_pi_tensor.md)).

The characters of $`\mathcal K_O`$ are $`a=\upsilon_1^{r_-}`$ and $`b=\mu_O\upsilon_1^{\lfloor N_V/2\rfloor}`$. A
norm-one idele $`u`$ with integral finite part has an integral inverse $`u^*`$ at the finite places, so its
finite part is a unit and its finite reductions are nonzero. At infinity $`|u_\tau|=1`$. The
splitting-character formula therefore gives $`\upsilon_1(u)=\prod_\tau u_\tau`$. It follows that $`a`$ has
weight $`\gamma`$ and trivial tame characters, and $`b`$ has weight $`\gamma'`$ and tame characters $`(\psi_w)_w`$
by the auxiliary-pair character formula. Both are continuous circle-valued and trivial on rational points.
The determinant factor of $`\omega_{a,b}`$ is $`a(\det h')b(\det h)^{-1}`$ in the order $`(W_j,V_j)`$, so these
weights are those of $`\Omega`$. Let $`\phi=I_H(v)\Upsilon_O=\phi_O(\xi^+)`$, where $`\Upsilon_O`$ belongs to the
finite part (see [Theta kernel of the auxiliary pair with the
standard definite space](../definitions/grh_pair_theta_kernel.md), [Continuous characters of the norm-one adeles
trivial on diagonal field elements](../definitions/grh_aut_char.md), [Restriction of the splitting
character to the norm-one ideles](../definitions/grh_upsilon_u1.md), [Splitting character of a CM number
field](../definitions/grh_splitting_char.md), [Definition A.409](../definitions/grh_aux_pair_2.md), [The adelic Fock
datum of an auxiliary pair](../definitions/grh_fock_datum.md), [Auxiliary finite datum on the Hermitian space
of homomorphisms](../definitions/grh_aux_datum.md), and the definition of integral finite adeles in [Lemma A.87](grh_mem_ud4.md)).

Keep $`H`$ on $`I_V\times I_W`$ with signs $`\epsilon(c)`$, and use $`V_j,W_j`$ as source and target in that order.
Define the swapped representation by $`\omega_{\mathcal K_O^{\mathrm{sw}}}(g_V,g_W)=\omega_{\mathcal
K_O}(g_W,g_V)`$ and retain the same theta functional. The representation law, joint continuity and rational
invariance follow by permuting the two factors in the axioms of $`\mathcal K_O`$. Hence $`\mathcal
K_O^{\mathrm{sw}}`$ is a theta kernel on $`\mathcal S(H)`$ for $`(V_j,W_j)`$. With the cutoff-weighted quotient
measure on $`V_j`$, set

```math
H_\Xi=\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,\overline{F_\Xi}).
```

The source input $`\overline{F_\Xi}`$ belongs to $`\mathcal A(V_j,\overline{e_V})`$ by pointwise conjugation
above. It is also rapidly decreasing because all signs on $`V_j`$ agree (see
[Hermitian Hom space with its adelic frame](../definitions/grh_space_hom.md),
[Theta kernel for two pointed Hermitian spaces](../definitions/grh_theta_kernel.md),
[Theta lift associated with a theta kernel](../definitions/grh_space_lift.md),
[Definition A.155](../definitions/grh_space_quot_measure.md), and [Rapid decay
of automorphic functions when all signs agree](grh_mem_rapid_functions.md)).

The integrated Weil formula (see [Archimedean and finite
factorization of the integrated Weil action for a unitary dual pair](grh_pair_weil_integrated_all.md)) with both finite components equal to
$`1`$ gives, for all $`y\in G_{V_j,\infty}`$, $`x\in G_{W_j,\infty}`$, Fock vectors $`q`$ and $`f\in\mathcal S(H)`$,

```math
\omega_{\mathcal K_O^{\mathrm{sw}}}\bigl((y,1),(x,1)\bigr)I_H(q)f
=I_H\bigl(\Omega(x,y)q\bigr)f
=I_H\bigl(\Omega^{\mathrm{sw}}(y,x)q\bigr)f.
```

The finite-part stabilizer theorem (see [Open-subgroup invariance
of finite-part vectors in the dual-pair Weil representation](grh_exists_level_pair_weil.md)) provides open subgroups $`U_W,U_V`$ with
$`\omega_{\mathcal K_O}((1,k),(1,k'))\Upsilon_O=\Upsilon_O`$ for every $`k\in U_W`$, $`k'\in U_V`$. Taking $`k'=1`$
and the two archimedean components equal to $`1`$ in the integrated formula gives

```math
\omega_{\mathcal K_O^{\mathrm{sw}}}\bigl(1,(1,k)\bigr)\phi
=I_H(v)\bigl(\omega_{\mathcal K_O}((1,k),1)\Upsilon_O\bigr)=\phi.
```

The finite right-translation identity (see [Right translation of the theta
lift](grh_lift_mul_right.md)) now gives, for every adelic $`g\in G_{W_j}`$ and $`k\in U_W`$,

```math
H_\Xi(g(1,k))
=\Theta_{\mathcal K_O^{\mathrm{sw}}}\!\left(\omega_{\mathcal
K_O^{\mathrm{sw}}}(1,(1,k))\phi,\overline{F_\Xi}\right)(g)
=H_\Xi(g).
```

Set $`k_\tau=e_{l_V(\tau)/2}`$ on the local $`V_j`$ group and $`b_\tau=e_{-l_W(\tau)/2}`$ on the local $`W_j`$
group. Write $`k(y)=\prod_\tau k_\tau(y_\tau)`$ and $`b(x)=\prod_\tau b_\tau(x_\tau)`$. For either rank
$`a\in\{r_D,N_V\}`$, the gap bound $`500(r_D+N_V)^3`$ from matching is at least $`500a^3+d`$ by expansion of the
cube. Apply the cusp-kernel theorem of order $`d`$ to each product, and to each local factor by taking a CM
field with one infinite place, such as $`\mathbb Q(i)`$, and that single parameter. The local kernels and
their Cayley-chart measures use only the parameter and sign matrix. Since the matrix norm is at least $`1`$ on
these unitary groups, the local kernels are integrable against its $`d`$th power. The cusp identity with first
argument $`1`$ gives $`b_\tau*b_\tau=b_\tau`$ and $`b*b=b`$. Kernel inversion gives $`k(y^{-1})=\overline{e_V(y)}`$.
The coefficient at the negated parameter is the complex conjugate of the original coefficient, so it has the
same squared modulus integral and formal degree. The kernel formula gives $`b=\overline{e_W}`$ (see
[Joint harmonicity for a Fock dual pair](../definitions/grh_is_joint_harmonic.md),
[The product kernel $`e^{\mathrm{type}}`$ is a cusp kernel of the
prescribed order under the large-gap condition](grh_is_cusp_kernel_type_kernel.md), [Cayley-chart measure on the
unitary group of a Hermitian involution](../definitions/grh_haar_u.md), [Definition A.152](../definitions/grh_type_kernel.md),
[Definition A.594](../definitions/grh_ds_coeff.md), [The Flensted–Jensen coefficient
of the negated parameter is the complex conjugate](grh_ds_coeff_neg.md), [Formal degree of a
doubled Harish–Chandra parameter](../definitions/grh_formal_degree.md), and [Discrete-series kernel for a sign
unitary group](../definitions/grh_ds_kernel.md)).

Let $`z_\tau=\Pi_\tau(k_\tau)v_\tau`$, with $`\pi(f)`$ denoting the integrated operator $`q\mapsto\int
f(u)\pi(u)q\,du`$. We use [The integrated column representation
fixes the theta image of a joint harmonic](grh_gap_integrated_rep_fix.md). For finite index sets $`R,C`$ with $`R,C`$ nonempty, signs
$`\varepsilon`$ on $`R`$ and $`\varepsilon'`$ on $`C`$, a Fock dual pair $`T`$ for $`(\varepsilon,\varepsilon',I)`$, an
oscillator pair $`(\Pi,\Pi')`$ for $`T`$, Harish–Chandra parameters $`l,l'`$ for $`\varepsilon,\varepsilon'`$ and
$`\Phi`$ jointly harmonic for $`(T,l,l')`$, it says the following. If $`f`$ on $`U(J_{\varepsilon'})`$ makes
$`g\mapsto f(g)\|g\|^{|I|}`$ integrable and satisfies $`\int f(y)\,e_{l'/2}(y^{-1}g)\,dy=e_{l'/2}(g)`$ for every
$`g`$, then $`\Pi'(f)\Pi(e_{l/2})v_\Phi=\Pi(e_{l/2})v_\Phi`$. All integrals there use the Cayley-chart measures,
and the integrated operators are the Bochner integrals $`q\mapsto\int f(u)\pi(u)q\,du`$. We take $`R=I_V`$,
$`C=I_W`$, $`I=I_V\times I_W`$, $`\varepsilon=\mathbf 1`$, $`\varepsilon'=\epsilon`$,
$`T=T^{\mathrm{std}}_{\gamma_\tau,-\gamma'_\tau}`$, $`(\Pi,\Pi')=(\Pi_\tau,\Pi'_\tau)`$,
$`(l,l')=(l_V(\tau),-l_W(\tau))`$, $`\Phi=Q_\tau`$ and $`f=b_\tau`$. We check each hypothesis.
- $`|I_V|=N_V=6r_D>0`$ and $`|I_W|=r_D>0`$, so both index sets are nonempty, and $`|I|=N_Vr_D=d`$ because the
variables are indexed by the identity on $`I_V\times I_W`$.
- $`T^{\mathrm{std}}_{\gamma_\tau,-\gamma'_\tau}`$ is a Fock dual pair for the signs $`(\mathbf
1,\epsilon)`$. It has sign $`+1`$, integer entries $`\gamma_\tau`$ and $`N_V-\gamma'_\tau`$, and identity variable
indexing. $`(\Pi_\tau,\Pi'_\tau)`$ is an oscillator pair for it on the common local signed Fock space, as
recorded above. In particular each action has operator norm at most a constant times $`\|g\|^d=\|g\|^{|I|}`$.
- $`l_V(\tau)`$ and $`-l_W(\tau)`$ are Harish–Chandra parameters for $`\mathbf 1`$ and $`\epsilon`$, and
$`Q_\tau`$ is jointly harmonic for $`(T^{\mathrm{std}}_{\gamma_\tau,-\gamma'_\tau},l_V(\tau),-l_W(\tau))`$, as
shown above.
- Put $`\lambda'=-l_W(\tau)/2`$, so that $`e_{\lambda'}=b_\tau`$ is the discrete-series kernel of $`l'`$ for
the Cayley-chart measure on the local $`W_j`$ group. This is the measure used by the lemma. The matching gives
$`-l_W(\tau)`$ gap $`500(r_D+N_V)^3\ge500r_D^3+d`$, a large gap relative to $`d`$. So $`g\mapsto b_\tau(g)\|g\|^d`$
is integrable, by the [Integrability of the
discrete-series kernel against powers of the norm](grh_gap_integrable_norm_pow_smul_ds_kernel.md) with $`A=C=d`$. This also follows from the weighted
integrability above, since $`\|g\|\ge1`$.
- The reproducing hypothesis with $`f=b_\tau`$ reads $`\int b_\tau(y)\,b_\tau(y^{-1}g)\,dy=b_\tau(g)`$. This
is the idempotence $`b_\tau*b_\tau=b_\tau`$ above, which follows from the cusp identity $`\int
e(z)e((zx)^{-1}y)\,dz=e(x^{-1})e(y)/e(1)`$ at $`x=1`$.
- $`\Pi(e_{l/2})v_\Phi=\Pi_\tau(e_{l_V(\tau)/2})v_\tau=\Pi_\tau(k_\tau)v_\tau=z_\tau`$, since $`v_\tau`$ is
the polynomial Fock vector of $`Q_\tau`$.

The lemma therefore gives $`\Pi'_\tau(b_\tau)z_\tau=z_\tau`$ (see
[The integrated column representation fixes the theta image of a
joint harmonic](grh_gap_integrated_rep_fix.md), [Integrability of the
discrete-series kernel against powers of the norm](grh_gap_integrable_norm_pow_smul_ds_kernel.md), [The
product kernel $`e^{\mathrm{type}}`$ is a cusp kernel of the prescribed order under the large-gap condition](grh_is_cusp_kernel_type_kernel.md),
[Commuting Row and Column Oscillator Representations on a Fock
Space](../definitions/grh_oscillator_pair.md), and [Definition A.584](../definitions/grh_fock_dual_pair_std.md)).

Put $`z=\bigotimes_\tau z_\tau`$. The Fock reproducing operator is bounded on $`L^1`$ by the $`L^1`$ norm of its
Gaussian, so its fixed subspace is complete. Indeed, the reproducing integral gives a pointwise
representative of every fixed $`L^1`$ class, since the integral is unchanged under almost-everywhere equality.
The action bounds and weighted kernel integrability give absolute convergence of the Fock integrals. The
tensor product norm bound, Fubini and the factorwise action formulas yield

```math
z=\int_{G_{V_j,\infty}}k(y)\Omega^{\mathrm{sw}}(y,1)v\,dy,\qquad
\int_{G_{W_j,\infty}}b(x)\Omega^{\mathrm{sw}}(1,x)z\,dx
=\bigotimes_\tau\Pi'_\tau(b_\tau)z_\tau=z.
```

See the definition of the archimedean Fock space in [Lemma A.473](grh_exchange_theorem.md),
[Continuous multilinear product map for Fock spaces](../definitions/grh_pi_tensor_2.md), and
[Determinant twists of the row and column Weil actions form an
oscillator pair](grh_oscillator_pair_det_twist.md).

Write $`h=\overline{F_\Xi}`$, $`\omega=\omega_{\mathcal K_O^{\mathrm{sw}}}`$, and $`\theta`$ for the theta
functional. For each $`g\in G_{W_j}`$, write $`A_g(q)=\Theta_{\mathcal
K_O^{\mathrm{sw}}}(I_H(q)\Upsilon_O,h)(g)`$. This is bounded linear in $`q`$ by rapid decay of $`h`$, bounded
linear dependence on the lift datum, and the integrated-action norm bound. In particular $`H_\Xi(g)=A_g(v)`$.
To evaluate $`A_g(z)`$, put $`C_g(a)=\theta(\omega(a,g)\phi)`$ and write $`\widetilde y=(y,1)`$ for an archimedean
element embedded adelically. The function $`C_g`$ is left $`\Gamma_{V_j}`$-invariant. It is right invariant
under $`U_V`$ at the finite part because the integrated Weil formula with target component $`1`$ shows that
$`U_V`$ fixes $`\phi`$. The intersection of $`U_V`$ with the standard integral subgroup is an open compact level.
Since $`V_j`$ is definite, this level has finitely many finite adelic double classes. The compact archimedean
group times a finite set of finite class representatives gives a compact set on which the values of $`C_g`$
are already attained, so $`C_g`$ is bounded. The source cutoff integral computes integration on the left
rational quotient, with finite, right-invariant quotient measure. Hence the product integral in $`(a,y)`$
below is absolutely convergent, bounded in absolute value before integration by
$`\|C_g\|_\infty\|h\|_\infty|k(y)|`$ (see [Continuous linear
dependence of theta lift values on the datum](grh_theta_kernel_exists_clm_lift.md), [Definition A.260](../definitions/grh_integrated.md),
[Image of the Rational Unitary Group in Adelic Coordinates](../definitions/grh_space_gamma.md),
[Definition A.155](../definitions/grh_space_quot_measure.md), and
[Cutoffs, finite quotient volume, and adelic level
subgroups](grh_adelic_cutoff_finite_volume_level.md)).

Archimedean intertwining and the representation law give $`A_g(\Omega^{\mathrm{sw}}(y,1)v)=\int
C_g(a\widetilde y)h(a)\,d\mu_{V_j}(a)`$. Changing variables on the source quotient, applying Fubini, and then
inverting $`y`$ in the compact archimedean group gives

```math
\begin{aligned}
A_g(z)
&=\int C_g(a)\left(\int k(y)h(a\widetilde y^{-1})\,dy\right)d\mu_{V_j}(a)\\
&=\int C_g(a)(R_\infty(\overline{e_V})h)(a)\,d\mu_{V_j}(a)
=A_g(v).
\end{aligned}
```

The last equality uses the source type and integrability of $`\overline{e_V}`$ (see
Complex vector space of adelic automorphic forms of type $`e`$ [↗](../definitions/grh_space_form.md) and
[Right convolution over the archimedean unitary group](../definitions/grh_real_conv.md)).

The right-translation and integrated identities give $`H_\Xi(g\widetilde x)=A_g(\Omega^{\mathrm{sw}}(1,x)z)`$
on the target. Boundedness of $`A_g`$ and the target Fock average show that $`b(x)H_\Xi(g\widetilde x)`$ is
absolutely integrable and that

```math
(R_\infty(b)H_\Xi)(g)=A_g(z)=H_\Xi(g).
```

The right-translation identity also expresses $`H_\Xi(g)`$ by applying the bounded functional
$`f\mapsto\Theta_{\mathcal K_O^{\mathrm{sw}}}(f,h)(1)`$ to $`\omega(1,g)\phi`$. This gives continuity. The lift
is rationally left invariant, and the preceding finite calculation made it right $`U_W`$-invariant (see
[Right translation of the theta lift](grh_lift_mul_right.md),
[Continuous linear dependence of theta lift values on the
datum](grh_theta_kernel_exists_clm_lift.md), and [Theta lifts are left invariant under rational points](grh_fixes_left_lift.md)).

For boundedness put $`H_n=H_\Xi\mathbf 1_{\{|H_\Xi|\le n\}}`$. Each $`H_n`$ is measurable, bounded, and has the
same left and finite right invariances. Its convolution by $`b`$ has these invariances and is bounded by
$`n\|b\|_1`$. For continuity, archimedean right translation by $`t`$ changes the convolution in sup norm by at
most $`n\|b(t^{-1}\cdot)-b\|_1`$, which tends to zero as $`t\to1`$, and right $`U_W`$-invariance gives local
constancy in the finite variable. Fubini and $`b*b=b`$ show that this convolution is fixed by $`R_\infty(b)`$.
Hence all the convolutions lie in the finite-dimensional space of bounded forms of type $`b`$ and right level
$`U_W`$. This space is closed in the pointwise topology. For each $`g`$, dominated convergence with majorant
$`|b(x)H_\Xi(g\widetilde x)|`$ gives $`(R_\infty(b)H_n)(g)\to H_\Xi(g)`$. Therefore $`H_\Xi\in\mathcal
A(W_j,b)=\mathcal A(W_j,\overline{e_W})`$ (see [The product
kernel $`e^{\mathrm{type}}`$ is a cusp kernel of the prescribed order under the large-gap condition](grh_is_cusp_kernel_type_kernel.md),
[Finite-dimensionality of fixed-level forms of cusp-kernel type](grh_finite_level_space.md), and
Complex vector space of adelic automorphic forms of type $`e`$ [↗](../definitions/grh_space_form.md)).

By conjugation $`\overline{H_\Xi}\in\mathcal A(W_j,e_W)`$. Let $`K_0`$ be the standard integral subgroup on
$`V_j`$ and $`K_O`$ its auxiliary level subgroup. The normalized conjugate theta integral identity gives

```math
\theta_j(\Xi)=|I_{I_V,\kappa_O}|\,[K_0:K_O\cap K_0]\,\overline{H_\Xi}.
```

The two factors act as complex scalars, with the index interpreted as zero if infinite. This proves
$`\theta_j(\Xi)\in\mathcal A(W_j,e_W)`$ (see [The auxiliary
theta lift as a normalized conjugate theta integral](grh_theta_eq_smul_star_lift_swap.md), [Standard level
index of a finite adelic unitary subgroup](../definitions/grh_std_level_index.md), and [Complex vector space of
adelic automorphic forms of type $`e`$](../definitions/grh_space_form.md)).

The chosen indices of the level datum of $`O`$ are the tagged pairs $`(i,w)`$ of $`\coprod_i\mathcal P^D(i)`$ with
place map $`(i,w)\mapsto w`$. This is the chosen-place map defining $`K_g`$. For $`k\in K_g`$, the level
membership criterion gives membership in the integral subgroup on $`W_j`$ and simultaneous reduction equal to
the identity tuple. The finite equivariance formula and $`\rho_O(1)=\mathrm{id}`$ give, for every adelic $`x`$,

```math
\theta_j(\Xi)(x(1,k))=\theta_j(\rho_O(1)\Xi)(x)=\theta_j(\Xi)(x).
```

The trivial-character level-subspace criterion now gives $`\theta_j(\Xi)\in B_j`$. As $`\theta_j`$ is
complex-linear and $`B_j`$ inherits pointwise vector space operations, its codomain restriction is the
required complex-linear $`L:A_j\to B_j`$. Its underlying function at $`\Xi`$ is $`\theta_j(\Xi)`$ (see
[Definition A.443](../definitions/grh_aux_pair.md), [Level places attached
to admissible data and a tame character](../definitions/grh_data_level_places.md), [Definition A.385](../definitions/grh_chosen_level.md),
[Membership in the level subgroup attached to a family of finite places](grh_mem_level_of.md),
[Finite adelic equivariance of the auxiliary theta lift](grh_theta_mul_eq_theta_form_action.md),
[The level subspace of forms consists of the
right-invariant forms](grh_space_mem_level_space_form_rep_iff.md), [Definition A.432](../definitions/grh_principal_forms.md), and
[Definition A.415](../definitions/grh_aux_pair_theta.md)).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L216-L222)

```lean
/-- For each j there is a ℂ-linear map from the forms on V_j to the forms of principal level g
on W_j which, when 1 ≤ j ≤ m, sends Ξ to the auxiliary theta lift θ_jΞ. -/
lemma Data.exists_theta_to_principalForms : ∃ L : _ →ₗ[ℂ] D.principalForms (D.spaceW j),
  j ∈ D.LiftIndex → ∀ Ξ, (L Ξ).1.1 = (D.auxPair ϑ j).θ Ξ := by_cases (fun h ↦ ⟨.codRestrict _
  ((AuxPair.θ _).codRestrict _ (theta_eq_smul_star_lift_swap _ · ▸ SMulMemClass.smul_mem _
  (by simpa using! (((D.fitsParams_auxPair ϑ ⟨j, h⟩).isEdge.isArrow _ _ (auxDatum _).2).2 ⟨_,
  (isForm_ofAlgForm (isHCParam_paramV _) _).conj⟩).2.conj))) fun Ξ ↦ mem_levelSpace_formRep_iff.2
  fun | _, ⟨k, _, rfl⟩ => by simpa using!
  theta_mul_eq_theta_formAction (s := 1) _ k ‹_› Ξ, by tauto⟩) (by simp [·])
```
