---
type: lemma
title: "An invariant admissible combination for the unfolded theta-lift period"
status: draft
source:
  kind: note
depends_on: [grh_m_eq_two_mul_varrho_add_two, grh_card_y_le, grh_filling_fits, grh_exists_stage_cut, grh_exists_integral_eq_sum_over_cut, grh_div_mem_integral_away, grh_is_arrow_datum_y, grh_is_generic_unfold_stage, grh_integral_bessel_group_unfold, grh_unfold_stage_update, grh_pi_g_bar_ne_zero, grh_chosen_level_inf_trivial_on_le, grh_principal_level_le_chosen_level, grh_abs_norm_pi_g_bar, grh_snd_mem_bessel_fin, grh_cover_multiplicity_smul, grh_bind, grh_coe_form_lift, lib_adelic_quotient_finite_volume_reductive, grh_integral_quot_measure_tsum, grh_theta_kernel_moderate_growth, grh_adelic_cutoff_finite_volume_level, grh_integral_lift_eq_integral_descent, grh_exists_cutoff_class_unip, grh_grading_incl_x_mem_bessel_group, grh_is_box_partition_epsilon, grh_is_open_level_of, grh_mem_kf_iff, grh_nonempty_modulus_places, grh_pair_theta_mod_datum_decay, grh_rel_index_ne_zero_of_is_level, grh_rel_index_principal_level_le]
uses_definitions: [grh_grading_2, grh_space_y, grh_data_u3f1, grh_level_y, grh_is_admissible_comb, grh_cut_bound, grh_column_level, grh_grading_y, grh_type_kernel, grh_param_y, grh_ramified_columns, grh_chosen_level, grh_unfold_stage, grh_rat_bessel, grh_lift_chain_y, grh_poincare, grh_cover_multiplicity, grh_bessel_fin, grh_parameters_2, grh_data_2, grh_signs_y, grh_space_quot_measure, grh_subgroup_qms, grh_data_tame_char, grh_integral_away, grh_incl_x_fin, grh_column_coords, grh_bessel_group, grh_g_prod, grh_data_lift_y, grh_theta_kernel_y, grh_bessel_measure, grh_principal_level, grh_af, grh_bessel_system, grh_class_cutoff, grh_data_level_places, grh_datum_y, grh_form_lift, grh_grading_is_generic, grh_level_modulus, grh_mod_datum, grh_mod_kernel, grh_rapid_functions, grh_space_form, grh_unfold_step, grh_weighted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isAdmissibleComb_unfolding"
  module: "New.Seesaw.SeesawTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/SeesawTheorem.lean"
  lines: "81-126"
  statement_hash: "1f6c9475ff8b"
  proof_hash: "48c82dd8ca1f"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ an admissible datum over $`P`$. Write $`E=E_D`$, $`V_i=Y^{(D)}(i)`$, and $`m=2\varrho+2=m_D`$, where $`\varrho`$ is the index parameter of $`D`$. Let $`G_i=G_{\infty,i}\times G_{f,i}`$ be the adelic group in the frame of $`V_i`$, where $`G_{\infty,i}=G_\infty(E,\epsilon_{Y_{\bullet}}(i))`$ and $`G_{f,i}=G_f(E,I_{Y,D}(i))`$. Let $`e_i`$ be the archimedean type kernel for the doubled Harish–Chandra parameter of $`D`$ at stage $`i`$ and $`\epsilon_{Y_{\bullet}}(i)`$, and let $`\mu_i=\mu_{V_i}`$ on $`G_i`$.

Fix $`k\in\mathbb N`$ with $`k\le m`$, a finite index type $`X`$, and a grading $`\mathcal Y`$ of $`V_k`$ with parameters $`(N_{\mathrm{lev}},X,s)`$, with $`N_{\mathrm{lev}}`$ viewed in $`E`$ and $`s=\max(2\varrho+1-k,0)`$ in $`\mathbb N`$. Let $`\mu_{\mathcal Y}`$ be the cutoff-weighted measure on $`G_k`$ for the rational Bessel subgroup $`B_{\mathcal Y}(E)`$. For every function $`a:\prod_{i\in\mathbb N}G_{\infty,i}\to\mathbb C`$, there exists $`\kappa\in\mathbb C`$ with the following property.

For every $`\vartheta\in \mathrm{Tame}(D)`$, with finite place set $`Q`$, put $`J_i=K^Y_D(\vartheta,i)`$ and $`q_\vartheta=\mathrm{level\,norm}(\vartheta)=\prod_{v\in Q}|\mathcal O_E/\mathfrak p_v|`$. Write $`[x]`$ for the coset $`xJ_i`$ in the appropriate coordinate. Let $`U_i`$ be the subgroup of $`G_{f,i}`$ whose component at every finite place $`v`$ with $`q_\vartheta\notin\mathfrak p_v`$ lies in $`\mathrm{GL}_{I_{Y,D}(i)}(\mathcal O_{E_v})`$. For every complex vector space $`M`$ and every function $`S:\prod_{i\in\mathbb N}(G_{f,i}/J_i)\to M`$, there exists $`w\in M`$ satisfying all three conditions below.

1. There is a finitely supported coefficient family $`r:\prod_{i\in\mathbb N}U_i\to\mathbb C`$ such that $`w=\sum_x r(x)S(([x_i])_i)`$. Every $`r(x)`$ is integral away from $`q_\vartheta`$, meaning that its image under every ring homomorphism $`\mathbb C\to\mathbb C_p`$ has $`p`$-adic norm at most one for every prime $`p`$ coprime to $`q_\vartheta`$. If $`Q=\varnothing`$, then $`\sum_x|\sigma(r(x))|\le (B_{\mathrm{cut}})^k`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. Both sums run over the finite support of $`r`$.

2. For every family $`b`$ with $`b_i\in K^{\mathrm{col}}_D(i)`$ and every complex-linear endomorphism $`\omega`$ of $`M`$, suppose that $`\omega(S(q))=S((h_iq_i)_i)`$ for every $`q\in\prod_i(G_{f,i}/J_i)`$, where $`h_i=i_{\mathcal Y_i,f}(b_i)`$ for $`i<k`$, with $`\mathcal Y_i`$ the chosen grading of $`D`$ at stage $`i`$, and $`h_i=1`$ for $`i\ge k`$. Then $`\omega(w)=w`$.

3. For every $`z\in \mathcal A(V_k,\overline{e_k})`$, every ramified column $`\phi\in \mathcal C_{\mathrm{ram}}`$, and every complex-linear map $`L:M\to\mathbb C`$, assume the following implication for every $`\xi\in\prod_{i\in\mathbb N}G_{\infty,i}`$ and $`y\in\prod_{i\in\mathbb N}G_{f,i}`$ with $`y_m=1`$ and $`y_0\in K_{D,\mathrm{chosen}}`$. If $`F=F^{\mathrm{unf}}(\vartheta,\phi,\xi,y,k,\mathcal Y)\,z`$ is integrable for $`\mu_{\mathcal Y}`$, then

   $`\displaystyle \int_{G_k}F\,d\mu_{\mathcal Y}=a(\xi)L\bigl(S(([y_i])_i)\bigr).`$

Under this assumption,

```math
\int_{G_k} z\,\bigl(\Theta^Y(\vartheta,k)(\mathcal P_D(\phi))\bigr)\,d\mu_k=\kappa L(w).
```

Products of functions are pointwise. The integrals use the specified measures on $`G_k`$ and the convention that the Bochner integral is zero for a nonintegrable integrand.

## Proof

Write $`C=B_{\mathrm{cut}}(D)`$, $`\mathcal P\phi=\mathcal P_D(\phi)`$, and $`\mathcal L_{\vartheta,i}=\Theta^Y(\vartheta,i)`$. Write $`x[j\leftarrow t]`$ for the family obtained from $`x`$ by replacing coordinate $`j`$ by $`t`$. Induct on $`k`$, allowing the finite index type, the grading of the prescribed length, and the function $`a`$ to vary.

At stage zero take $`\kappa=a(\mathbf 1)`$ and $`w=S(([1])_i)`$. The identity family belongs to $`\prod_i U_i`$. Its sole coefficient is $`1`$, which satisfies condition 1 with bound $`C^0=1`$. The coordinate action in condition 2 is the identity in every coordinate, so an endomorphism as in condition 2 fixes $`S(([1])_i)`$.

For condition 3, we have $`\phi\in\mathcal C_{\mathrm{ram}}\subseteq\mathcal C_D`$. Write $`\Gamma=\Gamma_{V_0}`$ and $`\Delta=B_{\mathcal Y}(E)=\Gamma\cap B_{\mathcal Y}`$. At stage zero, the lift is the inclusion of principal-level forms ([Definition A.334](../definitions/grh_lift_chain_y.md)). By [Definition A.690](../definitions/grh_poincare.md), the filling formula for $`\mathcal P\phi`$ sums the seeds $`W_\alpha=W^{\mathrm{cut}}(\alpha)`$ over $`\Gamma`$ with coefficients $`\mathrm{coord}_D(\phi)_\alpha`$. By the stage-zero fit ([The filling data fit the space and lattice at stage zero](grh_filling_fits.md)), the stage-zero unfolded function sums the same seeds over $`\Delta`$ with the same coefficients. The Poincaré-series definition also gives the pointwise bound $`\sum_{\gamma\in\Gamma}|W_\alpha(\gamma g)|\le M_\alpha`$ for all $`g\in G_0`$. The base unfolding formula of [Definition A.332](../definitions/grh_unfold_stage.md) holds in particular for the two identity families.

Each seed is measurable. Its full local Bessel factors are continuous by the definition of a Bessel system ([Full and Cut Bessel Functions with Schur Bounds and Band Limits](../definitions/grh_bessel_system.md)). Its class cutoff is the product of the chosen counting cutoff for the frame-fixing class subgroup and the chosen box partition, both measurable. See [Archimedean cutoff attached to a double coset class](../definitions/grh_class_cutoff.md), [Discreteness and a counting-measure cutoff for the archimedean image of a class unipotent subgroup](grh_exists_cutoff_class_unip.md), and [Hilbert's epsilon selects a box-partition weight](grh_is_box_partition_epsilon.md). The box-partition result applies because the filling is admissible and $`E`$ contains a primitive $`5040`$th root of unity ([Definition A.690](../definitions/grh_poincare.md)). The finite support test is membership in a translate of the standard principal level. This level is open by [Lemma A.148](grh_is_open_level_of.md), applied to the trivial reduction subgroup at the finitely many chosen places.

The finite adelic matrix group is the restricted product of the local matrix groups over their compact open integral subgroups ([Definition A.98](../definitions/grh_af.md)). The places are countable, and the local factors are locally compact, second-countable and Hausdorff. These properties pass to the restricted product, to its closed unitary subgroup, and to $`G_0`$ after adjoining the archimedean factors. The diagonal $`E`$ is discrete in $`\mathbb A_E`$. Indeed, an element integral at every finite place with absolute value less than one at every infinite place is zero, by the absolute norm of an algebraic integer. Applying this entrywise gives discreteness of the rational matrices, and conjugation by the adelic frame gives discreteness of $`\Gamma`$. Its subgroup $`\Delta`$ is also discrete, and both are countable. Part 3 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) gives normalized counting cutoffs for both actions on $`G_0`$. Part 5 gives $`\mu_0(G_0)<\infty`$ (see also [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.8 and 5.7(4), §5, pp. 21–22 (general case)]). The choice predicates in [Definition A.155](../definitions/grh_space_quot_measure.md) and [Cutoff-weighted measure for a subgroup action](../definitions/grh_subgroup_qms.md) specify the cutoffs and the weighted measures in the statement.

Let $`\mu_G`$ be the designated Haar measure on $`G_0`$, so $`\mu_0=\beta_\Gamma\mu_G`$. Tonelli's theorem and left invariance give

```math
\int_{G_0}\sum_{\gamma\in\Gamma}|W_\alpha(\gamma g)|\,d\mu_0(g)
=\int_{G_0}|W_\alpha(u)|\sum_{\gamma\in\Gamma}\beta_\Gamma(\gamma^{-1}u)\,d\mu_G(u)
=\int_{G_0}|W_\alpha|\,d\mu_G.
```

The left side is bounded by $`M_\alpha\mu_0(G_0)`$. Since $`z`$ is bounded and measurable, $`zW_\alpha`$ is Haar-integrable. Apply [Unfolding a subgroup orbit sum against cutoff-weighted Haar measure](grh_integral_quot_measure_tsum.md) to $`zW_\alpha`$ on $`G_0`$, first for $`\Gamma`$ and then for $`\Delta`$. The sums are absolutely convergent by the pointwise bound for $`\Gamma`$ and the inclusion $`\Delta\le\Gamma`$. Left $`\Gamma`$-invariance of $`z`$ lets it factor out of either orbit sum (Complex vector space of adelic automorphic forms of type $`e`$ [↗](../definitions/grh_space_form.md)). Each weighted integral equals $`\int_{G_0}zW_\alpha\,d\mu_G`$. Summing with the finitely many Bessel coordinates gives equality of the two periods and integrability for $`\mu_{\mathcal Y}`$. The assumed stage-zero period formula at $`\xi=y=\mathbf 1`$ gives $`a(\mathbf 1)L(w)`$, since $`y_m=1`$ and $`y_0\in K_{D,\mathrm{chosen}}`$.

Now take $`k=j+1\le m`$. Since $`m=2\varrho+2`$ by [Lemma A.400](grh_m_eq_two_mul_varrho_add_two.md), the chosen grading $`\mathcal Y_j`$ exists and has length $`m-1-j`$ by [Definition A.326](../definitions/grh_grading_y.md). The target length is $`\max(m-2-j,0)`$, as required by [One-Step Unfolding of the Bessel Period of a Theta Integral](grh_integral_bessel_group_unfold.md), including when $`j=m-1`$. Write $`B=B_{\mathcal Y_j}`$, $`B_f=B_{\mathcal Y_j,f}`$, and $`K_{0,j}=K_f(E,I_{Y,D}(j))`$. By [Finite stage cuts with covering multiplicities dividing powers of the level norm](grh_exists_stage_cut.md), choose an open subgroup $`A\le K_{0,j}`$ containing $`i_{\mathcal Y_j,f}(K_D^{\mathrm{col}}(j))`$. For each $`\vartheta`$ the lemma supplies a finite set $`T=T_\vartheta\subseteq G_{f,j}/J_j`$. Put $`c(t)=\mathrm{mult}_{\mathrm{cover}}(B_f,A,T,t)`$. The set $`T`$ is invariant under $`B_f\cap A`$, and every representative of $`t\in T`$ is in $`U_j`$ and, when $`j=0`$, in the chosen level. The multiplicity $`c([u])`$ divides a power of the positive integer $`q_\vartheta`$ if $`[u]\in T`$, or if a stage-$`j`$ unfolded function for a ramified column and a family with $`y_0`$ in the chosen level is nonzero at a point with finite component $`u`$. In either case $`c([u])>0`$.

For each archimedean family $`\xi`$, apply [Unfolding a Bessel period into a finite coset sum](grh_exists_integral_eq_sum_over_cut.md) with the grading $`\mathcal Y_j`$, the level $`A`$, and the function $`v\mapsto a(\xi[j\leftarrow v])`$. Choose the scalar it supplies as $`a_-(\xi)`$. Its uniformity over the twist, the cut $`T_\vartheta`$, and the integrands lets us choose $`a_-`$ before these inputs. Apply the induction hypothesis with $`\mathcal Y_j`$ and $`a_-`$ to choose $`\kappa`$.

Fix $`\vartheta`$, $`M`$, and $`S`$. For a family of cosets $`q`$, define

```math
S_-(q)=\sum_{t\in T}c(t)^{-1}S(q[j\leftarrow t]).
```

Take $`w`$ from the stage-$`j`$ conclusion for $`S_-`$. For each family $`x\in\prod_i U_i`$, choose a representative $`u_t\in U_j`$ for each $`t\in T`$ and realize the terms of $`S_-(([x_i])_i)`$ on the families $`x[j\leftarrow u_t]`$. Each coefficient $`c(t)^{-1}`$ is integral away from $`q_\vartheta`$ by [Integrality of a quotient away from a modulus](grh_div_mem_integral_away.md).

If $`Q=\varnothing`$, then $`q_\vartheta=1`$, $`c(t)=1`$ for all $`t\in T`$, and $`U_j=K_{0,j}`$ by [Lemma A.133](grh_mem_kf_iff.md). Put $`\pi_0=\overline{\pi_G}\ne0`$, using Nonvanishing of the conjugate of $`\pi_G`$ [↗](grh_pi_g_bar_ne_zero.md). The principal level $`K(\pi_0)`$ of [Definition A.149](../definitions/grh_principal_level.md) lies in the chosen level by Principal congruence level of any multiple of $`\overline{\pi_G}`$ lies in the chosen level [↗](grh_principal_level_le_chosen_level.md). It therefore lies in $`J_j`$, since the twist-place condition is vacuous ([The chosen level intersected with local triviality lies in the combined congruence subgroup](grh_chosen_level_inf_trivial_on_le.md)). The map $`t\mapsto u_tK(\pi_0)`$ is injective, since equality of these cosets implies equality modulo $`J_j`$.

For the index bound ([Index bound for a principal congruence subgroup of the finite adelic unitary group](grh_rel_index_principal_level_le.md)), the diagonal map induces an isomorphism

```math
\mathcal O_E/(\pi_0)\cong\widehat{\mathcal O}_E/\pi_0\widehat{\mathcal O}_E.
```

Its kernel before passing to the quotient is $`(\pi_0)`$, because divisibility at every finite place makes $`b/\pi_0`$ integral for $`b`$ in the kernel. For surjectivity, use local residues at the prime powers dividing $`(\pi_0)`$ and combine them by the Chinese remainder theorem. Matrix reduction has kernel $`K(\pi_0)`$, so the index is at most the number of matrices over the residue ring. By Absolute norm of the principal ideal generated by the conjugate of $`\pi_G`$ [↗](grh_abs_norm_pi_g_bar.md), [Lemma A.461](grh_card_y_le.md), and [Definition A.301](../definitions/grh_cut_bound.md), this gives

```math
|T|\le [K_{0,j}:K(\pi_0)]
\le \mathrm{Nm}((\pi_0))^{|I_{Y,D}(j)|^2}
=g_{\mathrm{lev}}(D)^{f_D|I_{Y,D}(j)|^2}
\le g_{\mathrm{lev}}(D)^{f_D n_D(m_D)^2}=C,
```

where the last inequality uses the rank bound and $`g_{\mathrm{lev}}(D)\ge1`$. In this case each inner combination has sum of coefficient norms at most $`C`$ under every field automorphism.

For every twist, apply [Composition of admissible linear combinations](grh_bind.md) with denominators $`1`$ to combine the inner combinations with the stage-$`j`$ combination for $`w`$. This gives a finite expression for $`w`$ in values of $`S`$ on coset families from $`\prod_i U_i`$, with all coefficients integral away from $`q_\vartheta`$. When $`Q=\varnothing`$, the coefficient-norm bound under every field automorphism is $`C^jC=C^{j+1}`$. This proves condition 1.

For condition 2, let $`A_b^{(d)}`$ denote the action on the coordinates $`i<d`$. Suppose $`\omega S=S\circ A_b^{(j+1)}`$ and put $`p=i_{\mathcal Y_j,f}(b_j)`$. The stage cut gives $`p\in A`$. The definite factor maps into $`B`$, and its finite component lies in $`B_f`$, by [The definite unitary factor maps into the Bessel subgroup](grh_grading_incl_x_mem_bessel_group.md) and [The finite component of a Bessel group element lies in the finite Bessel subgroup](grh_snd_mem_bessel_fin.md). Thus $`p\in B_f\cap A`$ and $`t\mapsto pt`$ permutes $`T`$. By [Cover multiplicity is invariant under left translation by the subgroup](grh_cover_multiplicity_smul.md), $`c(pt)=c(t)`$. The identity

```math
A_b^{(j+1)}(q[j\leftarrow t])=(A_b^{(j)}q)[j\leftarrow pt]
```

and linear reindexing give $`\omega S_-=S_-\circ A_b^{(j)}`$. The stage-$`j`$ invariance gives $`\omega(w)=w`$.

For condition 3, fix $`z`$, $`\phi`$, and $`L`$ and assume the stage-$`(j+1)`$ period implication. The chosen places above $`g_0`$ or $`g_1`$ and the twist places in $`Q`$ form a finite family ([Level places attached to admissible data and a tame character](../definitions/grh_data_level_places.md)). By the reduction description of $`J_j`$ in [Definition A.324](../definitions/grh_level_y.md) and the openness test of [Lemma A.148](grh_is_open_level_of.md), $`J_j`$ is an open subgroup of $`G_{f,j}`$ contained in $`K_{0,j}`$. Its index $`I_j=[K_{0,j}:J_j]`$ is finite by [Nonzero relative index of a level subgroup](grh_rel_index_ne_zero_of_is_level.md).

Put $`f=\mathcal L_{\vartheta,j}(\mathcal P\phi)`$ and let $`K_j(g,h)`$ denote the stage-$`j`$ kernel evaluated at the fixed datum $`\varphi^Y_{\vartheta,j}`$. Since $`j<m`$, the forward and swapped arrows apply to $`f`$ of type $`e_j`$ and $`z`$ of type $`\overline{e_{j+1}}`$ ([Forward and reverse theta lifts for consecutive spaces in the Y-chain](grh_is_arrow_datum_y.md)). Let $`z_-`$ be $`I_j`$ times the swapped form lift of $`z`$. It is of type $`\overline{e_j}`$. On each arrow the two left inverses in [The chosen bilinear theta lift on spaces of automorphic forms](../definitions/grh_form_lift.md) act as identities on the underlying rapid function and on the ordinary theta lift in the target form space.

To justify the interchange of integrals, use the decay estimate for the actual modular datum (Adelic datum for the lift from $`Y_j`$ to $`Y_{j+1}`$ [↗](../definitions/grh_datum_y.md)). Its modulus is $`\mathfrak m_{\vartheta,1}`$, the product of the chosen-place primes and the primes in $`Q`$. It is nonzero and coprime to its conjugate by [Definition A.229](../definitions/grh_level_modulus.md). [Lemma A.426](grh_nonempty_modulus_places.md) with exponent $`1`$ and flag true gives a finite prime divisor even when $`Q=\varnothing`$. The residue function is the indicator of the block inclusion $`B_j`$ from the source coordinates into the target coordinates. Projection to the first summand is a left inverse of $`B_j`$ over $`\mathcal O_E/\mathfrak m_{\vartheta,1}`$, so every matrix in the support has a left inverse. The Fock vector $`v_j`$ is a polynomial in signed coordinates times a Gaussian, and $`\|v_j\|_{(N)}<\infty`$ for every $`N`$ ([Weighted norm on the Fock space](../definitions/grh_weighted_norm.md)). In the modular datum construction, inflation of this residue function tests the same local integrality and reduction conditions. The naming map and the integrated Heisenberg action on the vacuum then give exactly the stage datum, by [Definition A.273](../definitions/grh_mod_kernel.md) and [Modulus datum on the Hermitian Hom space](../definitions/grh_mod_datum.md). The rank-twist characters of the stage kernel are continuous and circle-valued and are trivial on rational points ([Theta kernel for consecutive spaces in the Y-chain](../definitions/grh_theta_kernel_y.md)).

Apply [rapid decay in the first variable of the theta kernel for modular data](grh_pair_theta_mod_datum_decay.md) with source exponent zero. For this fixed datum there are $`D_j\ge0`$ and $`d_j\in\mathbb N`$ such that

```math
|K_j(g,h)|\le D_j\,\mathrm{ht}_{V_{j+1}}(h)^{d_j}
\qquad(g\in G_j,\ h\in G_{j+1}).
```

Indeed, take the absolute value of the constant in the estimate and multiply by the finite weighted norm of $`v_j`$. The form $`f`$ is bounded, and the swapped arrow makes $`|z(h)|\mathrm{ht}_{V_{j+1}}(h)^{d_j}`$ bounded by the rapid decay condition ([Subrepresentation of rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md)). Hence $`z(h)K_j(g,h)f(g)`$ is bounded and jointly continuous. Both quotient measures have finite mass by part 5 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), so the product is absolutely integrable for $`\mu_j\otimes\mu_{j+1}`$ in the variables $`(g,h)`$.

