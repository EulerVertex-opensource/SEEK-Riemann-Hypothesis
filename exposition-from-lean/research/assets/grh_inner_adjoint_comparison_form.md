---
type: lemma
title: "Pairing of a good form with the descended comparison form"
status: draft
source:
  kind: note
depends_on: [grh_card_row_index, grh_card_v, grh_class_sum_delta_form, grh_conj_kernel_equivariant, grh_exists_is_compact_finite_part, grh_ext_weyl_eval, grh_highest_vector_cyclic, grh_inner_aux_lift, grh_is_haar_measure_haar_u, grh_is_mul_right_invariant_of_finite_covolume, grh_mod_datum_factor, grh_mod_kernel_bilin_apply, grh_mod_kernel_reindex, grh_mod_kernel_sum_right, grh_pair_theta_mod_datum_decay, grh_pair_theta_mul, grh_pair_weil_integrated_fin, grh_pair_weil_name_on, grh_reduction_k0_lift_mod, grh_schur_mul_vec_weyl_eval_of_det_exp_zero, grh_theta_kernel_moderate_growth, grh_to_poly_weyl_eval, lib_adelic_quotient_finite_volume_reductive, grh_integral_mul_sum_const_mul, grh_mul_f_natural_mem_rapid_of_level_and_hol, grh_mul_mod_kernel_mem_rapid_of_level, grh_rank_bounds_card_big_index, grh_star_mem_rapid_of_level, grh_ideal_untwisted_modulus_eq_span, grh_m_eq_two_mul_varrho_add_two, grh_mem_level_of, grh_space_one_le_height]
uses_definitions: [grh_aux_datum, grh_aux_pair, grh_aux_pair_a, grh_aux_pair_b, grh_aux_pair_theta, grh_big_char, grh_char_of_tame_part, grh_chosen_place, grh_class_sum, grh_comparison_form, grh_congruence_group, grh_coset_kernel_sum, grh_data_2, grh_data_k, grh_data_level_places, grh_data_twist, grh_divided_lattice, grh_divided_splitting, grh_dvr, grh_f_natural, grh_g, grh_g_prod, grh_glue_lattice, grh_good_forms, grh_good_lift, grh_harmonic_poly, grh_has_weight, grh_is_cutoff, grh_letter_poly, grh_level_char, grh_lift_index, grh_lift_mod, grh_line_multiplier, grh_line_scale, grh_loss, grh_member_index, grh_mixed_cartan, grh_mod_kernel, grh_modulus_generator, grh_pair_theta_ker, grh_parameters_2, grh_principal_forms, grh_product_form, grh_rapid_functions, grh_row_fixing_level, grh_row_index, grh_small_classes, grh_space_form, grh_space_is_rapid, grh_space_quot_measure, grh_space_w, grh_splitting_v, grh_stack_over_gen_scalar, grh_std_class_sum, grh_table_theta, grh_tables, grh_tensor_poly, grh_to_poly, grh_untwisted_modulus, grh_weil_scalar, grh_incl_matrix, grh_aut_char, grh_rank_twist, grh_signs_w, grh_std_space_2, grh_upsilon_u1]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "inner_adjoint_comparisonForm"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "81-111"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with [row index set](../definitions/grh_row_index.md) $`R`$, $`j`$ in the [lift index set](../definitions/grh_lift_index.md), $`\vartheta`$ a [twist](../definitions/grh_data_twist.md) and $`\kappa\in\mathbb C`$. Notation:

- $`\mathcal M_j`$ the [member choices](../definitions/grh_member_index.md), $`B_j`$ the big index set, $`e:R\hookrightarrow B_j`$, $`e(x)=\mathrm{inl}(\mathrm{inl}x)`$; $`\mathcal C`$ the [small classes](../definitions/grh_small_classes.md); $`T_j`$ the [space of tables](../definitions/grh_tables.md), and $`\zeta_{i,\bullet}=(c\mapsto\zeta_{(i,c)})`$;
- $`F^\natural_{j,i}`$ the [member functions](../definitions/grh_f_natural.md), $`\theta^\circ_j`$ the [table theta](../definitions/grh_table_theta.md), $`\mathrm{CKS}`$ the [coset kernel sum](../definitions/grh_coset_kernel_sum.md), $`O_{\vartheta,j}`$ the [auxiliary pair](../definitions/grh_aux_pair.md), $`\beta_{\vartheta,j}`$ the [big character](../definitions/grh_big_char.md) and $`y_{\vartheta,j,i}`$ the [line multipliers](../definitions/grh_line_multiplier.md), at the tame character of $`\vartheta`$;
- $`V_{\vartheta}=V_{\vartheta,j}`$ and $`V_1=V_{1,j}`$ the [divided splittings](../definitions/grh_splitting_v.md) at $`\vartheta`$ and at the trivial twist $`1`$; for $`i=(i_1,i_2)\in\mathcal M_j`$, $`\widehat{i_1}^{\,\vartheta}`$ the [stack](../definitions/grh_stack_over_gen_scalar.md) of $`i_1`$ over the generator scalar in $`V_\vartheta`$;
- $`G_j`$ the [good forms](../definitions/grh_good_forms.md) on the [space](../definitions/grh_space_w.md) $`W_j`$, viewed as functions on $`G(E,\varepsilon_j)`$ ([adelic unitary group](../definitions/grh_g.md)), with its inner product $`\langle\cdot,\cdot\rangle`$ (conjugate-linear in the first variable); $`\mu_j`$ the [quotient measure](../definitions/grh_space_quot_measure.md) of $`W_j`$;
- $`F_\vartheta:G_j\to\mathcal F_V(O_{\vartheta,j})`$ the [good lift](../definitions/grh_good_lift.md) and $`F_\vartheta^*`$ its adjoint; $`g_\vartheta:T_j\to\mathcal F_V(O_{\vartheta,j})`$ the [comparison map](../definitions/grh_comparison_form.md);
- $`\Gamma_{V_1}`$ the [congruence group](../definitions/grh_congruence_group.md) of $`V_1`$, $`g=g_0g_1`$ the [product of the two primes](../definitions/grh_g_prod.md), $`\ell(V_1)`$ the [loss exponent](../definitions/grh_loss.md) of $`V_1`$, $`\beta_1`$ the [line scale](../definitions/grh_line_scale.md) of $`j`$, and $`\beta_{L_{1,i}}`$ the [Weil scalar](../definitions/grh_weil_scalar.md) of the [chosen glued lattice](../definitions/grh_glue_lattice.md) $`L_{1,i}`$ at the trivial twist.

