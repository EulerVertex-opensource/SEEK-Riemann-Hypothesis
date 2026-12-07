---
type: lemma
title: "Exchange of partner theta integrals with a square-norm identity"
status: draft
source:
  kind: note
depends_on: [grh_star_norm_neg_one_mul_self, grh_measure_preserving_equiv, grh_exists_rapid_with_real_slice, grh_exists_std_exchange_top, grh_slice_zero_comp, grh_exists_std_exchange_removing_planes, grh_exists_pair_theta_flip, grh_exists_is_equivariant_lift, grh_std_map_integrated, grh_map_name, grh_smul_name, grh_partner_mem_of_std_col_datum, grh_std_col_datum_mem_schwartz_bruhat, grh_is_partner_std_row_datum_std_col_datum, grh_is_form_neg_iff_and_integral_neg, grh_reads_at_star, grh_reads_at_is_schwartz_bruhat, grh_is_partner_right_mul, grh_is_ortho_integral_hyp_space, grh_exists_at_places_eq, grh_proj_on_name_vac_elem, grh_local_char_apply_of_is_unit, grh_is_unit_iff_residue_at_ne_zero, grh_split_tame_char_reads_at, grh_adele_of_local_eval_places, grh_is_integral_unit_iff_is_unit, grh_is_primitive_matrix_first_cols, grh_measure_preserving_haar_u, grh_neg_count_neg_add, grh_tame_local_char_norm_eq_one, grh_eval_places_mem_o]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_hyp_sum, grh_is_base_adapted, grh_is_rapid_datum, grh_split_tame_char, grh_l_value_prod_int, grh_equal_rank_theta_ratio, grh_pair_theta, grh_rank_twist, grh_is_partner, grh_semilocal_field, grh_theta_integral, grh_local_datum, grh_flip_coords, grh_weighted_norm, grh_star_coord_equiv, grh_real_heis, grh_remove_planes, grh_flip_space, grh_norm_neg_one, grh_vec_to_mat, grh_pair_weil, grh_split_tame_char_chi, grh_has_weight, grh_space_quot_measure, grh_l_value_prod, grh_std_col_datum, grh_real_map, grh_real_slice, grh_std_exchange, grh_splitting_comp, grh_theta_large, grh_theta_small, grh_std_row_datum, grh_is_equivariant_lift, grh_flip_idele, grh_g_neg, grh_eval_places, grh_neg_count, grh_splitting, grh_formalization_conventions, grh_residue_at_2, grh_adele_of_local, grh_af, grh_haar_u, grh_loc_prod_2, grh_reads_at_2, grh_space_gamma, grh_set_conj_closure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exchange_of_partners"
  module: "New.Exchange.EqualRankValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/EqualRankValue.lean"
  lines: "97-141"
  statement_hash: "8edc984390de"
  proof_hash: "24a9e3081014"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding at each infinite place and with Weil data. Let $`n,m,r,p,b`$ be finite index sets, with $`p`$ nonempty. Let $`W,X,V,U`$ be the pointed Hermitian spaces over $`E`$ indexed by $`n,m,r,b`$, with sign functions $`s,s',t,u`$ valued in $`\{1,-1\}`$, respectively. Each point is the adelic frame in which the Gram matrix is the diagonal sign matrix at infinity and the identity at the finite places. Put $`H=\mathbb H_{\mathrm{Unit}}\oplus X`$, the orthogonal sum of one hyperbolic plane and $`X`$ with its specified point. Let $`A:H\to W`$ be a splitting with hyperbolic planes indexed by $`p`$, which is base-adapted, and let $`\sigma:b\sqcup r\simeq n`$ be a bijection. Fix an integer-valued function $`\mu`$ on the infinite places of $`E`$. Write $`N_-(a)`$ for the number of negative entries of a sign function $`a`$. Assume

```math
1+N_-(s')=|p|+N_-(t)+N_-(u),\qquad 2\mid |n|.
```

For two pointed spaces $`P,Q`$, write $`\mathcal F(P,Q)`$ for the Fock space with signs $`s_Q(i)s_P(j)`$ on the matrix coordinates $`(i,j)`$ of $`\mathrm{Hom}(P,Q)`$, repeated at every infinite place. A datum is rapid if every weighted $`L^1`$ moment with weight $`(1+\|x\|_\infty)^k`$, $`k\in\mathbb N`$, is finite in the Fock measure. Let $`z\in\mathcal F(H,H)`$ and $`y\in\mathcal F(U,W)`$ be rapid.