Fubini's theorem equates the pairing with the forward lift and the pairing with the swapped lift, whose kernel has the variables exchanged. Multiply by $`I_j`$ and use the chain recursion of [Definition A.334](../definitions/grh_lift_chain_y.md) and the agreement of the form lifts with their integrals on the two arrows. By Index-normalized theta lift from forms on $`Y_j`$ to forms on $`Y_{j+1}`$ [↗](../definitions/grh_data_lift_y.md), this gives

```math
\int_{G_{j+1}}z\,\mathcal L_{\vartheta,j+1}(\mathcal P\phi)\,d\mu_{j+1}
=\int_{G_j}z_-\,\mathcal L_{\vartheta,j}(\mathcal P\phi)\,d\mu_j.
```

To check the stage-$`j`$ period implication for $`S_-`$, fix $`\xi,y`$ with $`y_m=1`$ and $`y_0\in K_{D,\mathrm{chosen}}`$. Let $`U`$ be the corresponding stage-$`j`$ unfolded function for $`\mathcal Y_j`$ and suppose $`Uz_-`$ is integrable for $`\mu_{\mathcal Y_j}`$. By [Genericity at every bounded unfolding stage](grh_is_generic_unfold_stage.md), $`U`$ is generic in the sense of [Genericity for a graded adelic unitary group](../definitions/grh_grading_is_generic.md). The form $`z_-`$ is automorphic. Wherever $`(Uz_-)(g)\ne0`$, the function $`U`$ is nonzero, so the stage-cut property gives $`c([g_f])>0`$.