Assume that for every $`i\in\mathcal M_j`$ and every $`g\in G(E,\varepsilon_j)`$,
```math
F^\natural_{j,i}(g)=\kappa\cdot\mathrm{CKS}_{O_{\vartheta,j}}\bigl(\beta_{\vartheta,j},\widehat{i_1}^{\,\vartheta},e,y_{\vartheta,j,i}\bigr)(g).
```
Then for every $`F\in G_j`$ and every $`\zeta\in T_j`$,
```math
\bar\kappa\,\bigl\langle F,\ F_\vartheta^*(g_\vartheta\zeta)\bigr\rangle
=\#\Gamma_{V_1}\cdot g^{\,\ell(V_1)}\cdot\overline{\beta_1}\sum_{i\in\mathcal M_j}\overline{\beta_{L_{1,i}}}\int_{G(E,\varepsilon_j)}\overline{F(x)\,F^\natural_{j,i}(x)}\ \theta^\circ_j(\zeta_{i,\bullet})(x)\,d\mu_j(x),
```
with Bochner integrals (equal to $`0`$ for non-integrable integrands).

## Proof

All draft definitions and the explicitly cited draft results below are assumed conditionally.

### Notation and the zero-scalar case


Fix the data of the target. To distinguish a group element from the prime product, write
```math
q=g_0g_1,\qquad V=V_1,\qquad A=q^{\ell(V)},\qquad
\Gamma=\Gamma_V,\qquad b_i=\beta_{L_{1,i}},\qquad b=\beta_1.
```
Thus $`A`$ is a nonnegative real number viewed in $`\mathbb C`$. Write $`O=O_{\vartheta,j}`$, $`\Theta=\theta_O`$, $`f_i=F^\natural_{j,i}`$ and
```math
C_i(x)=\mathrm{CKS}_O\bigl(\beta_{\vartheta,j},\widehat{i_1}^{\,\vartheta},e,y_{\vartheta,j,i}\bigr)(x).
```
For $`c\in\mathcal C`$, set $`\eta_{i,c}=\zeta_{(i,c)}`$ and define the form
```math
\Delta_{i,c}=\mathrm{std\ class\ sum}_{h,\,K_{\vartheta,i}}
\Pi^{V_\vartheta,L_{\vartheta,i}}_{(h,g_c),\,\overline{b\,y_{\vartheta,j,i}(h)}}(\eta_{i,c}),
\qquad
K_{\vartheta,i}=\mathrm{row\ fixing\ level}
\bigl(O,\widehat{i_1}^{\,\vartheta},e\bigr).
```
These are the class sums appearing in the definition of the comparison form; this notation makes no new assertion that the class sum is an ordinary finite sum.

If $`\kappa=0`$, the target hypothesis gives $`f_i(x)=0`$ for every $`i,x`$. Each integrand on the right of the target is then identically zero, so each integral is zero, including under the stated totalized Bochner convention. The left side is zero because its scalar factor is $`\bar\kappa=0`$. This proves the complete target in this case without division by any scalar and without an integrability premise.

### Adjointness and the finite outer expansion


Let $`\Xi=g_\vartheta\zeta`$. The adjoint property with the convention conjugate-linear in the first argument says
```math
\langle F,F_\vartheta^*\Xi\rangle_{G_j}
=\langle F_\vartheta F,\Xi\rangle_{\mathcal F_V(O)}.
```
The [good lift](../definitions/grh_good_lift.md) is the restriction of the auxiliary adjoint lift to the [good forms](../definitions/grh_good_forms.md), and good forms are a subspace of the [principal forms](../definitions/grh_principal_forms.md). Since $`j`$ is in the lift index set, its natural-number value satisfies $`1\le j\le m`$. Consequently [adjointness of the auxiliary theta lift](../assets/grh_inner_aux_lift.md) applies to the underlying principal form of $`F`$ and to $`\Xi`$. Its exact conclusion and the definition of the Petersson product give
```math
\langle F,F_\vartheta^*\Xi\rangle
=\int\overline{F(x)}\,(\Theta\Xi)(x)\,d\mu_j(x). \qquad\text{(1)}
```
This equality does not assert integrability of any separate comparison summand. It uses precisely the totalized Petersson integral provided by that adjointness statement.

The formulas for the column counts of the [auxiliary pair](../definitions/grh_aux_pair.md) have no occurrence of the tame character. The two splittings have the same finite coordinate sets and embeddings, by the [splitting definition](../definitions/grh_splitting_v.md). The formula defining the [loss exponent](../definitions/grh_loss.md) therefore gives $`\ell(V_\vartheta)=\ell(V)`$. The member set and small class set are finite by their definitions. The [auxiliary theta transform](../definitions/grh_aux_pair_theta.md) is complex-linear. The definition of the [comparison form](../definitions/grh_comparison_form.md) consequently gives the pointwise identity
```math
g_\vartheta\zeta=A\sum_{i,c}\Delta_{i,c},\qquad
(\Theta(g_\vartheta\zeta))(x)=A\sum_{i,c}(\Theta\Delta_{i,c})(x). \qquad\text{(2)}
```
Only the finite outer sums have been moved through a linear map. No inner class sum has yet been interchanged with another operation and no integral has been distributed.

### Common scalars and congruence lifts