For $`\mathfrak c\in\mathrm{STC}(E,\mu)`$, write $`\nu`$ for its automorphic character, $`S`$ for its place set, $`F_S=\prod_{w\in S}E_w`$, $`O_S=\prod_{w\in S}\mathcal O_{E_w}`$, and $`\chi`$ for its local character. Here $`S`$ is the nonempty finite set on which the tame residue characters are nontrivial, and $`S`$ is disjoint from its conjugate. The character $`\nu`$ has weight $`\mu`$ and tame part given by the residue characters of $`\mathfrak c`$. The weight $`\mu`$ is positive at every infinite place for such a $`\mathfrak c`$. On $`F_S^\times`$, $`\chi(a)=\nu(a/\bar a)`$ with $`a`$ inserted as an idele supported at $`S`$, and $`\chi`$ is zero on nonunits of $`F_S`$. Let $`\upsilon_1`$ be the restriction of the splitting character to the norm-one ideles, and put $`\gamma=\nu^{-1}\upsilon_1^{|n|/2}`$.

Write $`D_{P,Q}(w,f;\pi)`$ for the Schwartz datum, constructed from real datum $`w`$ and finite matrix function $`f`$ using the indicated reading map $`\pi`$. Let $`\pi_S(x)=(x_w)_{w\in S}`$ be evaluation at $`S`$. For $`\pi=\pi_S`$, the function $`f`$ reads the matrix entries at $`S`$. The naming projection and the Heisenberg translates use the idempotent of $`S\cup\bar S`$, so the prescribed vacuum is retained outside $`S\cup\bar S`$. Write $`\theta^{P,Q}_{a,d}(D;g,h)`$ for the pair theta function, and $`I^{P,Q}_{a,d}(D;g)`$ for its integral in the second variable against $`\mu_Q^{\mathrm{quot}}`$. The variable $`g`$ runs over the adelic group $`G(E,s_P)`$, and the second variable runs over $`G(E,s_Q)`$.

For $`e\in\mathbb Z`$, let $`\Pi_{\mathfrak c}(e)`$ be the integer-indexed normalization of $`\mathfrak c`$ at $`e`$. This is the ratio of the L-value product at $`\max(e,0)`$ to the L-value product at $`\max(-e,0)`$, both for $`(S,\nu)`$. Write $`R_{\mathfrak c}(z)=\mathcal R^{\mathrm{eq}}(H,\mathfrak c,z)`$. For the index set $`j=(\mathrm{Unit}\sqcup\mathrm{Unit})\sqcup m`$ of $`H`$, this is

```math
R_{\mathfrak c}(z)=\frac{\left|I^{H,H}_{\delta,\delta}\bigl(D_{H,H}(z,\phi^{\mathrm{col}}_{\chi,1_j};\pi_S);1\bigr)\right|^2}{\Pi_{\mathfrak c}(\lfloor |j|/2\rfloor)},\qquad \delta=\nu^{-1}\upsilon_1^{\lfloor |j|/2\rfloor}.
```

The standard column datum $`\phi^{\mathrm{col}}_{\chi,1_j}`$ takes an integral square matrix with integral-unit determinant to the reciprocal of its $`\chi`$-value on the determinant, and takes every other matrix to zero. The real quotients use the convention that division by zero gives zero.

There exist $`C\in\mathbb R`$ and a rapid datum $`v\in\mathcal F(W,V)`$ such that for every $`\mathfrak c\in\mathrm{STC}(E,\mu)`$ there exists $`c\in\mathbb C`$ with

```math
C|c|^2=\Pi_{\mathfrak c}(|r|-|n|/2)\,R_{\mathfrak c}(z),
```

where the argument of $`\Pi_{\mathfrak c}`$ is computed in $`\mathbb Z`$. For this same $`c`$, take any functions $`\Phi:\mathrm{Mat}_{r,n}(F_S)\to\mathbb C`$ and $`\Psi:\mathrm{Mat}_{n,b}(F_S)\to\mathbb C`$ with $`\Psi`$ locally constant and a partner of the first function for $`O_S,\sigma,\chi`$. Explicitly, for $`k\in\mathrm{GL}_{n}(O_S)`$ let $`x_k`$ be the rows of $`k^{-1}`$ indexed by the $`r`$-summand of $`\sigma`$, and let $`y_k`$ be the columns of $`k`$ indexed by the $`b`$-summand. Then $`\Phi`$ vanishes off the $`x_k`$, $`\Psi`$ vanishes off the $`y_k`$, and $`\Phi(x_k)=\chi(\det k)\Psi(y_k)`$ for every such $`k`$. For every $`g\in G(E,s)`$,

```math
I^{W,V}_{\gamma,1}\bigl(D_{W,V}(v,\Phi;\pi_S);g\bigr)=c\int_{G(E,u)}\theta^{U,W}_{\gamma,\gamma}\bigl(D_{U,W}(y,\Psi;\pi_S);h,g\bigr)\,d\mu_U^{\mathrm{quot}}(h).
```

Both integrals are Bochner integrals, defined to be zero for a nonintegrable integrand.

## Proof

