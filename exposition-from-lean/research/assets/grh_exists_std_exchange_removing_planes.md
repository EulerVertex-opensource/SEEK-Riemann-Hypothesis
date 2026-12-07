---
type: lemma
title: "Descent of standard exchange by removing hyperbolic planes"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_base_adapted_reindex, grh_exists_is_base_adapted, grh_exists_constant_term_theta_large, grh_is_rapid_datum_slice, grh_is_adapted_hom_source, grh_surj_on_cone_integral_det_vectors, grh_theta_large_move, grh_rank_twist_eq_mul_of_splitting, grh_slice_zero_congr, grh_std_col_datum_mem_schwartz_bruhat, grh_integral_theta_integral_line_radical, grh_exists_splitting, grh_const_term_at_smul_k, grh_name_eq_zero_of_invariant, grh_coord_matrix_mul_ne_zero, grh_integrated_name, grh_exists_is_base_adapted_stage, grh_slice_zero_comp, grh_gap_is_target_bounded, grh_integrable_cone_integrand, grh_blocks_spec, grh_source_term_local_datum, grh_reads_at_is_schwartz_bruhat, grh_reads_at_star, grh_const_term_at_zero, grh_local_char_apply_of_is_unit, grh_is_unit_iff_residue_at_ne_zero, grh_gap_source_term_levi, grh_zero_term_rho_k_adelic, grh_is_ortho_integral_hyp_space]
uses_definitions: [grh_space_2, grh_std_exchange, grh_real_slice, grh_det_vectors, grh_vacuum_factor, grh_adapted_frame, grh_theta_small, grh_scale_idele, grh_std_form_2, grh_pair_weil, grh_mat_to_vec, grh_vec_to_mat, grh_dual_frame, grh_g_mat, grh_line_term, grh_std_col_datum, grh_pair_theta, grh_hyp_sum, grh_remove_planes, grh_weil_data, grh_split_tame_char, grh_det_vector_fn, grh_l_value_prod_int, grh_is_rapid_datum, grh_cone_integrand, grh_std_row_datum, grh_radical_measure, grh_splitting_levi, grh_const_term_at, grh_hyp_signs, grh_neg_count, grh_formalization_conventions, grh_hyp_space, grh_is_base_adapted, grh_splitting_comp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_stdExchange_removing_planes"
  module: "New.Exchange.EqualRankValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/EqualRankValue.lean"
  lines: "44-87"
  statement_hash: "b6e97d6535d6"
  proof_hash: "877ef02b3e7e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places. Let $`n,n',r,r',p,b`$ be finite index sets with $`p\ne\varnothing`$, and let $`s,s',t,t',u`$ be sign functions on $`n,n',r,r',b`$, respectively, with values in $`\{1,-1\}`$. Write $`\#a^{-1}(-1)`$ for the number of negative signs of a sign function $`a`$.

Let $`W,W',U,V'`$ be pointed Hermitian spaces over $`E`$ with index sets and signs $`(n,s),(n',s'),(b,u),(r',t')`$, respectively. A pointed space carries an adelic frame in which its form is $`\mathrm{diag}(a)`$ at each infinite place and the identity at the finite places, where $`a`$ is its sign function. Let $`A`$ be an adapted splitting of $`W'`$ over $`W`$ with hyperbolic planes indexed by $`p`$. Thus the splitting gives two mutually dual isotropic frames and an orthogonal isometric embedding of $`W`$. In the given adelic coordinates the combined frame is orthonormal for the usual positive definite inner product at each infinite place and integral at every finite place.

Fix $`\mu:V_E^\infty\to\mathbb Z`$, a real-valued function $`\ell`$ on the [split tame characters](../definitions/grh_split_tame_char.md) $`\mathfrak c`$ of weight $`\mu`$, $`k\in\mathbb N`$, and $`j:V_E^\infty\to\mathbb N`$. Let $`V`$ be a pointed Hermitian space with index set and signs $`(r,t)`$, and let $`\sigma:b\sqcup r\overset{\sim}{\to}n`$ and $`\sigma':b\sqcup r'\overset{\sim}{\to}n'`$ be bijections. Assume $`\#t'^{-1}(-1)=|p|+\#t^{-1}(-1)`$ and $`2\mid |n|`$.

Write $`\mathcal F_{a,d}`$ for the pair Fock space with signs $`d(i)a(h)`$ on the target–source coordinate pairs $`(i,h)`$, repeated at each infinite place. Let $`S_A=S_{A,U}(0):\mathcal F_{s',u}\to\mathcal F_{s,u}`$ be the [archimedean slice](../definitions/grh_real_slice.md), evaluation at zero in the archimedean mixed model of the induced splitting on $`\mathrm{Hom}(W',U)`$. There exists a function $`f:\mathcal F_{s',t'}\to\mathcal F_{s,t}`$ such that, for every $`x\in\mathcal F_{s',t'}`$ and $`y\in\mathcal F_{s',u}`$,

```math
(x,y)\ \text{is a standard exchange for }(W',V',U;\sigma',\ell)
\quad\Longrightarrow\quad
(f(x),S_Ay)\ \text{is a standard exchange for }(W,V,U;\sigma,\ell),
```

with weight $`\mu`$ in both, in the sense of [standard exchanges](../definitions/grh_std_exchange.md). The same $`f`$ has the following conditional property. If

```math
|n|=2\bigl(k+\#s^{-1}(-1)\bigr),\qquad |n'|=2\bigl(k+\#s'^{-1}(-1)\bigr),\qquad \mu(w)=k+j(w)\quad(w\in V_E^\infty),
```

where the last equality is in $`\mathbb Z`$, then every vector in the set $`\mathcal V^{\det}_{k,j}\subseteq\mathcal F_{s,t}`$ of [determinant vectors](../definitions/grh_det_vectors.md) is $`f(x)`$ for some $`x\in\mathcal V^{\det}_{k,j}\subseteq\mathcal F_{s',t'}`$. In each pair Fock space this set consists of the rapid vectors that agree pointwise with the corresponding [determinant vector function](../definitions/grh_det_vector_fn.md) $`f^{\det}_{k,j,c,F}`$ for some complex constant and some adelic matrix with rows indexed by the source and columns by the target.

## Proof

Put $`d=|p|`$, $`N=|n|`$, $`N'=|n'|`$, $`R=|r|`$, and $`R'=|r'|`$. The splitting and the two bijections give

```math
N'=N+2d,\qquad N=|b|+R,\qquad N'=|b|+R',\qquad R'=R+2d.
```

For a split tame character $`\mathfrak c`$ of weight $`\mu`$ write $`\Pi_{\mathfrak c}(m)`$ for the [integer-indexed normalization](../definitions/grh_l_value_prod_int.md). Here $`m`$ is an integer and the defining quotient uses item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). In a standard exchange, both data are rapid, and there is a real constant $`D`$ such that for each $`\mathfrak c`$ there is a complex $`c`$ with two properties. The large theta integral equals $`c`$ times the small theta integral on every standard pair of finite data. Also, $`D|c|^2`$ equals $`\Pi_{\mathfrak c}`$ evaluated at the large target rank minus half the source rank, times $`\ell(\mathfrak c)`$. The source ranks used below are even, so their halves are integers. [Rapidity](../definitions/grh_is_rapid_datum.md) here means finiteness of every weighted Fock norm.