The chosen places of $`O`$ do not depend on the twist; the same is true of the chosen generator, residue ring and generator residue. The [congruence group](../definitions/grh_congruence_group.md) depends only on that residue and the row index set. Thus $`\Gamma_{V_\vartheta}=\Gamma`$ as groups, rather than merely groups of equal cardinality. The [glued lattice specification](../definitions/grh_glue_lattice.md) gives the same point for $`L_{\vartheta,i}`$ and $`L_{1,i}`$, and explicitly gives equality of their [Weil scalars](../definitions/grh_weil_scalar.md). Hence their scalar is $`b_i`$, without a twist-dependent correction. The [line scale](../definitions/grh_line_scale.md) is already a single complex number $`b`$ chosen independently of the twist. The scalar furnished by the identity (G) proved below is therefore $`\overline{b_i b}=\bar b_i\bar b`$, which combines with the factor $`A=q^{\ell(V)}`$ from (2) to give $`A\overline{b_i b}=A\bar b_i\bar b`$.

For $`Y\in\Gamma`$, let $`t_Y=(1,\widetilde Y)`$, where $`\widetilde Y`$ is the [chosen residue lift](../definitions/grh_lift_mod.md) at the chosen modulus squared. Membership in $`\Gamma`$ gives
```math
\bar\varpi(Y-I)=0\quad\text{in }\mathrm{Mat}_{R\times R}(\mathcal O_E/M^2). \qquad\text{(3)}
```
By [the reduction of the chosen lift](../assets/grh_reduction_k0_lift_mod.md), reducing $`\widetilde Y`$ modulo $`M^2`$ gives $`Y`$. Thus each entry of $`\varpi(\widetilde Y-I)`$ is zero modulo $`M^2`$. At a chosen place $`w`$, the component $`\varpi_w`$ has valuation exactly one: $`M`$ is the product of the distinct chosen primes and $`\varpi`$ is its idelic generator. In the local [discrete valuation ring](../definitions/grh_dvr.md), the last congruence says
```math
\varpi_w(\widetilde Y_w-I)_{a,d}\in\mathfrak p_w^2.
```
As $`\varpi_w`$ generates $`\mathfrak p_w`$, cancellation of that generator gives $`(\widetilde Y_w-I)_{a,d}\in\mathfrak p_w`$. This also covers zero entries; equivalently one can compare valuations for every nonzero entry. Hence $`\widetilde Y`$ reduces to the identity at every chosen place. It belongs to the integral subgroup by its chosen-lift specification, and therefore belongs to the principal level fixing $`F`$. The principal-level definition gives
```math
F(xt_Y)=F(x)\qquad(x\in G(E,\varepsilon_j),\ Y\in\Gamma). \qquad\text{(4)}
```
No multiplicative property of the chosen-lift function was used; none is asserted by its definition.

### The kernel expansion to be proved


Define the small kernel, with exactly the modulus, characters and polynomial used in the [table theta definition](../definitions/grh_table_theta.md), by
```math
H_{i,c}(x)=\theta^{W_j,I_S}_{a_{O_{1,j}},\,\upsilon_{U(1)}^{\lfloor m/2\rfloor-j}}
\left[\mathbf 1_{\mathrm{Inc}(\mathrm{inl})},\
\mathrm{poly}^{\varepsilon_j,-1}_{k^-}\bigl(\overline{\eta_{i,c}}\bigr)\right]
\bigl(x,(1,g_c)\bigr),
\qquad
\theta_j^\circ(\zeta_{i,\bullet})(x)=\sum_c\overline{H_{i,c}(x)}.
```
Here $`S`$ is the small index set, $`k^-`$ is the minus column-count function, and the small modulus is $`\mathfrak m_{\mathrm{unt}}(2)`$.

We will establish the following pointwise identity for every $`i,c,x`$:
```math
(\Theta\Delta_{i,c})(x)
=\overline{b_i b}\sum_{Y\in\Gamma}
\overline{C_i(xt_Y)\,H_{i,c}(xt_Y)}. \qquad\text{(G)}
```
### Finite class sums and the analytic claims


The analytic argument uses [cocompactness of the finite adelic image](../assets/grh_exists_is_compact_finite_part.md), [joint moderate growth of a theta kernel](../assets/grh_theta_kernel_moderate_growth.md), [rapid decay for modular theta data](../assets/grh_pair_theta_mod_datum_decay.md), [finite volume for reductive and unitary adelic quotients](../library/borel_finiteness_properties/assets/lib_adelic_quotient_finite_volume_reductive.md), [the Haar property of the archimedean measure](../assets/grh_is_haar_measure_haar_u.md), and [unimodularity from finite covolume](../assets/grh_is_mul_right_invariant_of_finite_covolume.md).

First, the class sum defining $`C_i`$ is an ordinary finite weighted sum. Its level $`K_{\vartheta,i}`$ is open and compact: it is the inverse image of a subgroup of a finite residue matrix group in the compact open integral subgroup. In particular its kernel contains an open congruence subgroup. The stated finite-part cocompactness applies to $`I_{B_j}`$, whose signs are all $`+1`$. Take a compact set meeting every rational orbit in $`G_f(B_j)`$. Its image in the discrete space $`G_f(B_j)/K_{\vartheta,i}`$ is finite, so there are only finitely many double cosets. Their stabilizers are finite as well. Indeed the archimedean unitary group of $`I_{B_j}`$ is compact, and the intersection of the discrete rational adelic subgroup with the compact set $`G_\infty(B_j)\times hK_{\vartheta,i}h^{-1}`$ is finite. Finite adelic embedding is injective, so this intersection computes the stabilizer in the class sum. Each stabilizer contains the identity; its order is positive. This argument also applies to the auxiliary level of $`I_n`$ in the point-form calculation below. Thus every class sum used in this continuation commutes with a linear map, a finite sum, or conjugation by termwise operations. This conclusion does not require the stronger freeness assertion in the Lean source.