Let $`\kappa`$ be the chosen integral finite adelic unit with $`\bar\kappa\kappa=-1`$ (The chosen integral finite adele unit $`\kappa`$ satisfies $`\bar\kappa\kappa=-1`$ [↗](grh_star_norm_neg_one_mul_self.md)), and let $`U^-`$ be the opposite pointed space. Use the flip $`f=\mathfrak F_{\kappa,s,u}`$ from the coordinates of $`\mathrm{Hom}(W,U^-)`$ of signs $`(-u)\otimes s`$ to those of $`\mathrm{Hom}(U,W)`$ of signs $`s\otimes u`$ ([Adelic coordinate flip for a sign-reversed pair](../definitions/grh_flip_coords.md)). Its scalar homomorphism is the identity on $`\mathbb C`$. Its real map is signed conjugate transpose, which preserves the supremum norm and Gaussian and intertwines the signed Heisenberg bicharacters. It is orthogonal as a real-linear map and preserves Lebesgue measure. The two Fock measures have the same normalization because both complex dimensions are $`|b||n|`$ times the number of infinite places. Thus the Fock pullback $`y^-=f_\infty^*y=y\circ f_\infty`$ has the same weighted $`L^1`$ moments as $`y`$ and is rapid ([Semilinear pullback on archimedean Fock spaces](../definitions/grh_real_map.md)).

For a splitting $`B`$, write $`M_B`$ for the matrix formed by joining the two isotropic frames and the complement embedding in the pointed coordinates. Swapping the two isotropic frames gives $`B^{\mathrm{symm}}`$. The pairing is still the identity by Hermitian symmetry, and the swap permutes the two isotropic column blocks of $`M_B`$. Thus $`A^{\mathrm{symm}}`$ is base-adapted by [Definition A.279](../definitions/grh_is_base_adapted.md). Apply the result [A rapid Fock vector with prescribed real slices and a normalized opposite slice](grh_exists_rapid_with_real_slice.md) to $`A^{\mathrm{symm}}`$, the partner $`U^-`$, the rapid vector $`y^-`$, and a smooth nonnegative compactly supported function on the real slice coordinates that is positive at zero. Its opposite-slice conclusion gives a rapid $`w\in\mathcal F(H,U^-)`$ with $`S_{A,U^-}(0)w=y^-`$.

Take $`Y=\mathbb H_b\oplus H`$ as in [Definition A.280](../definitions/grh_hyp_sum.md), $`D=\mathrm{remove\,planes}(b,H)`$, and $`D_1=\mathrm{remove\,planes}(\mathrm{Unit},X)`$ ([The tautological splitting of the sum of hyperbolic planes and a pointed Hermitian space](../definitions/grh_remove_planes.md)). For a tautological splitting $`B`$ of $`\mathbb H_q\oplus Z`$ over $`Z`$, let $`x_q`$ be the hyperbolic frame. The coordinate inclusions for the two isotropic frames and the complement give $`M_B=\mathrm{diag}(x_q^{-1},I)`$ in the order of the two hyperbolic blocks followed by $`Z`$. Write $`\epsilon`$ for the finite adelic image of the integral trace-one element. The inverse frame blocks are

```math
(x_q^{-1})_v=\frac{1}{\sqrt{2}}
\begin{pmatrix}I_q&I_q\\-I_q&I_q\end{pmatrix}
\quad(v\mid\infty),\qquad
(x_q^{-1})_f=
\begin{pmatrix}\bar\epsilon I_q&I_q\\
\bar\kappa\epsilon I_q&-\bar\kappa I_q\end{pmatrix}.
```

The first block is unitary by matrix multiplication. All entries of the second are integral because the integral finite adeles are a conjugation-stable subring containing $`\kappa`$ and $`\epsilon`$. Thus $`D`$ and $`D_1`$ are base-adapted by [Definition A.279](../definitions/grh_is_base_adapted.md), including the case $`b=\varnothing`$, when $`M_D=I`$. In the cardinality identity for the splitting $`A`$, the larger space is $`H`$ with index set $`j`$, and the complement is $`W`$ with index set $`n`$. Thus

```math
|j|=\mathrm{rk}H=|n|+2|p|,\qquad
\frac{|j|}{2}=\frac{|n|}{2}+|p|\in\mathbb N,
```

using $`2\mid |n|`$. The even-rank hypothesis of the top exchange applies to its intermediate space $`H`$. Apply the result [Standard theta exchange with a prescribed opposite slice in even rank](grh_exists_std_exchange_top.md) to $`D,D_1,U^-,w,z`$ with weight $`\mu`$ and the reassociation $`\sigma':b\sqcup(b\sqcup j)\simeq(b\sqcup b)\sqcup j`$. It gives rapid data $`x\in\mathcal F(Y,U^-\perp H)`$ and $`x'\in\mathcal F(Y,U^-)`$ satisfying

```math
\mathrm{standard\,exchange}(Y,U^-\perp H,U^-,\mu,\sigma',x,x',\ell),
\qquad \ell(\mathfrak c)=R_{\mathfrak c}(z),
\qquad S_{D^{\mathrm{symm}},U^-}(0)x'=w.
```