Proceed by strong induction on $`d`$. Nonemptiness excludes $`d=0`$. Suppose first that $`d=1`$. By [the reindexing of base-adapted splittings](grh_exists_is_base_adapted_reindex.md), we may index the single hyperbolic plane by a singleton. That result preserves the isotropic frame $`k_A`$ up to relabeling and preserves the embedding of $`W`$. By [the congruence property of slices at zero](grh_slice_zero_congr.md), it preserves $`S_A`$. By [the existence of base-adapted splittings](grh_exists_is_base_adapted.md) applied to $`V`$, there is a pointed space $`V_1`$ with index set $`r'`$ and signs $`t'`$, and an adapted one-plane splitting $`X`$ of $`V_1`$ over $`V`$. Its existence uses $`R'=R+2`$ and $`\#t'^{-1}(-1)=1+\#t^{-1}(-1)`$.

Apply [the constant term of the large theta integral](grh_exists_constant_term_theta_large.md) to $`A,X,\sigma',\sigma`$, using the evenness of $`N`$. It gives a Boolean $`\beta`$, a real $`z_0\ge 1`$, and a real $`C_0`$, all chosen before the split tame character. Define $`f(x)`$ to be the integral of the [cone integrand](../definitions/grh_cone_integrand.md) $`F^{\mathrm{cone}}_{\beta,z_0}(x;\cdot)`$, with $`A,X,\mu`$ fixed, over $`K_\infty K_0\times(\mathbb C^{V_E^\infty})^\times`$ with the product of the two Haar measures in that result, where $`K_\infty K_0`$ is the maximal compact subgroup for $`t'`$. This defines a function on the whole Fock space, using the Bochner integral with item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). For rapid $`x`$, [the integrability of the cone integrand](grh_integrable_cone_integrand.md) gives integrability and rapidity of $`f(x)`$. [The rapidity of slices](grh_is_rapid_datum_slice.md) gives rapidity of $`S_Ay`$ whenever $`y`$ is rapid. Under the stated rank and weight equalities, [the surjectivity of the cone integral onto determinant vectors](grh_surj_on_cone_integral_det_vectors.md) gives precisely the required determinant-vector preimages. In this step its rank hypothesis is the equality for $`N'`$, and the weight equality identifies its cone integrand with the one defining $`f`$.