Put $`\mathrm{ht}(x)=\mathrm{ht}_{W_j}(x)`$. For fixed $`i`$ and a class representative $`h`$, the big kernel in the definition of $`C_i`$ is a pair theta kernel evaluated on one fixed modulus datum and at the fixed second argument $`(1,h)`$. The [pair theta kernel specification](../definitions/grh_pair_theta_ker.md) gives continuity and rational left invariance in $`x`$. Its joint moderate-growth bound gives constants $`a_h\in\mathbb N`$ and $`c_h\ge0`$ with absolute value at most $`c_h\mathrm{ht}(x)^{a_h}`$; replace an originally signed constant by its absolute value if necessary. The fixed height of $`(1,h)`$ and the norm of the fixed datum are absorbed in $`c_h`$. By [heights are at least one](grh_space_one_le_height.md) applied to the pointed signed Hermitian space $`W_j`$ and $`x\in G(E,\varepsilon_j)`$, we have $`\mathrm{ht}(x)\ge 1`$. Since there are finitely many representatives $`h`$, setting $`a_i=\max_h a_h`$ gives $`\mathrm{ht}(x)^{a_h}\le\mathrm{ht}(x)^{a_i}`$ for every $`h`$, and the weighted triangle inequality yields
```math
|C_i(x)|\le c_i\mathrm{ht}(x)^{a_i}. \qquad\text{(8)}
```
It also proves that $`C_i`$ is continuous and rational-left-invariant. The target hypothesis $`f_i=\kappa C_i`$ therefore proves these two properties of $`f_i`$ and the bound $`|f_i(x)|\le |\kappa|c_i\mathrm{ht}(x)^{a_i}`$. No regularity assertion about a parameter-dependent carrier integral is needed here.

The small datum $`\mathbf1_{\mathrm{Inc}(\mathrm{inl})}`$ is supported on matrices with a left inverse: at its sole support point, the transpose of the inclusion matrix is a left inverse, by multiplying its entries. The chosen modulus has a place. To see this without presupposing a nonempty chosen family, the algebraic norm of $`\overline{\pi_G}`$ from $`E`$ to $`\mathbb Q`$ is $`(g_0g_1)^{[E:K]}>1`$, since $`N_{K/\mathbb Q}(\pi_G)=g_0g_1`$. Thus $`\overline{\pi_G}`$ is a nonunit in $`\mathcal O_E`$. A maximal ideal containing it is nonzero, and contains $`g_0`$ or $`g_1`$, because $`\pi_G\overline{\pi_G}=g_0g_1`$ and the ideal is prime. It is one of the chosen places, and divides $`M^2`$. This supplies the nonempty-place hypothesis of rapid decay for modular theta data.

For every polynomial $`Q`$, its Fock vector has all weighted moments finite. In the explicit polynomial-vector formula its absolute value is bounded by $`c(1+\|z\|)^d e^{-\|z\|^2/2}`$, for some finite $`c,d`$. Multiplication by any further polynomial weight is integrable on the finite-dimensional real coordinate space: in polar coordinates the tail is bounded by a power of the radius times a Gaussian. In dimension zero the integral is a one-point evaluation. Applying the stated modular-data decay result with this vector, the inclusion indicator, the untwisted modulus, and fixed second argument $`(1,g_c)`$ gives, for every $`N\in\mathbb N`$, a constant $`d_{i,c,N}\ge0`$ such that
```math
|H_{i,c}(x)|\mathrm{ht}(x)^N\le d_{i,c,N}. \qquad\text{(9)}
```
The constants absorb the weighted Fock moment and the fixed second height. Continuity and rational left invariance again follow from the pair theta kernel specification.

Put $`U_{i,c}(x)=\overline{F(x)f_i(x)H_{i,c}(x)}`$. The underlying principal form $`F`$ is bounded, continuous and rational-left-invariant by the [definition of forms of type](../definitions/grh_space_form.md). Choose $`c_F\ge0`$ bounding its absolute value. For every $`N\in\mathbb N`$, equations (8) and (9) imply
```math
|U_{i,c}(x)|\mathrm{ht}(x)^N
\le c_F|\kappa|c_i\,
|H_{i,c}(x)|\mathrm{ht}(x)^{N+a_i}
\le c_F|\kappa|c_i d_{i,c,N+a_i}. \qquad\text{(10)}
```
Products and conjugation preserve continuity and rational left invariance, so $`U_{i,c}`$ has both properties and is rapidly decreasing in exactly the height sense of the project. In particular $`N=0`$ makes it bounded.

The measure $`\mu_j`$ is finite. Apply the existing finite-volume unitary quotient theorem over the maximal totally real subfield of $`E`$ to the nondegenerate Hermitian form of $`W_j`$. Its rational unitary group is discrete, and its quotient has finite Haar volume. Conjugating by the adelic frame identifies this group and quotient with those in the definition of $`\mu_j`$. The product of the archimedean Haar measures and the finite Haar measure is Haar; changing its normalization multiplies the quotient measure by a finite positive constant. A measurable fundamental domain exists for a discrete subgroup of a second-countable locally compact group: choose a countable cover by sufficiently small neighborhoods on each of which the quotient map is injective, and successively remove the orbits already represented. The resulting disjoint Borel pieces give one representative per orbit. Its indicator is a cutoff. The cutoff calculation in the next paragraph shows that every cutoff has the same mass. Thus the chosen cutoff in $`\mu_j`$ computes this finite volume. Consequently every bounded continuous function, including $`U_{i,c}`$, is $`\mu_j`$-integrable; we refer to this integrability of $`U_{i,c}`$ as (A).

Here is the cutoff calculation and the full proof of (5). Write $`\Lambda`$ for the rational left subgroup of $`W_j`$ (distinct from the finite congruence group $`\Gamma`$), $`m_{\mathrm H}`$ for the ambient Haar measure, and $`\rho,\rho'`$ for any two cutoffs for counting measure on $`\Lambda`$. For a nonnegative measurable $`\Lambda`$-invariant function $`v`$, Tonelli, left Haar invariance, and the cutoff identities give
```math
\begin{aligned}
\int v(x)\rho(x)\,dm_{\mathrm H}(x)
&=\sum_{\lambda\in\Lambda}\int v(x)\rho(x)\rho'(\lambda x)\,dm_{\mathrm H}(x)\\
&=\sum_{\lambda\in\Lambda}\int v(y)\rho(\lambda^{-1}y)\rho'(y)\,dm_{\mathrm H}(y)
=\int v(y)\rho'(y)\,dm_{\mathrm H}(y).
\end{aligned} \qquad\text{(11)}
```
The subgroup is countable, since it is discrete in a second-countable group. For invariant measurable complex $`u`$, apply (11) to $`|u|`$ first. It proves equivalence of integrability for the two cutoff measures. If integrable, the same computation uses absolutely convergent sums and complex integrals and proves equality of their integrals. If not integrable, both totalized Bochner integrals are zero.

