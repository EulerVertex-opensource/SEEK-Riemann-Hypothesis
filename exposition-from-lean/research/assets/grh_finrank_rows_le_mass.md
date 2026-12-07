---
type: lemma
title: "Mass bound for the dimension of the row space"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_hc_param_of_has_gap, grh_class_aut_eq_bot_of_le_chosen_level, grh_nat_le_of_has_log_bound, grh_finrank_rows_eq_finrank_good_forms, grh_finrank_level_space_smooth_form_rep, grh_level_of_le_kf, grh_rel_index_level_of, grh_filling_fits, grh_card_row_index, grh_harish_chandra_degree_and_orbital, lib_finite_class_number, grh_prod_formal_degree, grh_has_gap, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_has_gap_signs_y_param_w, grh_principal_forms_finite_dim, grh_has_gap_param_w, grh_is_open_level_of, grh_card_chosen_place, grh_is_chosen_star_iff, grh_is_compact_kf]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_row_dim, grh_data_g, grh_filling, grh_mass_2, grh_data_e, grh_to_hc_param, grh_row_index, grh_signs_y, grh_param_w, grh_data_h, grh_alg_form_equiv, grh_bessel_degree, grh_parameters_2, grh_data_2, grh_space_w, grh_principal_forms, grh_chosen_level, grh_data_n, grh_data_t, grh_is_hc_param_2, grh_weyl_index, grh_weyl_dimension_poly, grh_filling_is_bessel, grh_formalization_conventions, grh_data_k, grh_basis_number, grh_signs_w, grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.finrank_rows_le_mass"
  module: "New.Filling.RowDimension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/RowDimension.lean"
  lines: "15-25"
  statement_hash: "fb0b0fd181c1"
  proof_hash: "f658fa610330"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, let $`r\in\mathbb N`$ be the row rank of $`D`$, and let $`\mathcal R_D`$ be the complex space of good forms on the attached space $`Y_0`$, so that $`\dim_{\mathbb C}\mathcal R_D`$ is the [row dimension](../definitions/grh_row_dim.md). Write $`k_w`$ for the residue field at a finite place $`w`$ of $`E`$. Let $`\mathsf G`$ be the [product of general linear groups at the chosen places](../definitions/grh_data_g.md): the product of $`\mathrm{GL}_r(k_w)`$ over the pairs $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place dividing both the level prime $`g_i`$ of $`D`$ and $`\overline{\pi_G}`$. For each infinite place $`v`$ of $`E`$, let $`d_v`$ be the degree of the local Bessel system at $`v`$ of the [filling datum](../definitions/grh_filling.md) $`\mathrm{filling}(D)`$. Then, as an inequality in $`\mathbb R`$,

```math
\dim_{\mathbb C}\mathcal R_D\le |\mathsf G|\left(\prod_{v\mid\infty}d_v\right)\mathrm{mass}_E(r),
```

where $`\mathrm{mass}_E(r)`$ is the [mass](../definitions/grh_mass_2.md), the sum of the reciprocal automorphism-group orders over the classes in the genus of the standard Hermitian lattice $`\mathcal O_E^r`$.

## Proof