To prove the exchange implication, assume the upper exchange and choose its real constant $`D`$. Set $`e=R-N/2`$, so that $`R'-N'/2=e+1`$. For the remainder of this step fix a character $`\mathfrak c`$, and let $`c`$ be its coefficient from that upper exchange. Let $`S_{\mathfrak c}`$ be the place set of $`\mathfrak c`$, let $`F=\prod_{w\in S_{\mathfrak c}}E_w`$, let $`O=\prod_{w\in S_{\mathfrak c}}\mathcal O_w`$, let $`\chi`$ be the local character of $`\mathfrak c`$, and let $`\pi_+`$ read the finite adelic components in $`S_{\mathfrak c}`$. Write $`\pi_-(a)=\pi_+(\bar a)`$. The source of these reads is the finite adele ring, and their target is $`F`$.

Let $`I'_+`$ be the middle inverse block of the [integral frame](../definitions/grh_adapted_frame.md) $`\mathrm{fr}^{\pi_+}_A`$. For any integral $`b\times n`$ matrix $`Z`$ over $`F`$, put $`Z'=ZI'_+`$. This is integral by [the block identities of an integral frame](grh_blocks_spec.md) and the integrality of products. At the lower level use the [row datum](../definitions/grh_std_row_datum.md) $`\phi^{\mathrm{row}}_{\chi,Z}`$ for $`\sigma`$ and the [column datum](../definitions/grh_std_col_datum.md) $`\phi^{\mathrm{col}}_{\chi,Z}`$. At the upper level use the same constructions with $`\sigma'`$ and $`Z'`$. Write $`L,L'`$ for the resulting large theta integrals with real data $`f(x),x`$, and $`T,T'`$ for the small theta integrals with real data $`S_Ay,y`$, respectively. The upper pair for $`L'`$ uses $`V'`$. Let $`L'_1`$ denote the same large integral with $`V_1`$ in place of $`V'`$. Since these spaces have the same indices and signs, [the transformation of large theta integrals under moving](grh_theta_large_move.md) with the identity changes $`L'_1`$ to $`aL'`$ for a norm-one complex multiplier $`a`$ depending on $`\mathfrak c`$. Write $`\mathcal C_A`$ for integration along the line radical against the [radical measure](../definitions/grh_radical_measure.md) $`\nu^{\mathrm{rad}}`$, evaluated at the [Levi element](../definitions/grh_splitting_levi.md) $`m_A(1,g)`$ for $`g\in G(E,s)`$. The large-side constant-term theorem at this Levi element gives a nonzero $`\gamma\in\mathbb C`$ such that

```math
\mathcal C_A L'_1=\gamma L,\qquad
|\gamma|^2\Pi_{\mathfrak c}(e)=C_0\Pi_{\mathfrak c}(e+1).
```

We compute the small-side constant term. Let $`v_0`$ be the nonzero [vacuum factor](../definitions/grh_vacuum_factor.md) $`c_D`$ for the [adapted splitting induced](grh_is_adapted_hom_source.md) on $`\mathrm{Hom}(A,U)`$. Let $`K_-,I_-`$ be the first and middle column blocks of $`\mathrm{fr}^{\pi_-}_A`$. The formula for the complement coordinate $`\tilde\iota^\vee`$ gives $`I'_+=I_-^{\mathsf T}`$, because the standard forms at the finite adeles are identities. Thus for every $`b\times n'`$ matrix $`M`$ over $`F`$,

```math
Z'M^{\mathsf T}=Z(MI_-)^{\mathsf T}.
```