The exact unimodularity-from-finite-covolume prerequisite now makes $`m_{\mathrm H}`$ right invariant. For any $`t`$ in the adelic group, $`\rho_t(y)=\rho(yt^{-1})`$ is another cutoff, because $`\sum_{\lambda}\rho(\lambda yt^{-1})=1`$. Right Haar change of variable followed by (11) gives, for invariant continuous $`u`$,
```math
\int u(xt)\rho(x)\,dm_{\mathrm H}(x)
=\int u(y)\rho_t(y)\,dm_{\mathrm H}(y)
=\int u(y)\rho(y)\,dm_{\mathrm H}(y). \qquad\text{(12)}
```
The same calculation for $`|u|`$ proves that $`u(\,\cdot\,t)`$ is integrable if and only if $`u`$ is. Set $`u=U_{i,c}`$ and $`t=t_Y`$ to obtain translated integrability of $`U_{i,c}(\,\cdot\,t_Y)`$ and
```math
\int U_{i,c}(xt_Y)\,d\mu_j(x)=\int U_{i,c}(x)\,d\mu_j(x), \qquad\text{(5)}
```
establishing (5) alongside (A). It also justifies the finite-sum integrations used in (7), without asserting right invariance of the chosen cutoff density.

### Point-form normalization


The point-form calculation uses [class sum of a delta form](../assets/grh_class_sum_delta_form.md), [equivariance of the conjugate kernel](../assets/grh_conj_kernel_equivariant.md), [right translation of pair theta](../assets/grh_pair_theta_mul.md), [commutation with finite adelic operators](../assets/grh_pair_weil_integrated_fin.md), and [the finite Weil action on a name](../assets/grh_pair_weil_name_on.md). They give the point-form identity below; we prove its normalization directly.

For a general splitting $`V`$, write $`f=f_V`$, $`z`$ for its small embedding, $`u=u_O`$, $`\varepsilon`$ for its block bijection, $`\mathfrak m=M^2Q`$, $`R_1=\mathcal O_E/\mathfrak m`$, and $`p:R_1\to R_0=\mathcal O_E/M^2`$ for reduction. Write $`e=\varepsilon\circ\mathrm{inl}\circ f`$ for the big row embedding into $`n`$. Define
```math
D_e(X)=\prod_{w\mid Q}\psi_w\bigl(\det(X_w[e,\mathrm{id}])\bigr),\qquad
\Psi_{L,e}(X)=D_e(X)\,
\mathbf1[\widetilde G_L\,p(X)=\bar\varpi\mathrm{Inc}(u)]. \qquad\text{(13)}
```
Write $`\mathsf P_{h\gamma_L,e}(v)`$ for the point form with this point and row embedding, as in the product-form definition. For every vector $`v`$ and every finite $`h\in G_f(n)`$, one has
```math
\Theta\bigl(\mathsf P_{h\gamma_L,e}(v)\bigr)(x)
=\overline{\beta_L\,
\theta^{W,I_n}_{a_O,b(O)}[\Psi_{L,e},P_O^{\mathrm{harm}}(\bar v)](x,(1,h))}. \qquad\text{(14)}
```

To check (14), first unfold the point form as the delta form at $`h\gamma_L k`$, where $`k`$ is the integral auxiliary adjustment specified by the product-form definition. Apply the delta-form class-sum identity to the additive functional $`v\mapsto\overline{\mathcal K}_O(x,\cdot)(v)`$. Its covariance hypothesis is exactly the existing conjugate-kernel equivariance, with the same auxiliary level and character. Openness, compactness, finiteness of the classes, and finite stabilizers were checked above. Thus the auxiliary transform is the conjugate kernel at $`h\gamma_L k`$, evaluated on $`v`$; there is no stabilizer factor left over.

Move $`k`$ onto the auxiliary datum by right translation of pair theta. Its support is in the level places and their conjugates by the specified choice of $`k`$. Since $`k`$ is integral, the pair Weil action on residue names pulls the matrix argument back by $`k^{-1}`$. The determinant module is one, and the character scalar is also one: $`a_O`$ is a power of the restricted splitting character, whose value on a finite integral unit with identity archimedean part is one. At a chosen place, $`\bar k\mathrm{Inc}(u)=\mathrm{Inc}(u)`$, so $`k_w^{-1}X_w=\mathrm{Inc}(u)`$ is exactly $`X_w=\mathrm{Inc}(u)`$. At a twist place, the reduced matrix $`\bar k_w`$ over the residue field satisfies $`\bar k_w^{\mathsf T}\mathrm{Inc}(e)=\mathrm{Inc}(u)`$, equivalently $`\mathrm{Inc}(u)^{\mathsf T}\bar k_w^{-1}=\mathrm{Inc}(e)^{\mathsf T}`$; hence the determinant in the residue datum becomes the determinant of the $`e`$ rows of $`X_w`$. This gives the residue function with chosen test $`X_w=\mathrm{Inc}(u)`$ and twist factor $`D_e(X)`$ at $`h\gamma_L`$.

Now move $`\gamma_L`$ onto that datum. Finite adelic Weil action commutes with the archimedean integrated operator, by the exact commutation prerequisite. Apply the finite name-action formula with first input $`1`$, second input $`\gamma_L`$, and place set all the level places. The support hypothesis holds because $`\gamma_L`$ is supported on the chosen places and their conjugates. Its determinant idele on all level places is the one on the chosen places, since it is $`1`$ at the twist places. The scalar in that formula is
```math
\frac{\chi_{a_O,|R|}(\det_M\gamma_L)}{
(\sqrt{|\det_M\gamma_L|_{\mathbb A}})^{|R|}}=\beta_L.
```
The first-input denominator and its module factor are $`1`$. The new finite function is the old function at $`\gamma_L^{-1}X`$.