Indeed, the upper exchange offset is $`|b|+|j|-(2|b|+|j|)/2=|j|/2`$. The theta value $`\lambda_{\mathfrak c}`$ in the top theorem uses the square column datum $`\phi^{\mathrm{col}}_{\chi,1_j}`$, evaluation at the identity, and the character $`\nu^{-1}\upsilon_1^{|j|/2}`$ in both slots, as in [Definition A.470](../definitions/grh_equal_rank_theta_ratio.md). Its ratio $`|\lambda_{\mathfrak c}|^2/\Pi_{\mathfrak c}(|j|/2)`$ is therefore $`R_{\mathfrak c}(z)`$, including the zero-denominator convention.

For the composite $`D^{\mathrm{symm}}\circ A`$ ([Composition of Hermitian Space Splittings](../definitions/grh_splitting_comp.md)), the joined matrix is, up to column reordering, $`M_{D^{\mathrm{symm}}}\mathrm{diag}(I_{2|b|},M_A)`$. Indeed, the columns for $`A`$ enter through the complement embedding of $`D^{\mathrm{symm}}`$. The product is unitary at infinity and integral at the finite places, so the composite is base-adapted. Its plane index $`b\sqcup p`$ is nonempty. The negative-sign condition for descent, using [Negative-sign counts before and after negation](grh_neg_count_neg_add.md), is

```math
N_-(U^-\perp H)=|b|-N_-(u)+1+N_-(s')=|b|+|p|+N_-(t).
```

Apply the unconditional exchange implication of [Descent of standard exchange by removing hyperbolic planes](grh_exists_std_exchange_removing_planes.md) with composite splitting $`D^{\mathrm{symm}}\circ A`$, fixed small partner $`U^-`$, old large partner $`U^-\perp H`$, new large partner $`V`$, and bijections $`\sigma',\sigma`$. The rank of $`W`$ is even. The determinant-vector parameters can both be zero because the exchange implication holds for all these parameters. By [Zero archimedean slices compose along base-adapted splittings](grh_slice_zero_comp.md), the descended small datum is $`S_{A,U^-}(0)w=y^-`$. The descended standard exchange ([Standard theta exchange for a pair of rapid Fock vectors](../definitions/grh_std_exchange.md)) gives a rapid $`v\in\mathcal F(W,V)`$ and $`C\in\mathbb R`$ chosen before $`\mathfrak c`$. For each $`\mathfrak c`$ it gives $`c_0\in\mathbb C`$ with

```math
C|c_0|^2=\Pi_{\mathfrak c}(|r|-|n|/2)R_{\mathfrak c}(z).
```

Fix $`\mathfrak c`$. Equip $`F_S`$ with the product topology ([Definition A.72](../definitions/grh_loc_prod_2.md)) and the product of additive local Haar measures with $`\mathcal O_{E_w}`$ of mass one. It is a locally compact Polish ring with compact open subring $`O_S`$ of mass one, and the tuple $`\varpi=(\varpi_w)_{w\in S}`$ of local uniformizers is a unit in $`F_S`$ with powers tending to zero. For any two elements of $`F_S`$, their local principal $`\mathcal O_{E_w}`$-submodules are comparable. An idempotent of $`O_S`$ with coordinates $`0`$ or $`1`$ can therefore pick the generator of the larger module at each place, giving the valuation-pair condition of [Semilocal field structure](../definitions/grh_semilocal_field.md).

The restricted-product topology ([Definition A.98](../definitions/grh_af.md)) makes $`\pi_S`$ continuous, and the zero extension $`\iota_S:F_S\to\mathbb A_{E,f}`$ ([Extension by zero from a finite product of local fields to the finite adeles](../definitions/grh_adele_of_local.md)) is continuous by the same topology. With $`e_S`$ the idempotent of $`S`$, we have $`\pi_S\iota_S=\mathrm{id}_{F_S}`$, $`\iota_S\pi_S(x)=e_Sx`$, and $`\pi_S(x)\in O_S`$ exactly when $`e_Sx\in\widehat{\mathcal O}_E`$ ([Restriction and extension by zero of finite adeles](grh_adele_of_local_eval_places.md)). Thus $`\pi_S`$ reads $`S`$ in the sense of [Reading the finite adelic components at a set of places](../definitions/grh_reads_at_2.md). Conjugation on finite adeles is a homeomorphism because it permutes places through isomorphisms of local fields preserving their integer rings. For $`\pi_S^c(x)=\pi_S(\bar x)`$, the continuous additive section is $`a\mapsto\overline{\iota_S(a)}`$. Composing $`\pi_S^c`$ with its section on the finite adelic side gives multiplication by $`e_{\bar S}`$, since $`\overline{e_S}=e_{\bar S}`$. The corresponding integrality equivalence follows by conjugating $`e_{\bar S}x`$. Thus $`\pi_S^c`$ reads $`\bar S`$ with values in $`F_S`$.