Write $`S=S_{\mathfrak c}`$ and $`k_w`$ for the residue field at $`w`$. Componentwise reduction $`\rho:O\to\kappa_S=\prod_{w\in S}k_w`$ is onto since each residue map is onto. Its kernel is $`\varpi O`$, where $`\varpi=(\varpi_w)_{w\in S}`$ is the tuple of local uniformizers. On the units of this finite ring put $`\eta(v)=\prod_{w\in S}\psi_w(v_w)^{-1}`$, and extend $`\eta`$ by zero on nonunits. For $`u\in O^\times`$, the [unit-value formula](grh_local_char_apply_of_is_unit.md) at twist exponent zero gives $`\chi(u)=\prod_{w\in S}\psi_w(\rho(u)_w)`$. Indeed, if $`\iota_S(u)`$ extends $`u`$ by $`1`$ off $`S`$, the norm-one idele $`\iota_S(u)/\overline{\iota_S(u)}`$ has infinite components $`1`$ and integral finite components. Its component at $`w\in S`$ is $`u_w`$ because $`S\cap\bar S=\varnothing`$, and the residue characters are trivial off $`S`$. Thus the weight law gives this product. For a nonunit of $`O`$, some residue component vanishes by the [unit criterion](grh_is_unit_iff_residue_at_ne_zero.md). Hence on all of $`O`$ the reciprocal of $`\chi`$ on integral units, extended by zero, is $`\eta\circ\rho`$.

To check primitivity, take $`0\ne a\in\kappa_S`$ and choose $`w`$ with $`a_w\ne0`$. Since $`\psi_w`$ is nontrivial, choose $`x\in k_w^\times`$ with $`\psi_w(x)\ne1`$. Let $`c\in\kappa_S`$ have component $`(x-1)/a_w`$ at $`w`$ and zero elsewhere. Then $`1+ca`$ has component $`x`$ at $`w`$ and $`1`$ elsewhere, so $`\eta(1+ca)=\psi_w(x)^{-1}\notin\{0,1\}`$. This proves tameness of $`\chi`$. Since $`Z`$ and $`Z'`$ are integral, [the standard column datum lemma](grh_std_col_datum_mem_schwartz_bruhat.md) applies to both. After transposing the variables, both functions are Schwartz–Bruhat and vanish wherever the transpose has no left inverse.

In the notation of [the source coefficient of a local datum](grh_source_term_local_datum.md), use the function $`G(B\mid Y)=(\chi^{-1}\mathbf 1_{O^\times})(\det(ZY^{\mathsf T}))`$, with $`\chi^{-1}\mathbf 1_{O^\times}`$ the inverse character on integral units, where $`B`$ is the block with one column and $`Y`$ is the block with $`n`$ columns. The upper finite datum is $`\Phi'(M)=\phi^{\mathrm{col}}_{\chi,Z'}(M^{\mathsf T})`$. The displayed identity and the integrality indicator in $`\phi^{\mathrm{col}}`$ show that $`\Phi'(M)`$ is the integral-frame datum obtained using $`G`$ on the blocks $`(MK_-\mid MI_-)`$. This equality holds for all $`M`$, hence also on every fiber of $`M\mapsto MK_-`$. That result gives the following description of the source coefficient of the upper local datum at any adelic $`b\times 1`$ column $`P`$. Its lower finite datum, read via $`\pi_-`$, is

```math
\Phi(Y)=\phi^{\mathrm{col}}_{\chi,Z}(Y^{\mathsf T}).
```

Indeed, $`G`$ ignores the first block. The lower real datum is the slice of $`y`$ at $`\xi_{\mathcal W}^{-1}P`$, where $`\xi_{\mathcal W}`$ is the [scaling idele](../definitions/grh_scale_idele.md) of the Weil data. The scalar is $`v_0`$ if the finite part of $`\xi_{\mathcal W}^{-1}P`$ is integral, and zero otherwise. At $`P=0`$ this is exactly $`v_0`$ times the local datum with real part $`S_Ay`$ and finite part $`\Phi`$.

Since $`y`$ is rapid and $`\Phi'`$ has the Schwartz–Bruhat and support properties just proved, [the upper local datum is bounded in the target variable](grh_gap_is_target_bounded.md). Consequently [the integral of a theta integral along the line radical](grh_integral_theta_integral_line_radical.md) expresses $`\mathcal C_A T'(g)`$ as the quotient integral over the adelic unitary group of $`U`$ of the sum of the [contributions](../definitions/grh_const_term_at.md) $`\mathrm{CT}_A(\eta,\cdot)`$ indexed by rational columns $`\eta\in E^b`$. The Weil action inside this sum is at $`(m_A(1,g),h)`$, with $`h`$ the variable in that quotient integral. A nonisotropic column contributes zero by the definition of $`\mathrm{CT}_A`$.

