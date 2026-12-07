---
type: lemma
title: "Rapid decay of products with natural forms and holomorphicity of natural forms"
status: draft
source:
  kind: note
depends_on: [grh_fits_params_aux_pair, grh_mul_sum_mem_rapid_of_level, grh_mul_mod_kernel_mem_rapid_of_level, grh_ideal_untwisted_modulus_eq_span, grh_good_forms_mem_rapid_of_level, grh_places_level_modulus, grh_is_adelic_hol_pair_theta, grh_mem_holomorphic_data_of_highest_vector, grh_real_pair_weil_fock_letters, grh_letter_poly_highest_vector_holomorphic, grh_is_pos_first_order_order_w, grh_param_w_lt_of_order_w_lt, grh_coset_kernel_sum_eq_f_natural, grh_principal_level_le_level_of_subgroup, grh_twist_one_spec, grh_exists_is_compact_of_definite, grh_exists_is_compact_finite_part, grh_adelic_cutoff_finite_volume_level, grh_splitting_char_u1_weights, grh_nabla_combination_weyl_gram_over_mul_vec, grh_vec_mul_schur_eq_iff, grh_weyl_gram_mul_schur, grh_schur_map, grh_rank_bounds_card_big_index, grh_varsigma_strict_anti, grh_conj_hol_weight_eq_add_kernel_weight]
uses_definitions: [grh_f_natural, grh_rapid_of_level, grh_space_w, grh_pi_g_bar, grh_is_adelic_hol, grh_order_w, grh_conj_hol_weight, grh_kernel_weight, grh_aux_pair, grh_class_sum, grh_coset_kernel_sum, grh_letter_poly, grh_weyl_rep, grh_row_fixing_level, grh_level_of_subgroup, grh_is_level_2, grh_std_space_2, grh_has_finite_type, grh_std_classes, grh_std_class_sum, grh_level_modulus, grh_data_level_places, grh_untwisted_modulus, grh_big_char, grh_lift_char, grh_data_w, grh_upsilon_u1, grh_has_weight, grh_neg_count, grh_aux_pair_a, grh_mod_kernel_i, grh_mod_kernel, grh_mod_datum, grh_pair_theta, grh_integrated, grh_poly_vector, grh_big_index, grh_conj_weyl_rep, grh_data_twist, grh_fock_letters, grh_highest_vector, grh_holomorphic_data, grh_is_hol_of_weight, grh_line_multiplier, grh_member_index, grh_row_subst, grh_signs_w, grh_staircase_weight, grh_data_2, grh_data_e, grh_fits_params, grh_g, grh_g_inf_2, grh_good_forms, grh_is_pos_first_order, grh_lift_index, grh_modulus_places, grh_parameters_2, grh_params_correspond, grh_principal_level, grh_rapid_functions, grh_real_pair_weil, grh_row_parameter, grh_data_h2, grh_lowest_k_type, grh_af, grh_kf, grh_std_rat_points, grh_carrier_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.mul_fNatural_mem_rapidOfLevel_and_hol"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "169-182"
  statement_hash: "81864f670679"
  proof_hash: "c3bac0f58b9d"
---

## Statement

Let $`P:\mathrm{Parameters}`$, let $`D:\mathrm{Data}(P)`$, let $`j\in J_{\mathrm{lift}}`$, and let

```math
F\in \mathcal F_D^{\mathrm{good}}(W^{(D)}(j)).
```

For every member choice $`i`$ of $`D`$ at $`j`$, a pair consisting of a matrix over the residue ring modulo the ideal underlying $`\mathfrak m_{\mathrm{unt}}(2)`$ and a line choice, as in [Definition A.448](../definitions/grh_f_natural.md), write $`f_i=F^\natural(j,i)`$ for its member function ([Definition A.448](../definitions/grh_f_natural.md)), viewed as a complex-valued function on $`G(E_D,\varepsilon_{\bullet}(j))`$. Then

```math
Ff_i\in R^{\mathrm{lev}}\bigl(W^{(D)}(j),{\overline{\pi_G}}^{\,2}\bigr)
\quad\text{and}\quad
\mathrm{is\,adelically\,holomorphic}\bigl(\mathrm{ord}^{W}_{D,j},\Lambda^{\mathrm{conj}}(j)-\mathrm{kernel\,weight}(j),f_i\bigr).
```

Here $`\mathrm{ord}^{W}_{D,j}`$ is the signed order on the basis of the untwisted auxiliary pair ([Definition A.497](../definitions/grh_order_w.md)), $`F`$ denotes the underlying function of the bundled good form, multiplication is pointwise, and subtraction of weights is pointwise subtraction in $`\mathbb Z`$. The first assertion means that $`Ff_i`$ belongs to the rapid-function space of $`W^{(D)}(j)`$ and is invariant under the finite right action of the principal level subgroup with parameter $`{\overline{\pi_G}}^{2}`$. The second means that, for every $`g\in G(E_D,\varepsilon_{\bullet}(j))`$, the function

```math
x\longmapsto f_i\bigl(g\langle x,1\rangle\bigr),\qquad x\in G_\infty(E_D,\varepsilon_{\bullet}(j)),
```

satisfies $`\mathrm{is\,holomorphic\,of\,weight}`$ with auxiliary sign function identically $`+1`$, order $`\mathrm{ord}^{W}_{D,j}`$, and weight $`\Lambda^{\mathrm{conj}}(j)-\mathrm{kernel\,weight}(j)`$. The signs $`\varepsilon_{\bullet}(j)`$ specify the unitary group, as in [Definition A.246](../definitions/grh_is_adelic_hol.md). All objects retain their bundled definitions. There are no additional hypotheses on $`F`$ or $`i`$.

## Proof

Fix $`i`$, and put $`S=W^{(D)}(j)`$, $`N={\overline{\pi_G}}^{2}`$, and $`O=O_D(1,j)`$. Apply the result “twisted theta forms lie on one line” (Lemma 6.22 of the paper) with the finite index type $`\mathcal I_{\mathrm{car}}`$ and trivial twist. In its matrix factorization take $`u=1`$ and $`w=i_1`$, where $`i_1`$ is the matrix component of $`i`$. The required equality is $`1\cdot i_1=i_1`$. Consequently there is a complex scalar $`c_1`$ such that, identically in $`g`$,

```math
f_i(g)=c_1\,\mathrm{coset\,kernel\,sum}\bigl(O,\mu''(1,j),i_1,\mathrm{inl}\circ\mathrm{inl},\mathrm{line\,multiplier}(1,j,i),g\bigr).
```

No nonvanishing of $`c_1`$ is required.

Expand the $`\mathrm{coset\,kernel\,sum}`$ and its class sum. Let $`T=I_{\bullet}(E_D,\mathcal I''(j))`$ be the standard definite second space ([Definition A.121](../definitions/grh_std_space_2.md)), whose signs are all $`+1`$, let $`G_f`$ be its finite adelic group, and let $`\Gamma_f`$ be the finite adelic image of its rational unitary group ([Definition A.123](../definitions/grh_std_rat_points.md)). The full group is the product of its archimedean group and $`G_f`$. The row-fixing subgroup $`K`$ is the preimage of the row stabilizer under reduction modulo the default level modulus $`\mathfrak m`$ of $`O`$ at exponent $`2`$ in the standard integral subgroup $`K_0`$ ([Definition A.132](../definitions/grh_kf.md)). It contains the kernel of reduction modulo $`\mathfrak m`$, which is the principal congruence subgroup $`K(N)`$ because the ideal of $`\mathfrak m`$ is $`(N)`$, as shown below. As $`N\ne0`$, $`K(N)`$ is open, and $`K`$ is open as a union of its translates. An open subgroup is closed, since its complement is a union of open cosets. Thus $`K`$ is closed in the compact group $`K_0`$, hence compact.

Let $`E^+`$ be the maximal totally real subfield of $`E_D`$, and let $`H=\mathrm U(T)`$ over $`E^+`$. On the underlying $`E^+`$-vector space of $`E_D^{\mathcal I''(j)}`$, the conditions of $`E_D`$-linearity and preservation of the Hermitian form are polynomial equations inside $`\mathrm{GL}_{2|\mathcal I''(j)|}`$, so $`H`$ is a linear algebraic group over the number field $`E^+`$. At each place $`v`$ of $`E^+`$, its matrices with $`g^*g=1`$ have coefficients in $`E_D\otimes_{E^+}E^+_v\simeq\prod_{w\mid v}E_{D,w}`$, with the induced CM involution. At a real place this is the usual compact complex unitary group. At finite places the coefficient identification respects the integral lattices for all but finitely many $`v`$, because an $`E^+`$-basis of $`E_D`$ can be chosen integral and the $`\mathcal O_{E^+}`$-lattice it spans has finite index in $`\mathcal O_{E_D}`$. Hence the local identifications give the topological group identification

```math
H(\mathbb A_{E^+})=H_\infty\times G_f,\qquad H_\infty=\prod_{\tau\mid\infty}U(1_{\mathcal I''(j)})(\mathbb C),
```

where $`\tau`$ runs over the infinite places of $`E_D`$ ([Definition A.98](../definitions/grh_af.md)). Since the frame of $`T`$ is the identity, the diagonal image of $`H(E^+)=\{\gamma\in\mathrm{GL}_{\mathcal I''(j)}(E_D):\gamma^*\gamma=1\}`$ projects onto $`\Gamma_f`$.

Borel's class-number theorem [Borel, *Some finiteness properties of adele groups over number fields*, §1.2 and Theorem 5.1, pp. 7 and 19] gives finitely many double cosets with $`H_\infty\times L_f`$ on the left and $`H(E^+)`$ on the right, where $`L_f`$ is the compact open subgroup of finite integral points for the matrix realization of $`H`$. Inversion gives finiteness with $`H(E^+)`$ on the left and $`H_\infty\times L_f`$ on the right. The subgroup $`L_f\cap K`$ is open in the compact group $`L_f`$, so $`L_f/(L_f\cap K)`$ is finite. Decomposing $`L_f`$ into the cosets $`\ell(L_f\cap K)`$ therefore refines each double coset at level $`H_\infty\times L_f`$ into finitely many at level $`H_\infty\times(L_f\cap K)`$. The latter double-coset set surjects onto the set at level $`H_\infty\times K`$, which is therefore finite.

Finite projection sends left multiplication by $`H(E^+)`$ and right multiplication by $`H_\infty\times K`$ to the corresponding actions of $`\Gamma_f`$ and $`K`$. It induces a bijection

```math
H(E^+)\backslash H(\mathbb A_{E^+})/(H_\infty\times K)\;\longrightarrow\;\Gamma_f\backslash G_f/K.
```

Surjectivity follows by lifting $`h\in G_f`$ to $`(1,h)`$. For injectivity, suppose $`y_f=\gamma_fx_fk`$ with $`\gamma_f\in\Gamma_f`$ and $`k\in K`$. Choose $`\gamma\in H(E^+)`$ projecting to $`\gamma_f`$. Then $`(\gamma x)^{-1}y`$ has finite part $`k`$ and lies in $`H_\infty\times K`$, so $`x`$ and $`y`$ give the same double coset. Thus the standard class set at level $`K`$ ([Definition A.167](../definitions/grh_std_classes.md)) is finite.

For each representative $`h`$, the subgroup $`H_\infty\times hKh^{-1}`$ is compact. The diagonal rational subgroup is discrete in $`H(\mathbb A_{E^+})`$ [Borel, *Some finiteness properties of adele groups over number fields*, §1.2, p. 7]. A discrete subgroup of a Hausdorff topological group is closed, so its intersection with $`H_\infty\times hKh^{-1}`$ is compact and discrete, hence finite. Finite projection sends this intersection onto $`\Gamma_f\cap hKh^{-1}`$, since any element of the latter has a rational lift whose finite part lies in $`hKh^{-1}`$. Therefore $`\Gamma_f\cap hKh^{-1}`$ is finite, and it contains the identity. This supplies the finite stabilizers and positive rational weights for the class sum. Thus the sum expresses $`f_i`$ as a finite linear combination of modular kernels evaluated at the chosen class representatives. The coefficients incorporate $`c_1`$ and the rational inverse-cardinality weights from the result “stabilizer-weighted sum over double cosets”. Rational scalar multiplication becomes multiplication by the corresponding complex number. Denote the resulting kernels by $`K_h`$ and coefficients by $`a_h`$, so that

```math
f_i=\sum_h a_hK_h.
```

Each $`K_h`$ has the prescribed column datum and a polynomial of the form $`\mathrm{letter\,poly}(\varepsilon_O,\mathrm{ord}_{O,\mathrm{src}},1,k^+_O,\xi_h)`$, where $`\xi_h`$ is the corresponding value of $`\mathrm{line\,multiplier}`$.

Since $`\overline{\pi_G}`$ divides its square, [Lemma A.431](grh_good_forms_mem_rapid_of_level.md) gives $`F\in R^{\mathrm{lev}}(S,N)`$. Moreover, [Lemma A.428](grh_ideal_untwisted_modulus_eq_span.md) gives, for the ideal underlying the untwisted modulus,

```math
\mathrm{ideal}\bigl(\mathfrak m_{\mathrm{unt}}(2)\bigr)=(N).
```

The kernels use the default level modulus $`\mathfrak m`$ of $`O`$ at exponent $`2`$ ([Definition A.229](../definitions/grh_level_modulus.md)). By [Lemma A.488](grh_twist_one_spec.md), the trivial twist has empty support, so the level-place datum contains only the chosen places and the product of twist primes is the unit ideal. Thus $`\mathfrak m`$ has the same ideal $`(N)`$ as $`\mathfrak m_{\mathrm{unt}}(2)`$.

The second kernel character is $`b=\mu''(1,j)=\mu_j^0\upsilon_{U(1)}^{q_j}`$, where $`q_j`$ is the splitting-character exponent of the big-space character. The untwisted lift character $`\mu_j^0`$ has weight $`-w^{\mathrm{stage}}(j,\tau)`$ at each infinite place $`\tau`$ and the tame part $`\psi`$ of $`O`$. The [norm-one splitting-character weight formula](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/SplittingCharOnU1.lean#L43-L44) gives $`\upsilon_{U(1)}`$ weight $`1`$ and trivial tame part. Its $`q_j`$th power multiplies the archimedean exponents by $`q_j`$ and preserves the trivial tame part. Multiplying the weight formulas for $`\mu_j^0`$ and this power adds the archimedean exponents and leaves the tame part $`\psi`$ unchanged. Hence $`b`$ has integer weight $`e(\tau)=q_j-w^{\mathrm{stage}}(j,\tau)`$ and tame part $`\psi`$. By [Lemma A.230](grh_places_level_modulus.md), every finite place outside the support of $`\mathfrak m`$ lies outside the level set of $`O`$, where $`\psi_w=1`$ by the auxiliary pair's defining property. These are exactly the level and character conditions in [Lemma A.274](grh_mul_mod_kernel_mem_rapid_of_level.md). Applying that lemma to each kernel gives $`FK_h\in R^{\mathrm{lev}}(S,N)`$. Closure under finite linear combinations, in the form of [Lemma A.249](grh_mul_sum_mem_rapid_of_level.md), now gives $`Ff_i\in R^{\mathrm{lev}}(S,N)`$.

For holomorphicity, the first Weil weight required by the row-substitution identity is the constant $`\gamma(\tau)=m_-(O)`$, the number of negative signs in the basis of the first space of $`O`$. Raising $`\upsilon_{U(1)}`$ to the natural power $`m_-(O)`$ multiplies its archimedean exponents by $`m_-(O)`$ and preserves its trivial tame part. Thus the first kernel character $`a_O=\upsilon_{U(1)}^{m_-(O)}`$ ([Definition A.414](../definitions/grh_aux_pair_a.md)) has weight $`\gamma`$ and trivial tame part. With $`e`$ as the second Weil weight, define

```math
U(\tau)=w^{\mathrm{st}}\bigl(\mathcal I''(j),\varepsilon_{\bullet}(j),\mathrm{ord}_{O,\mathrm{src}},\delta_1k^+_O(\tau),-e(\tau)\bigr).
```

Here $`\delta_1k^+_O(\tau)`$ is the family equal to $`k^+_O(\tau)`$ at the index $`1`$ and to zero at every other index. Let $`H`$ be the parameter compatibility for the auxiliary pair $`O`$ given by [Lemma A.465](grh_fits_params_aux_pair.md). Apply [Lemma A.259](grh_letter_poly_highest_vector_holomorphic.md) with positive sign $`1`$. Its positive-first-order hypothesis is [Lemma A.498](grh_is_pos_first_order_order_w.md). Its strict-order compatibility is [Lemma A.499](grh_param_w_lt_of_order_w_lt.md) at the infinite place $`1`$. The remaining injectivity, order-counting, and partition-support hypotheses are respectively supplied by the injectivity of the negated doubled row parameter supplied by the Harish–Chandra parameter correspondence in $`H`$ at the infinite place $`1`$, the order condition of $`H`$ at $`1`$, and the vanishing condition for $`k^+_O`$ in $`H`$. The second conclusion of that lemma says that the polynomial vector associated with the highest vector lies in the holomorphic-data space of order $`\mathrm{ord}^{W}_{D,j}`$ and weight $`U`$.

This conclusion extends to every $`\xi_h`$ by [Lemma A.258](grh_mem_holomorphic_data_of_highest_vector.md). Let $`L`$ be the linear map obtained by composing the $`\mathrm{letter\,poly}`$ map with the polynomial-vector map, and take the auxiliary determinant exponent $`e'=0`$. At every infinite place the highest-vector labels come from enumerating $`\mathcal I''(j)`$ and embedding the resulting finite initial segment of $`\mathbb N`$ in $`\mathbb Z`$, so the labeling is injective.

Let $`\Omega`$ be the real Weil action with weights $`(\gamma,e)`$ and let $`\rho`$ be the conjugate Weyl representation for $`\kappa=k_O^+`$ at exponent $`e'=0`$. Take any $`y`$ in the archimedean unitary group $`G_\infty(E_D,\mathbf 1)`$ of the definite second space on $`\mathcal I''(j)`$, and any $`\eta\in\bigl(I^{\mathrm{Weyl}}(\mathcal I''(j),\kappa)\to\mathbb C\bigr)`$ in its complex Weyl coordinate space. Put $`\xi=\overline\eta`$ and let $`A=(A_\tau)_\tau`$ be the complex matrix family of $`y`$. Write $`G_\kappa`$ for the Weyl Gram matrix over $`\mathbb C`$ and $`S_\kappa`$ for the Schur matrix construction. The tableau coefficient column before Fock letter substitution is $`G_\kappa\xi`$ by the [Gram formula for the polynomial map](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L62-L63). [Lemma A.397](grh_real_pair_weil_fock_letters.md) implements the action of $`(1,y)`$ by row substitution by $`A^{\mathsf T}`$, with transposition at each place. By the [Schur row-substitution formula](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L111-L113), this gives the column $`S_\kappa(A^{\mathsf T})^{\mathsf T}G_\kappa\xi`$, with determinant correction $`1`$ because both row sets are $`\mathcal I''(j)`$. The [Gram adjointness identity](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L169-L171) gives

```math
S_\kappa(A^{\mathsf T})^{\mathsf T}G_\kappa\xi=G_\kappa S_\kappa(A)\xi.
```

Since $`e'=0`$, the Weyl determinant factor is $`1`$ and $`\rho(y)\eta=S_\kappa(\overline A)\eta`$ ([Definition A.153](../definitions/grh_conj_weyl_rep.md)).

The Schur matrix is defined through a chosen section, so the conjugation identity $`S_\kappa(\overline A)=\overline{S_\kappa(A)}`$ needs an argument. Let $`b_J(Y)`$ be the product across places of the tableau minor products indexed by a family $`J`$ of chosen standard tableaux; their integer coefficients come from the determinant formula. At each place the chosen set is a standard tableau set, so its minor products are linearly independent over $`\mathbb C`$ and span the minor products for all fillings of the same shape. Products of the chosen basis elements across places are linearly independent because the variable blocks are disjoint: the polynomial ring in their union is the tensor product over $`\mathbb C`$ of the block polynomial rings, and tensor products of linearly independent families over a field are linearly independent. For any family $`Z=(Z_\tau)_\tau`$ of complex matrices on $`\mathcal I''(j)`$, substitute $`Y_\tau\mapsto Z_\tau Y_\tau`$ ([Definition A.33](../definitions/grh_row_subst.md)). For an ordered row tuple $`(i_a)_{0\le a<h}`$, multilinearity in the rows gives

```math
\det\bigl((Z_\tau Y_\tau)_{i_a,c}\bigr)_{0\le a,c<h}=\sum_{(v_0,\ldots,v_{h-1})\in\mathcal I''(j)^h}\Bigl(\prod_{a=0}^{h-1}(Z_\tau)_{i_a,v_a}\Bigr)\det\bigl((Y_\tau)_{v_a,c}\bigr)_{0\le a,c<h}.
```

The height-zero case has one empty tuple, and both determinants are $`1`$. Each term obtained by expanding the product over all minors and places is a scalar times a product of filling minor products of the original shapes. By the spanning property in each block, $`b_I(ZY)`$ lies in the span of the $`b_J(Y)`$. Both Schur row sets are $`\mathcal I''(j)`$, so the Schur determinant correction is $`1`$, and the chosen Schur section returns the unique coefficients in

```math
b_I(ZY)=\sum_J S_\kappa(Z)_{IJ}\,b_J(Y).
```

Conjugate the coefficients of this expansion with $`Z=A`$, keeping the indeterminates $`Y`$ fixed. Each $`b_J(Y)`$ is fixed and $`b_I(AY)`$ becomes $`b_I(\overline AY)`$. Uniqueness of the expansion gives $`S_\kappa(\overline A)_{IJ}=\overline{S_\kappa(A)_{IJ}}`$ for all $`I,J`$. Thus the column on the right is $`G_\kappa\overline{\rho(y)\eta}`$. Applying Fock letter substitution and the polynomial-vector map gives the required identity

```math
\Omega(1,y)L(\overline\eta)=L\bigl(\overline{\rho(y)\eta}\bigr).
```

By [Definitions A.275](../definitions/grh_mod_kernel_i.md) and [A.273](../definitions/grh_mod_kernel.md), $`K_h(g)`$ is the paired theta kernel for $`(a_O,b)`$ at $`(g,(1,h))`$, with datum obtained by applying the integration map to the polynomial vector for $`\xi_h`$ and the finite datum. Here $`h`$ is the chosen finite adelic representative and $`1`$ is the archimedean identity of the second space. Applying [Lemma A.262](grh_is_adelic_hol_pair_theta.md) to these holomorphic data with the stated character weights proves that each $`K_h`$ is adelically holomorphic of order $`\mathrm{ord}^{W}_{D,j}`$ and weight $`U`$. The defining holomorphic-weight condition is preserved by finite complex linear combinations, so the same holds for $`f_i=\sum_h a_hK_h`$.

Fix an infinite place $`\tau`$. Write $`A_d=l^{\mathrm{row}}(\tau,d)`$ for the row parameter at the natural index $`d`$, $`w=w^{\mathrm{stage}}(j,\tau)`$, and $`H_t=\lfloor t/2\rfloor`$. Let $`m`$ be the number of lifts, $`r`$ the row rank, $`k`$ the column rank, and $`p=k+j-1`$ the number of positive rows. [Lemma A.462](grh_rank_bounds_card_big_index.md) gives $`100m+9<k`$, $`r+1=k+m`$, $`t=5r`$, and $`N_+=|\mathcal I''(j)|=r+9m+1`$. The kernel staircase uses $`\mathcal I^\circ`$, so its target rank is $`N_-=r+\max\{t-9m-1-r,0\}=t-9m-1`$, using $`4r>9m+1`$. Both ranks exceed $`r`$ and $`N_++N_-=r+t`$.

The row-parameter formula at $`p-1`$ and $`p`$ gives $`A_{p-1}=h_2-w`$ and $`A_p=-h_2-w`$, since the stage weight increases by $`2h_2`$ from $`j`$ to $`j+1`$. The row parameter is defined on all natural indices, including $`p=r`$. As $`h_2=r^8>H_t`$ and $`H_t>0`$, we have

```math
A_p<-H_t-w<H_t-w<A_{p-1}.
```

For a row numbered $`d`$ with $`0\le d<r`$, the source order of $`O`$ is $`d`$ for $`d<p`$ and $`r-1-d`$ for $`d\ge p`$. By [Lemma A.465](grh_fits_params_aux_pair.md), the positive and negative column counts vanish above heights $`p`$ and $`r-p`$, respectively. These heights are below the corresponding target ranks.

For $`d<p`$, the positive staircase sum runs over heights $`d+1\le h\le p`$. [Definition A.443](../definitions/grh_aux_pair.md) and the [strict decrease of the row parameter](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L46-L47) give the summand $`A_{h-1}-A_h-1`$ for $`h<p`$. At $`h=p`$ the cutoff replaces $`A_p`$ by $`H_t-w`$. For $`d\ge p`$, the negative staircase sum runs over $`r-d\le h\le r-p`$. The summand is $`A_{r-h-1}-A_{r-h}-1`$ for $`h<r-p`$, and the last cutoff replaces $`A_{p-1}`$ by $`-H_t-w`$. All these differences after subtracting one are nonnegative, by strict decrease of the integer row parameter and the cutoff inequalities. The sums telescope to

```math
\begin{aligned}
T_+(d)&=A_d-(H_t-w)-(p-d) &&(d<p),\\
T_-(d)&=(-H_t-w)-A_d-(d-p+1) &&(d\ge p).
\end{aligned}
```

The exponent is $`q_j=j+\lfloor(t+k-1)/2\rfloor`$. The rank $`r`$ is a power of $`3`$ and the lift count $`m`$ is even, so $`k=r+1-m`$ is even and $`t=5r=2H_t+1`$. The shifts $`-e(\tau)`$ of $`U`$ and $`j-\lfloor m/2\rfloor`$ of the kernel staircase ([Definition A.500](../definitions/grh_kernel_weight.md)) therefore sum to

```math
C=w-q_j+j-m/2=w-H_t-(r+1)/2.
```

On a positive row the sum of the weights is $`C-T_+(d)`$, and on a negative row it is $`C+N_++N_-+T_-(d)`$. Substituting the sums and ranks gives

```math
\bigl(U+\mathrm{kernel\,weight}(j)\bigr)(\tau)_d=
\begin{cases}
-A_d-d+p-(r+1)/2,&d<p,\\
-A_d-d+p+(r-1)/2,&d\ge p.
\end{cases}
```

In [Definition A.579](../definitions/grh_lowest_k_type.md), the parameter $`-2A_d`$ increases with $`d`$. Its full signed root count on row $`d`$ is $`d-(r-1-d)=2d-r+1`$. The count restricted to rows of the same sign is $`d-(p-1-d)=2d-p+1`$ for $`d<p`$ and $`(d-p)-(r-1-d)=2d-p-r+1`$ for $`d\ge p`$. Adding the full count to $`-2A_d`$ and dividing by two yields the integer $`-A_d+d-(r-1)/2`$. Subtracting the same-sign count gives the two respective entries above. Thus, at every infinite place,

```math
\Lambda^{\mathrm{conj}}(j)=U+\mathrm{kernel\,weight}(j).
```

Pointwise integer cancellation identifies $`U`$ with $`\Lambda^{\mathrm{conj}}(j)-\mathrm{kernel\,weight}(j)`$, proving the second assertion and hence the conjunction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/Separation.lean#L169-L182)

```lean
lemma mul_fNatural_mem_rapidOfLevel_and_hol i : F * fNatural j i ∈ rapidOfLevel (D.spaceW j)
  (D.piGBar ^ 2) ∧ IsAdelicHol (orderW j) (conjHolWeight j - kernelWeight j) (fNatural j i) := by
  choose _ _ _ e using cosetKernelSum_eq_fNatural (a := D.CarrierIndex) j
  simpa only [Pi.sub_def, conjHolWeight_eq_add_kernelWeight, add_sub_cancel_right, funext
    (e 1 1 i · _ i.1.one_mul), cosetKernelSum, classSum, finsum_eq_sum_of_fintype, Rat.smul_def,
    Finset.mul_sum, ← mul_assoc] using have G := D.fitsParams_auxPair ..; ⟨mul_sum_mem_rapidOfLevel
      fun _ ↦ mul_modKernel_mem_rapidOfLevel D.ideal_untwistedModulus_eq_span
    (goodForms_mem_rapidOfLevel F) _ _ _ ((auxPair ..).tame_eq_one · <|
      places_levelModulus.ge.mt ·), (.sum _ fun _ ↦ isAdelicHol_pairTheta
    (mem_holomorphicData_of_highestVector (e' := 0) (_ ∘ₗ _) (by simp [Injective, Fin.val_inj]) (by
      intros; erw [realPairWeil_fockLetters, star_mulVec]; simp [letterPoly, weylRep,
        ← mulVec_transpose, comp_def, conjTranspose_transpose])
      (letterPoly_highestVector_holomorphic isPosFirstOrder_orderW (paramW_lt_of_orderW_lt 1)
      (G.paramsCorrespond 1).2.1 (G.ord_eq 1) _ G.colsPlus_eq_zero).2) ·)⟩
```