Put $`\gamma'=\nu\upsilon_1^{|n|/2}`$ and let $`\mathsf T`$ denote transpose. The two terms of the descended standard exchange are

```math
\begin{aligned}
L_\Phi(g)&=I^{W,V}_{\gamma,\gamma}\bigl(D_{W,V}(v,\Phi;\pi_S);g\bigr),\\
T_\Psi(g)&=I^{W,U^-}_{\gamma',\upsilon_1^{|b|}}
\bigl(D_{W,U^-}(y^-,\Psi\circ\mathsf T;\pi_S^c);g\bigr).
\end{aligned}
```

For every integral $`b\times n`$ matrix $`J`$, write $`R_J=\phi^{\mathrm{row}}(\sigma,\chi,J)`$ and $`B_J=\phi^{\mathrm{col}}_{\chi,J}`$. The exchange gives $`L_{R_J}=c_0T_{B_J}`$.

Apply [An equivariant lift for the difference of two theta integrals](grh_exists_is_equivariant_lift.md) to $`W,V,U^-,\mathfrak c,\sigma,v,y^-,c_0`$. It gives a complex subspace $`M`$ and a complex-linear map $`\mathcal D`$, with $`\Psi\in M`$ and $`\mathcal D\Psi=L_\Phi-c_0T_\Psi`$ for every partner pair with $`\Psi`$ locally constant. Let $`K=M\cap\ker\mathcal D`$. For any $`k\in\mathrm{GL}_n(F_S)`$ define $`h_w=k_w`$ at $`w\in S`$, let $`h_{\bar w}`$ be the conjugate of $`(k_w^{-1})^{\mathsf T}`$ transported to $`E_{\bar w}`$, and set $`h_v=I_n`$ elsewhere. The two prescribed sets of places are disjoint. The components of $`h`$ and its inverse are integral outside the finite union $`S\cup\bar S`$, and these choices give $`h^*h=I_n`$ componentwise. Hence $`h`$ is a finite adelic unitary element in the pointed coordinates of [Definition A.120](../definitions/grh_space_2.md), with $`h_S=k`$ and the support required by the lift. For $`\Psi\in K`$, the lift gives $`\Psi_k=\Psi(k\,\cdot)\in M`$ and $`(\mathcal D\Psi_k)(g(1,h))=0`$ for every $`g`$. Right translation by $`(1,h)`$ is bijective, so $`\Psi_k\in K`$. The lift places $`K`$ in the space of locally constant compactly supported functions vanishing on matrices without a left inverse.

Write $`k_w`$ now for the residue field at $`w`$ and $`\psi_w`$ for the tame residue character. Each $`\varpi_w`$ generates the corresponding maximal ideal, so the coordinatewise reduction ([Definition A.221](../definitions/grh_residue_at_2.md)) $`\rho:O_S\to R=\prod_{w\in S}k_w`$ is surjective with kernel $`\varpi O_S`$. Define $`\eta(\xi)=\prod_{w\in S}\psi_w(\xi_w)^{-1}`$ on $`R^\times`$ and set $`\eta=0`$ off $`R^\times`$. For $`\zeta\in O_S^\times`$, let $`a`$ be the idele equal to $`\zeta`$ on $`S`$ and $`1`$ elsewhere. The norm-one idele $`a/\bar a`$ has archimedean component $`1`$, integral unit components at every finite place, and components $`\zeta_w`$ at $`w\in S`$. The weight formula and the trivial residue characters outside $`S`$ ([Definition A.201](../definitions/grh_split_tame_char.md)) give

```math
\chi(\zeta)=\nu(a/\bar a)=\prod_{w\in S}\psi_w\bigl(\rho(\zeta)_w\bigr).
```

It follows that $`\eta(\rho(\zeta))=\chi(\zeta)^{-1}`$ for integral units. For an integral nonunit there is a zero residue coordinate by [Lemma A.222](grh_is_unit_iff_residue_at_ne_zero.md), so $`\eta(\rho(\zeta))=0`$. To show primitivity, take $`0\ne q\in R`$ and a place $`w`$ with $`q_w\ne0`$. As $`\psi_w`$ is nontrivial, choose $`a_w\in k_w^\times`$ with $`\psi_w(a_w)\ne1`$. Choose $`d\in R`$ with $`d_w=(a_w-1)/q_w`$ and all other coordinates zero. Then $`\eta(1+dq)=\psi_w(a_w)^{-1}\notin\{0,1\}`$. This proves the residue datum required for tameness in [The standard column datum is a Schwartz–Bruhat function on the left-invertible matrix locus](grh_std_col_datum_mem_schwartz_bruhat.md).