At each chosen place $`w`$, put $`\varpi=\varpi_w`$. The condition on that old function is
```math
\gamma_{L,w}^{-1}X_w\in\mathrm{Mat}(\mathcal O_w),\qquad
\gamma_{L,w}^{-1}X_w\equiv\mathrm{Inc}(u)\pmod{\mathfrak p_w}.
```
It is equivalent to
```math
\varpi\gamma_{L,w}^{-1}X_w\equiv\varpi\mathrm{Inc}(u)
\pmod{\mathfrak p_w^2}. \qquad\text{(15)}
```
The forward direction is multiplication by a uniformizer. Conversely divide the difference in (15) by the uniformizer: it lies in $`\mathfrak p_w`$, so $`\gamma_{L,w}^{-1}X_w`$ is integral and has the stated residue. Also the transformed function has no additional support at nonintegral $`X_w`$. Indeed $`\gamma_{L,w}`$ is integral: the lattice specification gives integrality of $`\gamma_L^{-1}`$ at $`\bar w`$, since the chosen generator is $`1`$ there, and unitary inversion identifies the conjugate transpose of that component with $`\gamma_{L,w}`$. Therefore $`X_w=\gamma_{L,w}(\gamma_{L,w}^{-1}X_w)`$ is integral whenever the old function is nonzero. At a twist place $`\gamma_L`$ is the identity. Thus its twist factor stays $`D_e`$. The local congruences (15) are exactly the reduction equation in (13), by the definition of $`\widetilde G_L`$. This identifies the inflated finite function on its entire domain, including its zero values. Linearity of naming and of the integrated operator then gives (14); the final outer conjugation changes $`\beta_L`$ to $`\bar\beta_L`$ as required.

### Glued residue data and character normalization


For $`X\in\mathrm{Mat}_{n\times R}(R_1)`$ and $`Y\in\Gamma`$, let $`X^Y=X\widetilde Y`$ modulo $`\mathfrak m`$, and let $`X_N^Y`$, $`X_S^Y`$ denote its two row blocks after $`\varepsilon`$. Here $`\widetilde Y`$ is the specified integral lift at $`M^2`$, also reduced modulo $`\mathfrak m`$. Let $`\chi`$ be the character of the tame part of $`\mathfrak m`$ and $`\Psi_{\widehat s,f}`$ its column datum. Then the following identity of functions on residue matrices is proved:
```math
\Psi_{L,e}(X)
=\sum_{Y\in\Gamma}
\Psi_{\widehat s,f}(X_N^Y)\,
\mathbf1[p(X_S^Y)=\mathrm{Inc}(z)]. \qquad\text{(16)}
```
In fact apply the glued-lattice indicator equality to $`p(X)`$ with the complex value $`D_e(X)`$. Its term indexed by $`Y`$ imposes exactly the two tests in (16), since $`p(\widetilde Y)=Y`$. On a term satisfying the big test, the lower rows of $`\widehat s`$ give
$`\bar\varpi(p(X_N^Y)-\mathrm{Inc}(f))=0`$. Dividing by a local chosen uniformizer as in (3) shows that the big block reduces to $`\mathrm{Inc}(f)`$ at every chosen place. Thus its $`f`$-row determinant is $`1`$ there, and every chosen-place factor of $`\chi`$ is $`\psi_w(1)=1`$. At every twist place the lift is the identity, since it is supported on the chosen places and their conjugates. The big $`f`$ rows there are precisely the $`e`$ rows of $`X`$. The product of the remaining factors of $`\chi`$ is therefore $`D_e(X)`$. This proves (16), with coefficient one per $`Y`$ and with no character assigned to the small datum. Zero terms require no division by a residue determinant.

The scalar from translating the first kernel variable by $`t_Y`$ is also exactly one. That integral lift reduces to the identity at the chosen places by (3), and is the identity at the twist places by support. Its archimedean part is the identity. The weight-and-tame formula therefore gives $`b(O)(\det t_Y)=1`$. The untwisted splitting character is also $`1`$ on a finite integral unit with identity archimedean part. The finite name-action formula for the first input now has determinant module $`1`$, character scalar $`1`$, and matrix substitution $`X\mapsto X\widetilde Y`$. Hence (16) is a sum of precisely the kernel translates at $`xt_Y`$, with no hidden scalar.

The split of the two kernel characters is verified as follows. Write $`m=2d`$; the admissible power condition on $`m`$ gives this exact division. We check $`m\le r`$ directly from the admissible size and power conditions. If $`m=2`$, then $`r=3^{e'+1}\ge3`$. Otherwise the power-of-two condition gives $`m\ge4`$. Write $`L_D`$ for the real scale denoted $`\log x`$ in the admissible datum $`D`$. Put $`a=\exp(L_D/2)`$. Then $`a\ge m/2\ge2`$ and $`r\ge\exp(5L_D)=a^{10}\ge2a\ge m`$. Thus the [definition of the rank](../definitions/grh_data_k.md) gives the untruncated identity $`k=r+1-m`$, so $`r=k+m-1`$. By [the row cardinality](../assets/grh_card_row_index.md) and [the auxiliary coordinate cardinality](../assets/grh_card_v.md), $`|n|=r+t`$. Consequently, with integer exponents,
```math
\left(j+\left\lfloor\frac{t+k-1}{2}\right\rfloor\right)
+\left(\frac m2-j\right)
=\left\lfloor\frac{t+k+m-1}{2}\right\rfloor
=\left\lfloor\frac{|n|}{2}\right\rfloor.
```
The character part of $`O`$ is the lift character $`\mu^0_{\vartheta,j}`$ by the auxiliary-pair definition. Thus
```math
\beta_{\vartheta,j}\,
\upsilon_{U(1)}^{m/2-j}=b(O). \qquad\text{(17)}
```
This remains valid when $`m/2-j`$ is negative. Finally, for $`y'=\overline{b\,y(h)}`$, coordinatewise conjugation gives $`\overline{y'}=b\,y(h)`$, and complex linearity of the plus letter-polynomial map puts $`b`$ inside the big kernel; the outer conjugation in (14) gives $`\bar b`$.

### Complementary-block polynomial identity