Fix $`h`$ and a nonzero isotropic column $`\eta`$. Regard it as a one-column matrix. It has a left inverse over $`E`$, so [the existence of a splitting with a given isotropic frame](grh_exists_splitting.md) gives a one-plane splitting $`X_\eta`$ of $`U`$ over a pointed space $`U_0`$, with $`k`$-frame $`\eta`$. By [the scaling rule for constant-term contributions](grh_const_term_at_smul_k.md) with scalar $`1`$, its contribution is the theta functional on $`\mathrm{Hom}(W,U_0)`$ applied after the source coefficient at $`k_{\mathbb A}(X_\eta)`$ and the target zero term from $`X_\eta`$. By [the comparison of rank twists across a splitting](grh_rank_twist_eq_mul_of_splitting.md) the first upper small-side character is the lower first character multiplied by $`\upsilon_{U(1)}`$. Thus the [Levi transformation rule for source coefficients](grh_gap_source_term_levi.md) with line component $`1`$ moves the Weil action past the source coefficient, replacing the column by $`P=h^{-1}k_{\mathbb A}(X_\eta)`$ and leaving the lower small-side Weil action at $`(g,h)`$. Its second character remains $`\upsilon_{U(1)}^{|b|}`$.

Let $`\Lambda`$ be the functional on the lower adelic data space obtained by applying that lower Weil action, then the target zero term, then the theta functional. For every adelic row $`B`$ indexed by $`n`$, $`\Lambda`$ is invariant under Heisenberg translation by the matrix $`PB\varepsilon_W`$, where $`\varepsilon_W=J_{s,\mathbb A}`$ is the [standard adelic sign form](../definitions/grh_std_form_2.md). To see this, the transport of Heisenberg translations through the Weil action transports the translation through the Weil action, where the translated matrix becomes $`k_{\mathbb A}(X_\eta)B\varepsilon_Wg^{-1}`$. The translating matrices along the target zero term’s isotropic frame are exactly of the form $`k_{\mathbb A}(X_\eta)D_1x_W^\vee`$, with $`x_W^\vee`$ the [dual frame](../definitions/grh_dual_frame.md), by the description of the isotropic frame of the target zero term and the identity relating Kronecker products and matrix vectorization. Take $`D_1=B\varepsilon_W g^{-1}(x_W^\vee)^{-1}`$. The resulting translation acts trivially after the zero term by [invariance along the isotropic frame](grh_zero_term_rho_k_adelic.md).

The finite function $`\Psi(Y)=\Phi(\pi_-(Y))`$ on finite adelic matrices is Schwartz–Bruhat above the conjugate of $`S_{\mathfrak c}`$ by [the Schwartz–Bruhat property of read functions](grh_reads_at_is_schwartz_bruhat.md). This set is disjoint from its conjugate by [the reading property at conjugate places](grh_reads_at_star.md). If $`\Psi(Y)\ne0`$, then $`\det(Z\pi_-(Y)^{\mathsf T})`$ is a unit of $`O`$, so $`\pi_-(Y)^{\mathsf T}`$ has the left inverse $`(Z\pi_-(Y)^{\mathsf T})^{-1}Z`$. As $`S_{\mathfrak c}`$ is nonempty, $`F`$ is nontrivial. Apply [the nonvanishing of coordinate matrix products](grh_coord_matrix_mul_ne_zero.md) to $`U,h,\eta`$, with the right-hand general linear matrix equal to the identity. It gives $`P_f^*Y\ne0`$, where the subscript denotes the finite part. These are the invariance and support hypotheses of [the vanishing of invariant functionals on named vectors](grh_name_eq_zero_of_invariant.md), with matrices $`P`$ and $`1_n`$. Hence $`\Lambda`$ annihilates the output of the operator named by $`\Psi`$. The lower local datum from the source coefficient is in this image, because [the compatibility of integration with naming](grh_integrated_name.md) commutes its integration against the real datum with the finite name operator. The contribution of $`\eta`$ is therefore zero.

Only the zero column survives, so the sum reduces to its zero term. By [the zero-column contribution formula](grh_const_term_at_zero.md), this contribution is the theta functional after the zero source coefficient. Apply the same Levi rule at column zero and line component $`1`$, and use the zero-column local datum computed above. The quotient integral is then exactly $`v_0T(g)`$. This proves $`\mathcal C_A T'=v_0T`$.

The upper exchange gives $`L'=cT'`$. Integrating this equality along the radical and using the two constant-term formulas gives $`\gamma L=acv_0T`$. The lower coefficient is therefore $`\widetilde c=acv_0/\gamma`$. This coefficient works for every integral $`Z`$ and every $`g`$, since $`a,c,\gamma`$ were chosen independently of them. Use the real constant $`\widetilde D=DC_0/|v_0|^2`$ for the lower exchange. The upper norm identity and the large-side relation imply

```math
\widetilde D|\widetilde c|^2
=\frac{C_0D|c|^2}{|\gamma|^2}
=\frac{C_0\Pi_{\mathfrak c}(e+1)}{|\gamma|^2}\,\ell(\mathfrak c)
=\Pi_{\mathfrak c}(e)\ell(\mathfrak c).
```