For $`u=(v,h)\in G_j`$ with $`[h]\in T`$, let $`U'`$ be the stage-$`(j+1)`$ unfolded function for $`\mathcal Y`$ and the updated families $`\xi[j\leftarrow v]`$ and $`y[j\leftarrow h]`$. By [Invariance of an unfolding stage under updates at or after that stage](grh_unfold_stage_update.md), the stage-$`j`$ function is unchanged by these updates. [Definition A.332](../definitions/grh_unfold_stage.md) therefore gives the one-step unfolding of $`U`$ at $`u`$ ([The unfolded Bessel-period function](../definitions/grh_unfold_step.md)). Its twists and datum agree with those of $`K_j`$ by the formulas in [Theta kernel for consecutive spaces in the Y-chain](../definitions/grh_theta_kernel_y.md). By the swapped arrow, $`z`$ is rapid and automorphic. Applying [One-Step Unfolding of the Bessel Period of a Theta Integral](grh_integral_bessel_group_unfold.md) gives integrability of $`U'z`$ and identifies its period with the integral on $`B`$ of $`U(ru)`$ times the swapped integral lift at $`ru`$. Multiplying by $`I_j`$ gives

```math
\int_B (Uz_-)(ru)\,d\mu_{\mathcal Y_j}^{B}(r)
=I_j\int_{G_{j+1}}U'z\,d\mu_{\mathcal Y},
```