For each integral $`J`$, the same result gives local constancy of $`B_J`$, and [The standard row and column data are partners](grh_is_partner_std_row_datum_std_col_datum.md) gives its partnership with $`R_J`$. Therefore $`B_J\in M`$ and $`\mathcal D B_J=L_{R_J}-c_0T_{B_J}=0`$. In particular, for the column matrix $`x_0=\mathrm{first\,cols}(\sigma,1_n)`$, [Primitivity of the first block of columns of an invertible matrix over a subring](grh_is_primitive_matrix_first_cols.md) gives an integral left inverse $`J_0`$. Apply [A stable Schwartz–Bruhat subspace containing a weighted standard column datum contains every locally constant right partner if the weight is nonzero at an integral matrix for which the datum's parameter is an integral left inverse](grh_partner_mem_of_std_col_datum.md) to $`K,x_0,J_0,B_{J_0}`$ and the constant multiplier $`1`$. It gives $`\Psi\in K`$ for every partner pair with $`\Psi`$ locally constant. The difference formula now yields $`L_\Phi=c_0T_\Psi`$ for all these pairs.

It remains to identify the small term. Set $`\tau=\pi_S(\kappa)`$ and $`a_0=\chi(\tau)^{|b|}`$. Evaluation sends $`\kappa`$ and its inverse into $`O_S`$ by [Lemma A.193](grh_eval_places_mem_o.md) and preserves their product. Thus $`\tau`$ is an integral unit, equivalently a unit of $`O_S`$ ([Integral units are exactly the units of the distinguished subring](grh_is_integral_unit_iff_is_unit.md)). By [Tame local characters have absolute value one on integral units](grh_tame_local_char_norm_eq_one.md), we have $`|a_0|=1`$. Fix a partner pair with $`\Psi`$ locally constant, and write $`P_S`$ and $`Q_S`$ for entrywise application of $`\pi_S`$ and $`\iota_S`$. In the finite coordinates of $`\mathrm{Hom}(U,W)`$ set $`F(B)=\Psi(P_S B)`$. The equivariant lift gives compact support and local constancy of $`\Psi`$. The restriction $`P_S(e_SB)=P_SB`$ gives $`F(e_SB)=F(B)`$, and continuity of $`P_S`$ makes $`F`$ locally constant. If $`F(B)\ne0`$, then $`e_SB=Q_S(P_SB)`$ lies in the compact set $`Q_S(\mathrm{supp}\Psi)`$, with support taken as the closure of the nonzero locus. This proves the three Schwartz–Bruhat conditions above $`S`$ used in [Transport of named vacuum vectors under a standard change of adelic coordinates](grh_map_name.md).

For $`C_b\in\mathrm{GL}_b(O_S)`$, put $`q=\sigma_*\mathrm{diag}(C_b,I_r)`$, where $`\sigma_*`$ reindexes both rows and columns along $`\sigma`$. Multiplication by $`C_b`$ on the right preserves the set of column blocks $`y_k`$ in both directions, since $`y_{kq}=y_k C_b`$ and the same formula applies to $`C_b^{-1}`$. On these blocks, $`x_{kq}=x_k`$ and $`\det(kq)=\det(k)\det(C_b)`$. Comparing the two partner identities and cancelling the nonzero $`\chi(\det k)`$ gives $`\chi(\det C_b)\Psi(B'C_b)=\Psi(B')`$ for each $`B'`$ in that set. Outside the set both values vanish. Take $`C_b=\tau I_b`$. The finite flip of a $`b\times n`$ matrix $`B`$ is $`f_f(B)=\kappa(\bar B)^{\mathsf T}`$. Thus $`f_f(e_{\bar S}B)=e_S f_f(B)`$ and $`f_f(e_{S\cup\bar S}B)=e_{S\cup\bar S} f_f(B)`$. Moreover,

```math
a_0F(f_f(B))=
a_0\Psi\bigl((\pi_S(\bar B))^{\mathsf T}(\tau I_b)\bigr)
=\Psi\bigl((\pi_S(\bar B))^{\mathsf T}\bigr),
```

where $`\pi_S`$ is applied entrywise. For the local datum ([Local datum in the adelic Weil model of a Hom space](../definitions/grh_local_datum.md)), transport the named vacuum vector from $`S`$ to $`\bar S`$ by the naming transport result. Then use [Compatibility of the naming map with complex scalar multiplication](grh_smul_name.md) and [Semilinear transport intertwines the integrated Heisenberg actions](grh_std_map_integrated.md). This gives

```math
D_{W,U^-}(y^-,\Psi\circ\mathsf T;\pi_S^c)=a_0 f_*D_0,\qquad
D_0=D_{U,W}(y,\Psi;\pi_S),
```

where $`f_*`$ is the transport of data along $`f`$.

The frame identity $`x_{U^-}=\overline{\mathfrak f(\kappa,1)}\,x_U`$ comes from [Opposite Hermitian space with its adelic point](../definitions/grh_flip_space.md). It allows the auxiliary group element in [Flipping the two spaces in the adelic theta kernel](grh_exists_pair_theta_flip.md) to be the identity. Fix the second input character to be $`\gamma`$, so the lemma supplies a scalar $`d`$ of modulus one before the choice of datum or group elements. Take the first input character also to be $`\gamma`$. For $`h\in G(E,u)`$ let $`h^-\in G(E,-u)`$ have the same adelic matrix, as in [Adelic unitary group isomorphism under reversal of all signs](../definitions/grh_g_neg.md). The flip yields

```math
\theta^{W,U^-}_{\gamma^{-1}\upsilon_1^{|n|},\,\gamma^{-1}\upsilon_1^{|b|}}
(f_*D_0;g,h^-)=d\,\theta^{U,W}_{\gamma,\gamma}(D_0;h,g).
```

The first character on the left equals $`\gamma'`$. Replacing the second by $`\upsilon_1^{|b|}`$ multiplies the kernel by $`\gamma(\det g)^{-1}`$, because the twist for the ordered characters $`(a,b)`$ is $`a(\det h^-)b(\det g)^{-1}`$ in [Determinant-twisted Weil representation on the Hom space](../definitions/grh_pair_weil.md). Inserting the datum identity multiplies by $`a_0`$ by linearity of the kernel of [Definition A.261](../definitions/grh_pair_theta.md).

The matrix identification $`h\mapsto h^-`$ identifies the rational subgroups ([Image of the Rational Unitary Group in Adelic Coordinates](../definitions/grh_space_gamma.md)). The rational forms $`J_U`$ and $`-J_U`$ have the same isometry group, and conjugation into adelic coordinates by $`x_U`$ agrees with conjugation by $`x_{U^-}`$ because their ratio is a scalar matrix. At every infinite place, the identity map of the two unitary matrix groups preserves the compact-dual Haar measure in Cayley coordinates ([Cayley-chart measure on the unitary group of a Hermitian involution](../definitions/grh_haar_u.md)) by [Cayley measure change of frame](grh_measure_preserving_haar_u.md) with both matrices equal to the identity and scalar $`-1`$. The finite group and its lattice-normalized measure are the same. In the common matrix realization the cutoff predicate uses the same subgroup with counting measure and the same action. Its chosen cutoff and the ambient measure therefore agree, giving equality of the cutoff-weighted measures of [Definition A.155](../definitions/grh_space_quot_measure.md). This is also the integral comparison in [Automorphic forms and quotient integrals under reversal of signs](grh_is_form_neg_iff_and_integral_neg.md), with its rational-subgroup hypothesis established above. Integrating and pulling out the constants gives

```math
T_\Psi(g)=\gamma(\det g)^{-1}a_0d
\int_{G(E,u)}\theta^{U,W}_{\gamma,\gamma}(D_0;h,g)\,d\mu_U^{\mathrm{quot}}(h).
```

These operations respect the convention for nonintegrable functions, since the change of variables preserves the measure and multiplication by a nonzero constant preserves integrability. The same character formula gives

```math
L_\Phi(g)=\gamma(\det g)^{-1}
I^{W,V}_{\gamma,1}\bigl(D_{W,V}(v,\Phi;\pi_S);g\bigr).
```

Cancel the nonzero factor $`\gamma(\det g)^{-1}`$ in $`L_\Phi=c_0T_\Psi`$ and take $`c=c_0a_0d`$. The scalars $`a_0,d`$ are fixed for $`\mathfrak c`$ before $`\Phi,\Psi,g`$ and have modulus one, so $`C|c|^2=C|c_0|^2`$. This gives both conclusions with the same $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/EqualRankValue.lean#L97-L141)

```lean
/-- Exchange with implicit constant: let rk W = rk U + rk V be even, W₁ = ℍ ⊕ X be W plus
adapted planes, signs add, z, y rapid. For some real C and rapid v, each tame ν has c with I
= cI′ on partners (Ψ locally constant) and C|c|² = Π(rk V − rk W/2)·`equalRankThetaRatio`(W₁, z);
I, I′ are the theta integrals over [U(V)], [U(U)], and Π = `lValueProdInt`. -/
lemma exchange_of_partners {E} [Field E] [CMType E] [WeilData E] {n m r p b} [Fintype n] [Fintype m]
    [Fintype r] [Fintype p] [Fintype b] {s s' t u} {W : Space E n s} {X : Space E m s'} (U : Space E
    b u) μ [Nonempty p] (A : (hypSum Unit X).Splitting W p) [IsBaseAdapted A] (V : Space E r t) (σ :
  b ⊕ r ≃ n) {z y} (r₁ : IsRapidDatum z) (hy : IsRapidDatum y) (hs : 1 + negCount s' = card p +
  negCount t + negCount u := by simp) (hn : 2 ∣ card n := by simp) : ∃ C v, IsRapidDatum v ∧ ∀ 𝔠 :
  SplitTameChar E μ, let γ := rankTwist 𝔠.ν⁻¹ n; ∃ c, C * ‖c‖ ^ 2 = lValueProdInt 𝔠 (card r - card
    n / 2) * equalRankThetaRatio (hypSum Unit X) 𝔠 z ∧ ∀ Φ Ψ, IsLocallyConstant Ψ → IsPartner
    SemilocalField.O σ 𝔠.χ Φ Ψ → ∀ g, thetaIntegral W V γ 1 (localDatum W V v Φ 𝔠.readsAt) g =
    c * ∫ h, pairTheta U W γ γ (localDatum U W y Ψ 𝔠.readsAt) (h, g) ∂U.quotMeasure := by
  let f := flipCoords (E := E) (s := s) star_normNegOne_mul_self (t := u) rfl
  have : IsRapidDatum
    (f.realMap y) := by simpa [IsRapidDatum, weightedNorm, enorm, fun x ↦ (eq_of_forall_ge_iff (by
    simp [f, flipCoords, starCoordEquiv, ↓pi_nnnorm_le_iff, nnnorm]; tauto) : ‖f.realEquiv
    x‖₊ = ‖x‖₊), ← (Heisenberg.IsVacuum.measurePreserving_equiv (realHeis 1) (realHeis 1)
    f.vac_realEquiv).lintegral_comp_emb f.realEquiv.measurableEmbedding] using! hy
  obtain ⟨_, w, a, e, -⟩ := exists_rapid_with_realSlice A.symm _ _ (u_smooth _) this
    (u_compact_support _) u_nonneg 0 ((u_support _).ge (by simp))
  obtain ⟨⟨x, u, rfl, H⟩, _, k⟩ := exists_stdExchange_top (removePlanes ..) (removePlanes _ X)
    (flipSpace U) (.symm (.sumAssoc ..)) (by grind [A.card_eq]) μ a r₁, id hn
  choose rv _ C c _ K using e ▸ slice_zero_comp _ _ (removePlanes ..).symm A u ▸
    (exists_stdExchange_removing_planes _ _ _ μ 0 0 V σ _
    (by simp; grind [negCount_neg_add]) hn).choose_spec.1 _ _ H
  refine ⟨C, _, rv, fun 𝔠 ↦ ?_⟩
  let t := normNegOne.map ((evalPlaces 𝔠.S).restrict _ _ evalPlaces_mem_O).1
  obtain ⟨⟨d, _, H⟩, r, _, 𝒟, h, R⟩ := exists_pairTheta_flip star_normNegOne_mul_self rfl U W
    (flipSpace U) 1 (by simp [flipSpace, ← ext_iff]) _, 𝔠.readsAt,
    exists_isEquivariantLift W V (flipSpace U) 𝔠 σ hn rv this (c 𝔠)
  use c 𝔠 * 𝔠.χ t ^ card b * d, by simp [*, TameLocalChar.norm_eq_one, isIntegralUnit_iff_isUnit.2],
    fun Φ Ψ m P g ↦ ?_
  rw [mul_assoc, ← integral_const_mul, ← funext fun l ↦ H _ _ l _ l.neg (by simp)]
  have : localDatum W (flipSpace U) (f.realMap y) (Ψ ·ᵀ) r.star =
    𝔠.χ t ^ card b • f.map (localDatum U W y Ψ r) := by
    rw [map_integrated, map_name _ _ _ r.1 r.star.1 (hΨ :=
      r.isSchwartzBruhat (h.le_schwartzBruhat (R m P).1)), ← map_smul, Space.smul_name]
    congr!; dsimp; rw [← P.right_mul _ ⟨.scalar _ t, rfl⟩, mul_comm]; congr
    all_goals (try unfold f flipCoords starCoordEquiv); simp [vecToMat, funext_iff, mul_left_comm,
      star_idem, starRingEnd_apply, Set.conjClosure, ← ext_iff, field, t]
  convert congr((rankTwist 𝔠.ν⁻¹ n).1 g.det * $(sub_eq_zero.1
    ((R m P).2.symm.trans ((isPrimitiveMatrix_firstCols σ (one_mem _)).rec fun j ⟨s, i, e⟩ ↦
    (partner_mem_of_stdColDatum h.comp_mul_mem_ker (inf_le_left.trans h.le_schwartzBruhat) m P ((R
    (stdColDatum_mem_schwartzBruhat _ i).1 (isPartner_stdRowDatum_stdColDatum σ i)).imp_right
    (by simp [*])) j i e 1 (by simp) _).2)))
    g) using 1 <;> simp [thetaIntegral, isForm_neg_iff_and_integral_neg U (flipSpace U), pairTheta,
    pairWeil, rankTwist, ↓this, *, ← integral_const_mul]
  repeat congr with <;> field
```