The divisions use $`v_0\ne0`$ and $`\gamma\ne0`$. This proves the one-plane case with one constant $`\widetilde D`$ for all characters.

Now suppose $`d\ge2`$. Let $`p_1`$ be a finite set of size $`d-1`$ and $`q`$ a singleton, and choose a bijection $`e:p_1\sqcup q\overset{\sim}{\to}p`$. Let $`W_1=\mathbb H_q\oplus W`$ be the [orthogonal sum](../definitions/grh_hyp_sum.md) of the one-plane [hyperbolic space](../definitions/grh_hyp_space.md) $`\mathbb H_q`$ and $`W`$, and let $`A_1=s^{\mathrm{taut}}_{q,W}`$ be its [tautological splitting](../definitions/grh_remove_planes.md) over $`W`$. The adelic frame of $`W_1`$ is $`\mathrm{diag}(x_{\mathbb H_q},x_W)`$, where $`x_{\mathbb H_q}`$ and $`x_W`$ are the adelic frames of $`\mathbb H_q`$ and $`W`$. Since the rational blocks $`\ell_{A_1},k_{A_1},i_{A_1}`$ are the coordinate inclusions of the three summands of $`(q\sqcup q)\sqcup n`$, the full adelic frame of $`A_1`$ in standard coordinates is

```math
F_1=\bigl[x_{W_1}^{-1}(\ell_{A_1})_{\mathbb A}\mid x_{W_1}^{-1}(k_{A_1})_{\mathbb A}\mid x_{W_1}^{-1}(i_{A_1})_{\mathbb A}x_W\bigr]=\mathrm{diag}(x_{\mathbb H_q}^{-1},I_n).
```

By [archimedean unitarity and finite integrality of the hyperbolic frame and its inverse](grh_is_ortho_integral_hyp_space.md), $`x_{\mathbb H_q}^{-1}`$ has orthonormal columns at every infinite place and integral entries at every finite place, and $`I_n`$ has both properties as well; hence $`F_1`$ has orthonormal columns at every infinite place and integral finite entries, so $`A_1`$ is [base-adapted](../definitions/grh_is_base_adapted.md). By [the staging of base-adapted splittings](grh_exists_is_base_adapted_stage.md) applied to $`A`$ and $`e`$, there is a base-adapted splitting $`A_2`$ of $`W'`$ over $`W_1`$ indexed by $`p_1`$ such that the [composite splitting](../definitions/grh_splitting_comp.md) $`A_2\circ A_1`$ satisfies $`k_{A_2\circ A_1}(a,u)=k_A(a,e(u))`$ for all $`a\in n'`$ and $`u\in p_1\sqcup q`$, and $`i_{A_2\circ A_1}=i_A`$. Let $`V_1=\mathbb H_q\oplus V`$ be the orthogonal sum of one hyperbolic plane and $`V`$. The middle source and target have ranks $`N+2`$ and $`R+2`$, and their negative counts are $`\#s^{-1}(-1)+1`$ and $`\#t^{-1}(-1)+1`$ by the [signs of the hyperbolic space](../definitions/grh_hyp_signs.md) $`s_q^{\pm}`$ and the negative count of a sum. In particular a bijection $`\tau:b\sqcup\mathrm{ind}(V_1)\to\mathrm{ind}(W_1)`$ exists, since $`N=|b|+R`$.

The middle source rank $`N+2`$ is even, and both $`p_1`$ and $`q`$ are nonempty with sizes $`d-1< d`$ and $`1< d`$. The difference in target negative counts is $`d-1`$ from $`V'`$ to $`V_1`$ and $`1`$ from $`V_1`$ to $`V`$. Apply the induction hypothesis first with $`A_2,\sigma',\tau`$ and then with $`A_1,\tau,\sigma`$, keeping $`U,\mu,k,j,\ell`$ fixed. Compose the two maps on the large data. On the small data, [the composition rule for slices at zero](grh_slice_zero_comp.md) applies to the base-adapted splittings $`A_2`$ and $`A_1`$, identifying the successive zero slices with the zero slice for the composite splitting $`A_2\circ A_1`$. To check that $`A_2\circ A_1`$ is base-adapted, write $`F_1=[\tilde\ell_1\mid\tilde k_1\mid\tilde\iota_1]`$ and $`F_2=[\tilde\ell_2\mid\tilde k_2\mid\tilde\iota_2]`$ for the full adelic frames of $`A_1`$ and $`A_2`$ in standard coordinates, where $`\tilde\ell_D=x_{\mathrm{amb}}^{-1}(\ell_D)_{\mathbb A}`$, $`\tilde k_D=x_{\mathrm{amb}}^{-1}(k_D)_{\mathbb A}`$, and $`\tilde\iota_D=x_{\mathrm{amb}}^{-1}(i_D)_{\mathbb A}x_{\mathrm{res}}`$ for a splitting $`D`$ with ambient frame $`x_{\mathrm{amb}}`$ and residual frame $`x_{\mathrm{res}}`$. By the [composition of splittings](../definitions/grh_splitting_comp.md), $`A_2\circ A_1`$ has rational blocks $`\ell_{A_2\circ A_1}=[\ell_{A_2}\mid i_{A_2}\ell_{A_1}]`$, $`k_{A_2\circ A_1}=[k_{A_2}\mid i_{A_2}k_{A_1}]`$, and $`i_{A_2\circ A_1}=i_{A_2}i_{A_1}`$. Converting to standard adelic coordinates cancels the intermediate frame $`x_{W_1}`$ with $`x_{W_1}^{-1}`$ in each product, giving