where $`\mu_{\mathcal Y_j}^{B}`$ is the Bessel measure on $`B`$ ([Cutoff-weighted Haar measure on the Bessel subgroup](../definitions/grh_bessel_measure.md)).

The update preserves $`y_m=1`$ because $`j<m`$. It preserves the chosen-level condition at zero because either $`j>0`$ or $`j=0`$ and every representative of a coset in $`T`$ belongs to the chosen level. The assumed stage-$`(j+1)`$ period implication therefore evaluates the right-hand side as

```math
I_j\,a(\xi[j\leftarrow v])\,L\bigl(S(([y_i])_i[j\leftarrow[h]])\bigr).
```

This is the translated Bessel period hypothesis of the finite coset-sum lemma for $`Uz_-`$, with coset function $`t\mapsto L(S(([y_i])_i[j\leftarrow t]))`$. The other hypotheses hold by openness of $`J_j`$, cut invariance, nonzero multiplicity on the nonzero set, genericity of $`U`$, automorphy of $`z_-`$, and the assumed integrability of $`Uz_-`$. Applying [Unfolding a Bessel period into a finite coset sum](grh_exists_integral_eq_sum_over_cut.md) and using linearity of $`L`$ gives

```math
\int_{G_j}Uz_-\,d\mu_{\mathcal Y_j}
=a_-(\xi)\sum_{t\in T}c(t)^{-1}L\bigl(S(([y_i])_i[j\leftarrow t])\bigr)
=a_-(\xi)L\bigl(S_-(([y_i])_i)\bigr).
```