We adapt the complementary-block argument in [the shortness proof](grh_norm_sq_at_comparison_form_le.md), and reprove it here for the polynomial rather than the Gram norm. Denote the mixed Cartan matrix by $`\mathsf M`$ and its chosen integral left inverse by $`\Lambda`$. Let $`S_+`$ and $`S_-`$ be the plus and minus inclusion Schur matrices from the product-form definition. For arbitrary block vectors put $`Z(y,\eta)=(S_+y)\otimes(S_-\eta)`$. We claim
```math
\mathsf M\Lambda Z(y,\eta)=Z(y,\eta). \qquad\text{(18)}
```
To prove this, order the full coordinates by placing the big block first and the small block last. The top-vector axiom for the mixed Cartan embedding puts in its image the tensor of the initial plus highest evaluation vector and the reversed final minus highest evaluation vector. Transporting the original fixed enumeration to this order uses a permutation matrix. The intertwining axiom transports the image of $`\mathsf M`$ under this permutation; its determinant scalar is nonzero, so it does not change membership in the image. The columns-below hypotheses say that no plus tableau column reaches outside the initial big block and no minus column reaches outside the final small block. Thus the two resulting full-coordinate highest vectors are exactly $`S_+v_+`$ and $`S_-v_-`$ for highest vectors of the two block spaces. The minus vector uses the reversed ordering on its block.

The same intertwining axiom applied to a block diagonal family $`(u,v^{-\mathsf T})`$ puts every tensor
$`(S_+S_{k^+}(u)v_+)\otimes(S_-S_{k^-}(v)v_-)`$ in the image of $`\mathsf M`$, up to a nonzero determinant scalar. There is no inclusion determinant correction because the splitting has columns below its two blocks. These identities follow equally by multiplying the block inclusion matrices; the inverse transpose on the second block becomes $`v`$ in the minus factor. The exact [highest-vector cyclicity theorem](grh_highest_vector_cyclic.md) says that the Schur translates of each $`v_\pm`$ span its entire block space. Indeed apply its second alternative with determinant exponent zero to any linear functional vanishing on the translates. Conjugation permutes the unitary group, so its conjugate representation has the same orbit span. Choosing an injective order and its reversal supplies respectively $`v_+`$ and $`v_-`$. The theorem forces that functional to vanish on every vector, and finite-dimensional duality makes the span the whole space. The two group variables are independent, so the tensors of these translates span all $`Z(y,\eta)`$. Therefore every $`Z(y,\eta)`$ belongs to the image of $`\mathsf M`$. As $`\Lambda\mathsf M=I`$, this proves (18), including for the specified potentially noncanonical left inverse.

We also need the exact polynomial behavior of the two inclusions, not just preservation of their Gram norms. For either block $`B`$ with weight $`k`$, write $`J:B\hookrightarrow n`$ for its coordinate inclusion and $`S=S_k(\mathrm{Inc}(J))`$. Then
```math
\mathrm{poly}_{n,k}(S y)
=\mathrm{rename}_{J}\mathrm{poly}_{B,k}(y). \qquad\text{(19)}
```
Here is a check of all Gram normalizations in (19). It suffices by the existing [extension test on Weyl evaluation vectors](grh_ext_weyl_eval.md), with determinant exponent zero, to check $`y=\mathrm{ev}_B(A)`$ for arbitrary arrays $`A`$. The [Schur evaluation formula with zero determinant exponent](grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md) gives $`S y=\mathrm{ev}_n(\mathrm{Inc}(J)A)`$. The [polynomial of a Weyl evaluation vector](grh_to_poly_weyl_eval.md) identifies its polynomial with the minor-product kernel at the array $`\mathrm{Inc}(J)A`$. Matrix multiplication gives
$`(\mathrm{Inc}(J)A)^{\mathsf T}X=A^{\mathsf T}\mathrm{Inc}(J)^{\mathsf T}X`$.
All minor factors have height strictly below $`|B|`$, and the multiplicities in the extra full-space heights vanish by columns below. This kernel is therefore exactly the smaller-block kernel after the indicated row renaming. Applying the same polynomial-evaluation identity on the smaller block proves (19) on evaluation vectors, and the extension test proves it for all $`y`$. Both Schur maps have zero determinant exponent by the splitting hypothesis, as required by the Schur evaluation formula. The polynomial-evaluation identity uses the actual integer Weyl Gram matrices, so (19) includes their normalization.

The entries of $`\mathsf M`$ and $`\Lambda`$ are integral. The inclusion matrices $`S_\pm`$ are real, which is all that is needed here: the Weyl evaluation polynomials have integer coefficients, and the evaluation identity above gives, for every array $`A`$, $`\overline S\mathrm{ev}_B(A)=\overline{S\mathrm{ev}_B(\bar A)}=\overline{\mathrm{ev}_n(\mathrm{Inc}(J)\bar A)}=\mathrm{ev}_n(\mathrm{Inc}(J)A)=S\mathrm{ev}_B(A)`$. The extension test therefore gives $`\overline S=S`$. Thus all four matrices commute with coordinatewise conjugation. By the definitions of the harmonic and tensor polynomial maps and (18),
```math
\begin{aligned}
P_O^{\mathrm{harm}}(\overline{\Pi(y,\eta)})
&=P_O^{\otimes}(\mathsf M\Lambda Z(\bar y,\bar\eta))
=P_O^{\otimes}(Z(\bar y,\bar\eta))\\
&=\mathrm{poly}^{\varepsilon_O,1}_{n,k^+}(S_+\bar y)\,
\mathrm{poly}^{\varepsilon_O,-1}_{n,k^-}(S_-\bar\eta)\\
&=\mathrm{rename}_{\varepsilon\circ\mathrm{inl}}
\mathrm{poly}^{\varepsilon_O,1}_{k^+}(\bar y)\,
\mathrm{rename}_{\varepsilon\circ\mathrm{inr}}
\mathrm{poly}^{\varepsilon_O,-1}_{k^-}(\bar\eta). \qquad\text{(P)}
\end{aligned}
```
The middle equality expands the two finite coordinate sums defining $`P_O^{\otimes}`$ on a pure tensor. The final equality is (19) followed by the Fock-letter substitution. Row renaming commutes with that substitution, since it changes the row coordinate only, whereas its conditions on signs and order concern the column coordinate. This proves (P).