```math
\tilde\ell_{A_2\circ A_1}=[\tilde\ell_2\mid\tilde\iota_2\tilde\ell_1],\qquad
\tilde k_{A_2\circ A_1}=[\tilde k_2\mid\tilde\iota_2\tilde k_1],\qquad
\tilde\iota_{A_2\circ A_1}=\tilde\iota_2\tilde\iota_1.
```

Thus the product $`F_2B`$, where $`B=\mathrm{diag}(I_{p_1},I_{p_1},F_1)`$, equals $`[\tilde\ell_2\mid\tilde k_2\mid\tilde\iota_2\tilde\ell_1\mid\tilde\iota_2\tilde k_1\mid\tilde\iota_2\tilde\iota_1]`$, and applying the column permutation that groups the two $`\ell`$-blocks together and the two $`k`$-blocks together yields the full adelic frame $`[\tilde\ell_{A_2\circ A_1}\mid\tilde k_{A_2\circ A_1}\mid\tilde\iota_{A_2\circ A_1}]`$ of $`A_2\circ A_1`$. Because $`A_1`$ and $`A_2`$ are base-adapted, both $`F_1`$ and $`F_2`$ have orthonormal columns at every infinite place and entries in $`\widehat{\mathcal O}_E`$ at the finite places, so the block-diagonal matrix $`B`$ has both properties as well. At each infinite place $`w`$, $`(F_{2,w}B_w)^*(F_{2,w}B_w)=B_w^*(F_{2,w}^*F_{2,w})B_w=B_w^*B_w=I`$, and at the finite places each entry of $`F_2B`$ is a finite sum of products of elements of $`\widehat{\mathcal O}_E`$, hence lies in $`\widehat{\mathcal O}_E`$. Permuting columns preserves column orthonormality at every infinite place and entrywise integrality at the finite places, so $`A_2\circ A_1`$ is base-adapted. Applying [the congruence property of slices at zero](grh_slice_zero_congr.md) to the base-adapted splittings $`A`$ and $`A_2\circ A_1`$ with the frame and inclusion identities from staging now identifies $`S_{A_2\circ A_1,U}(0)`$ with $`S_A`$. The two exchange implications therefore give the required implication for the composed map.

Under the outer rank and weight equalities, the middle rank equation also holds, since $`N+2=2(k+\#s^{-1}(-1)+1)`$. Both inductive determinant-vector preimage assertions apply. Given a lower determinant vector, first choose a determinant-vector preimage at the middle level and then a determinant-vector preimage at the upper level. Their images under the composed map give the original vector, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/EqualRankValue.lean#L44-L87)