Thus the stage-$`j`$ period implication holds. The induction hypothesis evaluates the pairing with $`z_-`$ as $`\kappa L(w)`$, and the Fubini identity gives the required stage-$`(j+1)`$ pairing. This completes the induction.

*Results from the literature on which this result depends:* Finite volume of adelic quotients of reductive and unitary groups [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.8 and 5.7(4), §5, pp. 21–22 (general case)].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/SeesawTheorem.lean#L81-L126)

```lean
/-- Given a, some κ works for all ϑ, S: an admissible combination w of values of S (denominator 1,
size cutBound^k), fixed by linear maps inducing the level action on S, has ∫ z·lift^k(𝒫φ) = κL(w)
for ramified φ and linear L, if the integrable periods of z·`Data.unfoldStage` at (ξ, y), y₀ of
level g, y_m = 1, equal a(ξ)L(S(y)). -/
lemma exists_isAdmissibleComb_unfolding k l {X s} [Fintype X] (Y : Grading (D.spaceY k) _ X s) (hs :
  s = 2 * D.ϱ + 1 - k) (a : _ → ℂ) : ∃ κ, ∀ {ϑ} {M : ModuleCat ℂ} (S : (∀ i, _ ⧸ levelY ϑ i) → M),
  ∃ w, IsAdmissibleComb (fun y : ∀ i, localLevel _ {w | ↑ϑ.levelNorm ∉ w.1} ↦ S (⟦y · |>.1⟧)) .univ
  ϑ.levelNorm 1 (ϑ.Q = ∅) (D.cutBound ^ k) w ∧ (∀ (b : ∀ i, D.columnLevel i) (ω : _ →ₗ[ℂ] _),
  (∀ q, ω (S q) = S fun i ↦ (if _ : i < k then (D.gradingY i).inclXFin (b i) else 1) • q
  i) → ω w = w) ∧ ∀ (z : (D.spaceY k).Form (star (typeKernel (D.paramY k) _))) (φ :
  D.ramifiedColumns) (L : _ →ₗ[ℂ] _), (∀ ξ y, y (2 * D.ϱ + 2) = 1 → y 0 ∈ D.chosenLevel →
  let F := unfoldStage ϑ φ ξ y k l Y * z; Integrable F Y.ratBessel.qms → Y.ratBessel.qms[F] = a ξ *
    L (S (y ·))) → (D.spaceY k).quotMeasure[z * (liftChainY ϑ k (D.poincare φ)).1] = κ * L w := by
  subst hs; induction' k with k ih generalizing X a
  · exact ⟨a 1, fun S ↦ ⟨_, .single 1 trivial, by simp +contextual, fun z φ L H ↦ .trans
      (D.filling_fits.poincareMap.2 _ ▸ (D.filling_fits.integral_poincare _ le_rfl z.2).2 :)
      ((D.filling_fits.integral_poincare _ inf_le_left
      z.2).symm.elim (·.symm.trans <| (mul_comm _ z.1 ▸ H 1 1 rfl (one_mem _)) ·))⟩⟩
  choose A hA hA' T c₁ c₃ c₄ using D.exists_stage_cut k (by omega)
  let Y := D.gradingY k
  choose κ H₂ using fun ξ ↦ Y.exists_integral_eq_sum_over_cut A (a <| update ξ k ·)
  refine (ih (by omega) κ Y).imp fun _ H ϑ _ S ↦ (H fun y ↦ ∑ t ∈ T ϑ,
    (coverMultiplicity Y.besselFin A (T ϑ) t : ℂ)⁻¹ • S (update y k t)).imp fun w ↦
    .imp (·.bind 1 D.cutBound (fun y _ ↦ .of_eq_isOfFinOrder_smul (.of_sum (Quot.ind fun t a ↦
    div_mem_integralAway ((c₄ ϑ t (.inl a)).choose_spec.mul_left 1)) fun e _ ↦ ?_) (Quot.ind fun t
    a ↦ ⟨1, .one, _, trivial, ((one_smul ..).trans congr(S $(funext (apply_update (fun _ x ↦ ⟦x.1⟧)
    y k ⟨t, (c₃ ϑ a).1⟩)))).symm⟩)) dvd_rfl (by simp [pow_succ])) (.imp (fun H b ω e ↦ H b ω fun y ↦
    ?_) fun H z φ L G ↦ (isArrow_datumY ϑ (D.m_eq_two_mul_varrho_add_two ▸ l)).elim fun A B ↦ ?_)
  · refine .trans (by erw [mul_comm ?z.1, mul_smul_comm, ← smul_mul_assoc]; exact
      (A.integral_mul_formLift_swap B _ ((_ : ℂ) • _))) (H ?z φ L fun ξ y y₁ y₀ h ↦ (H₂ ξ (L <| S <|
      update (y ·) k ·) (isGeneric_unfoldStage ..)
      ?z.2.1 h (c₁ ϑ) (fun g e ↦ ne_zero_of_dvd_ne_zero (by simp [prod_eq_zero_iff]) (c₄ ϑ _ (.inr
      ⟨φ, φ.2, ξ, y, _, left_ne_zero_of_mul e, y₀⟩)).choose_spec) fun t i ↦ .trans ?_ (congrArg _
      ((Grading.integral_besselGroup_unfold _ _ _ (isGeneric_unfoldStage ..) _ z.2.1 (B _).1.2).elim
      fun j ↦ (·.trans (funext (apply_update (fun _ ↦ (⟦·⟧)) y k t.2) ▸ G _ _
      (by simp [Nat.ne_of_gt l, y₁]) (by cases k <;> simp [c₃ ϑ i, *]) j))))).trans (by simp))
    simp [unfoldStage_update]; rw [← integral_const_mul]; congr; ext; erw [mul_left_comm,
      B.coe_formLift]; rfl
  · grw [sum_le_card_nsmul _ _ 1, nsmul_eq_mul, ← Nat.card_eq_finsetCard,
      (relIndex_principalLevel_le D.piGBar_ne_zero).trans' (Finite.card_le_of_injective' (f :=
      fun t ↦ ⟦⟨t.1.out, by simpa [e, mem_Kf_iff, localLevel, Ideal.one_notMem] using (c₃ ϑ
      (by simp)).1⟩⟧) (fun _ _ d ↦ by simpa using QuotientGroup.eq.2 (D.chosenLevel_inf_trivialOn_le
      ϑ ⟨D.principalLevel_le_chosenLevel dvd_rfl (QuotientGroup.eq.1 d :), by
      simp [e]⟩)) (absurd · (have := Fact.mk D.piGBar_ne_zero; relIndex_ne_zero_of_isLevel _))),
      absNorm_piGBar, ← pow_mul, card_Y_le] <;> simp [m_eq_two_mul_varrho_add_two, NeZero.one_le,
      Nat.cast_inv_le_one, NeZero.pos]; omega
  simp [e]
  refine sum_equiv (toPerm _) (c₁ ϑ ⟨_, Y.snd_mem_besselFin (Y.inclX_mem_besselGroup _)⟩ (hA' (b
    k).2)) fun t _ ↦ congr(($(coverMultiplicity_smul _ _ t) : ℂ)⁻¹ • S $(update_eq_iff.2 ?_)).symm
  simp +contextual [le_iff_lt_or_eq]; rfl
```