### The glued class-sum expansion

Apply (14) with $`h=\mathrm{diag}_\varepsilon(h_1,g_c)`$ and $`v=\Pi(y',\eta_{i,c})`$, where $`y'=\overline{b\,y_{\vartheta,j,i}(h_1)}`$. Substitute (P). Formula (16), linearity of the residue datum, and [bilinear kernel evaluation](grh_mod_kernel_bilin_apply.md) turn the full kernel into a finite sum over $`Y\in\Gamma`$. The first-input name-action calculation following (16) identifies its term with evaluation at $`xt_Y`$. The character identity (17) and [factorization under a direct sum in the second space](grh_mod_kernel_sum_right.md) factor that term into its big and small kernels. The standard definite space is the orthogonal sum of the two standard definite blocks after relabelling by $`\varepsilon`$; [coordinate relabelling of a modulus kernel](grh_mod_kernel_reindex.md) supplies exactly that relabelling for both the data and polynomial factors, with no determinant scalar.

Initially both factors can be read at the modulus $`M^2Q`$. The small datum in (16) is the pullback of the inclusion indicator modulo $`M^2`$. The inclusion of ideals $`M^2Q\subseteq M^2`$ and [compatibility of the modulus datum with reduction](grh_mod_datum_factor.md) replace that factor by the kernel at $`M^2`$. Its character and minus polynomial are exactly those defining $`H_{i,c}`$; $`a_O`$, the signs, ordering and minus weight are independent of the twist. The big factor remains at $`M^2Q`$, has column datum $`\Psi_{\widehat s,f}`$, character $`\beta_{\vartheta,j}`$, and plus polynomial at $`\overline{y'}=b\,y_{\vartheta,j,i}(h_1)`$. Complex linearity in that polynomial contributes the scalar $`b`$. Thus the point-form result is precisely
```math
\Theta\bigl(\Pi^{V_\vartheta,L_{\vartheta,i}}_{(h_1,g_c),\,\overline{b\,y_{\vartheta,j,i}(h_1)}}(\eta_{i,c})\bigr)(x)
=\overline{b_i b}\sum_{Y\in\Gamma}
\overline{K_i(xt_Y,h_1)H_{i,c}(xt_Y)}, \qquad\text{(20)}
```
where $`K_i(x,h_1)`$ denotes the big kernel summand in the definition of $`C_i(x)`$ with unscaled vector $`y_{\vartheta,j,i}(h_1)`$. The lattice scalar is $`b_i`$ by its twist independence. No inner class sum has yet been interchanged with an integral.

Now take the weighted class sum over $`h_1`$ at $`K_{\vartheta,i}`$. It is finite, with rational real weights, as proved above; hence it commutes with the linear auxiliary transform, finite sums and conjugation. The factor $`H_{i,c}(xt_Y)`$ is independent of $`h_1`$. The sum of $`K_i(xt_Y,h_1)`$ with those exact weights is $`C_i(xt_Y)`$ by the coset-kernel-sum definition. Therefore (20) yields (G), with exactly its scalar and congruence group. This completes the glued class-sum identity.

### Completing the pairing identity


We have proved (G), (A) and (5). The hypothesis is $`f_i=\kappa C_i`$. By (4), every summand of (G) satisfies the pointwise identity
```math
\bar\kappa\,\overline{F(x)}\,
\overline{C_i(xt_Y)H_{i,c}(xt_Y)}
=\overline{F(xt_Y)f_i(xt_Y)H_{i,c}(xt_Y)}
=U_{i,c}(xt_Y). \qquad\text{(6)}
```
This uses multiplicativity of complex conjugation, not division by $`\kappa`$. It is valid even at $`\kappa=0`$.

Multiplication of a totalized complex Bochner integral by a constant commutes with that integral: for a nonzero scalar integrability is equivalent before and after scalar multiplication, and for scalar zero both sides are zero. Apply this rule to (1), then substitute the pointwise finite expansion (2), then (G) and (6). At this point every summand on the resulting right side is integrable by (A) and (5); only now distribute the integral over the finite sets $`\mathcal M_j`$, $`\mathcal C`$ and $`\Gamma`$. The result is
```math
\bar\kappa\,\langle F,F_\vartheta^*(g_\vartheta\zeta)\rangle
=A\sum_{i,c}\overline{b_i b}\sum_{Y\in\Gamma}
\int U_{i,c}(xt_Y)\,d\mu_j(x)
=\#\Gamma\,A\bar b\sum_i\bar b_i\sum_c\int U_{i,c}(x)\,d\mu_j(x). \qquad\text{(7)}
```
The last equality uses (5); the sum of a constant over the finite group is exactly its cardinality times that constant. No division by the group order occurs. Finally the finite sum over $`c`$ is integrable term by term by (A), and
```math
\sum_c U_{i,c}(x)
=\overline{F(x)f_i(x)}\sum_c\overline{H_{i,c}(x)}
=\overline{F(x)f_i(x)}\,\theta_j^\circ(\zeta_{i,\bullet})(x).
```
Substitute this into (7), then restore $`A=q^{\ell(V_1)}`$, $`b=\beta_1`$ and $`b_i=\beta_{L_{1,i}}`$. This gives exactly the target's scalar, sum and integral, with no lost conjugation.


## Formalization

```lean
lemma inner_adjoint_comparisonForm {κ} (e : ∀ i g, D.fNatural j i g =
  κ * cosetKernelSum _ (bigChar ϑ j) ((splittingV j ϑ).stackOverGenScalar i.1)
  (.trans inl inl) (lineMultiplier ϑ j i) g) F ζ : conj κ * inner ℂ F ((D.goodLift ϑ j).adjoint
  (comparisonForm j ϑ ζ)) = Nat.card (splittingV j 1).congruenceGroup * D.gProd ^
  (splittingV j 1).loss * conj (lineScale j).1 * ∑ i, conj (glueLattice j 1 i).1.weilScalar *
  ∫ g, conj (F.1.1 g * D.fNatural j i g) * tableTheta j (ζ ⟨i, ·⟩) g ∂(D.spaceW j).quotMeasure
```