Let $`I_Y`$ be the set of [row indices](../definitions/grh_row_index.md), so $`|I_Y|=r`$ by the [cardinality of the row index set](grh_card_row_index.md), and write $`m`$ for the number of theta lifts of $`D`$. Put $`\xi=\log x`$, where $`x`$ is the first scale of $`D`$. The parameter constant satisfies $`c\ge64`$ by the [scale bounds, part 6](grh_has_log_bound_scales.md), so the scale inequalities give $`\xi\ge100`$. The upper exponent of $`1`$ is $`0`$ by the [constant rule, part 3](grh_has_log_bound_rules.md), and the lower exponent of $`m`$ is $`\xi/2`$ by the [scale bounds, part 4](grh_has_log_bound_scales.md). Since $`0<\xi/2`$, the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le m`$, so $`m`$ belongs to the lift index set $`[1,m]\cap\mathbb N`$. Since [the space of rows has the same complex dimension as the space of good forms](grh_finrank_rows_eq_finrank_good_forms.md) on $`W_j`$, the row dimension equals the dimension of the good forms on the [signed diagonal space](../definitions/grh_space_w.md) $`W_m`$ in $`\mathbb N`$, by item 14 of the [total-function conventions](../definitions/grh_formalization_conventions.md). These good forms are the image of the action of the element $`e_0`$ of the group algebra $`\mathbb C[\mathsf G]`$ attached to $`D`$ on the space $`\mathcal P_m=\mathcal F_D(W_m)`$ of [principal forms](../definitions/grh_principal_forms.md), so they form a subspace of $`\mathcal P_m`$.

Let $`G_f=G_f(E,I_Y)`$ be the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of the identity Hermitian form on $`I_Y`$, let $`K_0=K_0(E,I_Y)`$ be its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), and let $`\Gamma`$ be the image of the rational unitary group of the identity form in $`G_f`$. Let $`K`$ be the subgroup of $`K_0`$ whose reductions at all the chosen places are the identity. This is the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md) $`K_{\mathrm{chosen}}`$ on $`I_Y`$. The character in the definition of the principal forms is trivial, so $`\mathcal P_m`$ is the $`K`$-fixed space. Moreover, $`n_m=k+m(5r+1)`$ by the definitions of the [rank](../definitions/grh_data_n.md) $`n_j`$ and of $`t=5r`$ [↗](../definitions/grh_data_t.md), where $`k`$ is the rank of $`D`$ at stage zero. By the [scale bounds, parts 5 and 13](grh_has_log_bound_scales.md), $`r`$ has upper exponent $`5\xi+3`$ and $`n_m`$ has lower exponent $`5.5\xi`$. The [constant, product, and natural-number cast rules, parts 2, 5 and 12](grh_has_log_bound_rules.md) give lower exponent $`0+5.5\xi`$ for $`2n_m`$. Since $`5\xi+3<5.5\xi`$, the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`|I_Y|=r\le 2n_m`$. Applying the [triviality of rational stabilizers below the chosen congruence level](grh_class_aut_eq_bot_of_le_chosen_level.md) with $`K`$ equal to the chosen level gives $`\Gamma\cap gKg^{-1}=\{1\}`$ for every $`g\in G_f`$.

Write $`l_v=l_W(v,\cdot)\in\mathbb Z^{I_Y}`$ for the [doubled row parameter](../definitions/grh_param_w.md) at $`v`$. The [gap for the initial row signs](grh_has_gap_signs_y_param_w.md) gives gap $`h=2r^8`$ for $`l_v`$ with the signs $`\epsilon_{Y_0}`$ at every infinite place $`v`$. Applying the [realization of integer vectors with a gap as doubled Harish–Chandra parameters](grh_exists_is_hc_param_of_has_gap.md) gives a weight $`(\kappa,e)`$ such that $`l=(l_v)_v`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$. By the [rank definition](../definitions/grh_data_k.md), $`k=\max\{r+1-m,0\}`$, using item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Thus $`k+m-1\ge r`$ since $`m\ge1`$. Every [basis number](../definitions/grh_basis_number.md) is less than $`r`$, so the [sign rule](../definitions/grh_signs_w.md) for $`W_m`$ gives all signs $`+1`$. The signed diagonal construction gives the identity Gram matrix and identity frame, as in [standardness of the terminal space, part 2](grh_principal_forms_finite_dim.md). The [lift gap](grh_has_gap_param_w.md) at $`j=m`$ gives gap $`h`$ for these signs at every infinite place, so [finiteness of principal forms, part 3](grh_principal_forms_finite_dim.md) applies to $`\mathcal P_m`$ at the chosen principal level. Thus the [linear equivalence between fixed algebraic forms and fixed forms of Harish–Chandra type](../definitions/grh_alg_form_equiv.md) identifies $`\mathcal P_m`$ with the space of $`K`$-fixed algebraic forms of weight $`(\kappa,e)`$ on the standard space. Their coefficient space is $`A=\mathbb C^{I_{I_Y,\kappa}}`$, where $`I_{I_Y,\kappa}`$ is the set of [families of chosen standard tableaux](../definitions/grh_weyl_index.md) for $`I_Y`$ and $`\kappa`$.

The integral subgroup $`K_0`$ is compact by the [compactness of the integral subgroup](grh_is_compact_kf.md). The chosen family is finite, so $`K`$ is [open by finite congruence conditions](grh_is_open_level_of.md), and $`K`$ is [contained](grh_level_of_le_kf.md) in $`K_0`$. Thus $`K_0`$ is open as a union of cosets of $`K`$, and $`K`$ is compact as an open, hence closed, subgroup of $`K_0`$. Since $`K_0/K`$ is compact and discrete, the index $`[K_0:K]`$ is finite. To see that the class sets are finite, let $`F=E^+`$ and let $`U`$ be the unitary algebraic group over $`F`$ of the identity Hermitian form on $`I_Y`$. Its $`F`$-points are the matrices $`g`$ over $`E`$ with $`g^*g=1`$, and its finite adelic points are $`G_f`$ under the isomorphism $`\mathbb A_{F,f}\otimes_F E\simeq\mathbb A_{E,f}`$ obtained from the local decompositions $`F_v\otimes_F E\simeq\prod_{w\mid v}E_w`$. The finite projection of the diagonal image of $`U(F)`$ is therefore $`\Gamma`$. The [finiteness of class numbers](../library/borel_finiteness_properties/assets/lib_finite_class_number.md) for $`U`$ over $`F`$ and the compact open subgroup $`K_0`$ shows that $`\Gamma\backslash G_f/K_0`$ is finite. For a representative $`g`$ of a class in $`\Gamma\backslash G_f/K_0`$, the map $`kK\mapsto\Gamma gkK`$ from $`K_0/K`$ surjects onto the fiber of $`\Gamma\backslash G_f/K\to\Gamma\backslash G_f/K_0`$ above that class. Since $`K_0/K`$ is finite, $`\Gamma\backslash G_f/K`$ is also finite. Evaluation at representatives of $`\Gamma\backslash G_f/K`$ identifies the $`K`$-fixed algebraic forms with one copy of $`A`$ per double coset. Indeed, right $`K`$-invariance and left rational equivariance determine the form from these values. Conversely, each assignment of values extends by those rules because the embedding of the rational unitary group is injective and the class stabilizers are trivial. The resulting forms are smooth because $`K`$ is open. This is the [dimension count for the level space of smooth forms with trivial double-coset stabilizers](grh_finrank_level_space_smooth_form_rep.md). The coordinate basis of $`A`$ gives its dimension as $`|I_{I_Y,\kappa}|`$, hence

```math
\dim_{\mathbb C}\mathcal P_m=|\Gamma\backslash G_f/K|\,|I_{I_Y,\kappa}|.
```

In the [class sum](../definitions/grh_class_sum.md) of the constant function $`1`$ at level $`K`$, every stabilizer has order $`1`$, so this sum is $`|\Gamma\backslash G_f/K|`$. Over a class $`\Gamma gK_0`$, write $`H_g=\Gamma\cap gK_0g^{-1}`$ for its stabilizer. It acts on $`K_0/K`$ by $`h\cdot(kK)=g^{-1}hgkK`$, and its orbits are precisely the fibers of $`kK\mapsto\Gamma gkK`$, that is, the finer classes above $`\Gamma gK_0`$. The stabilizer of $`kK`$ in $`H_g`$ is $`\Gamma\cap (gk)K(gk)^{-1}=\{1\}`$. Since $`K_0/K`$ is finite and nonempty, a free orbit embeds $`H_g`$ in this finite set, so $`H_g`$ is finite and, by orbit–stabilizer, every orbit has size $`|H_g|`$. Hence there are $`[K_0:K]/|H_g|`$ classes above $`\Gamma gK_0`$. Summing over the classes at $`K_0`$ shows that the class sum at $`K`$ is $`[K_0:K]`$ times the sum at $`K_0`$. The [chosen-place count](grh_card_chosen_place.md) gives finiteness, the distinct rational primes $`g_i`$ make the two families disjoint, and [conjugation exchanges chosen and unchosen places above each](grh_is_chosen_star_iff.md) $`g_i`$. Thus the family has distinct places with no two related by conjugation, including a place and itself. Thus the [index of a congruence subgroup defined by simultaneous reduction](grh_rel_index_level_of.md), applied to the trivial subgroup of the product of the residue general linear groups, gives $`[K_0:K]=|\mathsf G|`$. Relabelling $`I_Y`$ by $`\{0,\ldots,r-1\}`$ preserves the standard form, the rational subgroup, the integral level, and the stabilizer orders, so the sum at $`K_0`$ is $`\mathrm{mass}_E(r)`$. Consequently,

```math
|\Gamma\backslash G_f/K|=|\mathsf G|\mathrm{mass}_E(r).
```

Finally, since [the product of compact formal degrees equals the Weyl representation dimension](grh_prod_formal_degree.md), $`|I_{I_Y,\kappa}|`$ is the product of the formal degrees of the $`l_v`$ for the compact sign vector on $`I_Y`$. Here $`I_Y`$ is nonempty because $`r`$ is a positive power of $`3`$. For the compact signs, [every real gap bound holds for all-positive Harish–Chandra parameters](grh_has_gap.md), in particular the bound $`500r^3+10r^5`$. The degree assertion of [Harish-Chandra's formal degree and the symmetrized orbital integral on the compact torus](grh_harish_chandra_degree_and_orbital.md) therefore identifies each compact formal degree with the [Weyl dimension polynomial](../definitions/grh_weyl_dimension_poly.md) of $`l_v`$. On the filling side, [the filling data fit the space and lattice at stage zero](grh_filling_fits.md), so each local Bessel system of $`\mathrm{filling}(D)`$ has [Bessel type](../definitions/grh_filling_is_bessel.md) with doubled parameter $`l_v`$, and its degree $`d_v`$ is the same polynomial in the integer vector $`l_v`$. Hence $`|I_{I_Y,\kappa}|=\prod_{v\mid\infty}d_v`$. Substituting the class count and this product into the dimension of $`\mathcal P_m`$, then applying the dimension inequality for its good-form subspace in the finite-dimensional space $`\mathcal P_m`$ and using the natural-number dimension equality at $`j=m`$, proves the stated bound after casting to $`\mathbb R`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/RowDimension.lean#L15-L25)

```lean
/-- The complex dimension of the space of rows is at most |𝖦|·deg·mass_r, with 𝖦 = `Data.G`, deg the
product of the local degrees of the Bessel systems, and mass_r the mass of the genus of O_E^r. -/
lemma Data.finrank_rows_le_mass : D.rowDim ≤
  Nat.card D.G * D.filling.besselDegree * mass D.E D.r := by
  obtain ⟨⟨_, _, h⟩, A⟩ := exists_isHCParam_of_hasGap D.hasGap_signsY_paramW,
    D.classAut_eq_bot_of_le_chosenLevel (n := D.RowIndex) le_rfl D.nat_le_of_hasLogBound
  grw [D.finrank_rows_eq_finrank_goodForms ⟨_, D.nat_le_of_hasLogBound, le_rfl⟩,
    Submodule.finrank_le]
  erw [← (Space.algFormEquiv _ h _).finrank_eq, finrank_levelSpace_smoothFormRep A, Nat.cast_mul,
    card_classes_eq_classSum A, classSum_one_of_le levelOf_le_Kf, relIndex_levelOf,
    classSum_stdRatPoints_eq_mass, Module.finrank_pi, ← h.prod_formalDegree]
  simpa [Filling.besselDegree, (D.filling_fits.1 _).1, ↓card_rowIndex,
    Orbital.harish_chandra_degree_and_orbital, h.hasGap] using by linarith
```