```lean
/-- Descent: let W′ split adaptedly over W of even rank with |p| ≥ 1 planes, and V′ have |p|
more signs of each kind than V. Some map f carries `StdExchange` for (x, y) to (f x, zero
term of y) and, for matching weights and ranks, every determinant vector is f of one. -/
lemma exists_stdExchange_removing_planes [Nonempty p] μ {ℓ} k j (V : Space E r t) σ σ'
  (hs : negCount t' = card p + negCount t) (hn : 2 ∣ card n) : ∃ f : _ → _,
  (∀ x y, StdExchange W' V' U μ σ' x y ℓ → StdExchange W V U μ σ (f x) (realSlice A U 0 y) ℓ) ∧
  (card n = 2 * (k + negCount s) → card n' = 2 * (k + negCount s') → μ = ((k : ℤ) + j ·) →
  (detVectors k j).SurjOn f (detVectors k j)) := by
  induction' hd : card p using Nat.strongRec with d ih generalizing p n n' r r'
  obtain ⟨e, e', l, _ | _ | d⟩ := card_congr σ, card_congr σ', A.card_eq, d
  simp at hd
  obtain ⟨⟨A, _, hk⟩, V₁, X, _⟩ := exists_isBaseAdapted_reindex A (equivOfCardEq (hd ▸ card_unit)),
    exists_isBaseAdapted Unit V t' (by grind [card_unit, card_sum]) (by bound [card_unit])
  obtain ⟨β, z, h, C, H⟩ := exists_constant_term_thetaLarge A X σ' σ hn μ
  refine ⟨_, fun _ y ⟨_, k, D, R⟩ ↦ ⟨by simp [integrable_coneIntegrand, *],
    isRapidDatum_slice _ _ k, D * C / ‖(vacuumFactor (isAdapted_homSource A U)).1‖ ^ 2, fun 𝔠 ↦ ?_⟩,
    fun _ m a ↦ a ▸ surjOn_cone_integral_detVectors A X β z h m⟩
  obtain ⟨⟨γ, o, _, H⟩, ⟨a, M⟩, c, hc, R⟩ := H 𝔠, thetaLarge_move W' W' V₁ V' 1 1 (by simp) 𝔠, R 𝔠
  use c * vacuumFactor (isAdapted_homSource A U) * a / γ, by simp [field]; grind [card_sum],
    fun z hz ↦ funext fun g ↦ mul_left_cancel₀ o ?_
  have i := hz.mul (adaptedFrame 𝔠.readsAt A).blocks_spec.2.1
  rw [← H (u := 1)] <;> simp [thetaSmall, rankTwist_eq_mul_of_splitting A, field,
    slice_zero_congr _ _ hk, *]
  clear * - hz k i
  obtain ⟨r, m', m⟩ := 𝔠.readsAt.star,
    (stdColDatum_mem_schwartzBruhat 𝔠.χ i).transpose_mem_schwartzBruhat,
    (stdColDatum_mem_schwartzBruhat 𝔠.χ hz).transpose_mem_schwartzBruhat
  have K x := r.sourceTerm_localDatum A U (G :=
    (invOnUnits _ <| det <| z * ·.toCols₂ᵀ)) m' ((WeilData.scaleIdele E)⁻¹ • x) y
    fun _ _ ↦ if_congr forall_comm (by simp [adaptedFrame, iCoord, stdForm]; congr; aesop) rfl
  erw [integral_thetaIntegral_lineRadical A _ _ (r.isTargetBounded k m'), ← integral_const_mul,
    ← integral_const_mul]
  congr with h; erw [tsum_eq_single 0 fun x o ↦ by_contra fun H ↦ ?_, constTermAt_zero]
  swap; obtain ⟨_, _, _, X, _⟩ := exists_splitting U (.of_ne_zero o) (ite_ne_right_iff.1 H).1
  rcases (constTermAt_smul_k A X one_ne_zero (f := ·)), (name_eq_zero_of_invariant r.1 (hΨ :=
    r.isSchwartzBruhat m) (h⁻¹.mat * X.kAdelic) 1 (ℓ := θ _ ∘L (X.homTarget W).zeroTerm ∘L pairWeil
    _ _ · · (g, h)) (fun z f ↦ by simp [← zeroTerm_rho_kAdelic (matToVec (vecToMat z *
    stdForm E s * g⁻¹.mat * W.dualFrame.2)) (pairWeil _ _ _ _ _ f), varrho_pairWeil,
    homTarget_kAdelic, kronecker_mulVec_eq_matToVec, G.mat])
    fun _ ↦ (U.coordMatrix_mul_ne_zero (by aesop) 1 <| m.2.2 ·))
  iterate 2 simp_all [lineTerm, integrated_name, stdColDatum, IsIntMatrix, @forall_comm n,
    mem_O_locProd, A.sourceTerm_levi, pairTheta, field]
  choose B _ k using exists_isBaseAdapted_stage A (finSumFinEquiv.trans (equivFinOfCardEq hd).symm)
  refine' let Y := hypSum (Fin 1) V; (card_eq.1 _).elim fun τ ↦ (ih _ _ V' B Y τ σ' _ _ rfl).elim
    fun f a ↦ (ih _ _ Y (removePlanes _ W) V σ τ _ _ rfl).elim fun g c ↦
      ⟨_, _, fun _ _ _ ↦ .comp (c.2
    ..) (a.2 ..)⟩ <;> simp +contextual [slice_zero_congr U A k, slice_zero_comp, *] at e ⊢ <;> omega
```
