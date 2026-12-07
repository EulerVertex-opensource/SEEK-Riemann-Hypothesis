---
type: lemma
title: "Existence of a base level for an apt tuple of labels"
status: draft
source:
  kind: note
depends_on: [grh_level_of_le_kf, grh_is_open_level_of, grh_card_class_aut_dvd_chosen_group_order, grh_tuple_proj_eq_self_of_mem_range, grh_nat_le_of_has_log_bound, grh_kf_le_local_level, grh_lift_residue_mem_supported_on, grh_is_apt_card_le, grh_inf_trivial_on_le_level_of, grh_card_gl_dvd_chosen_group_order, grh_is_of_fin_order_prod_psi_det, grh_is_labelled_column_of_has_product_label, grh_forms_of_level_le_level_space, grh_has_parahoric_type_has_product_label, grh_has_parahoric_type_chosen_gl_rep, grh_normalised_rep_quadratic_on_inertia, grh_reduce_family_at_split, grh_isotypic_is_eigenform, grh_attached_gal_rep, grh_twist_avatar, grh_norm_le_one_of_is_integral, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_tuple_idem_orthogonal, grh_is_central_proj_is_char, grh_at_split_mem_supported_on, grh_gap_inst_weil_data_e, grh_gf_component_on_mem_kf, grh_gf_ext, grh_kf_reduce_at_eq_one_of_at_place, grh_mem_range_parabolic_iff, grh_pi_tensor_elem_apply_eq_zero, grh_gf_supported_on_mono, grh_is_central_proj_tuple_idem, grh_level_space_le_spherical_at, grh_map_mem_level_space_of_commute]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_data_2, grh_aux_pair_2, grh_is_apt, grh_is_auxiliary, grh_bad_places, grh_base_level, grh_chosen_group_order, grh_ell_integral_forms, grh_normalised_rep, grh_is_labelled_column, grh_rank_diff, grh_twisted_label, grh_std_space_2, grh_aux_pair_det_exp, grh_form_v, grh_aux_pair_a, grh_aux_pair_kappa, grh_component_on, grh_supported_on, grh_chosen_gl_rep, grh_level_rep, grh_space_forms, grh_aux_level_char, grh_parameters_2, grh_data_twist, grh_tuple_proj, grh_forms_of_level, grh_isotypic_gal_rep, grh_char_name, grh_inv_avatar, grh_level_of_2, grh_aux_level, grh_rep_off, grh_has_weight_to_algebraic, grh_chi_one_inv, grh_jumps, grh_group_alg_action, grh_reduce_at, grh_tuple_idem, grh_label_idem, grh_formalization_conventions, grh_data_e, grh_data_n_2, grh_parameters_e, grh_stably_unram, grh_weil_data, grh_integral_above, grh_spherical_at, grh_space_form_translation]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_baseLevel"
  module: "New.Selmer.BaseLevelOfLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/BaseLevelOfLabel.lean"
  lines: "23-74"
  statement_hash: "bc61990909b3"
  proof_hash: "c5be7c2db654"
---

## Statement

Let $`\ell`$ be a prime and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`P`$ be a parameter object, let $`D`$ be an admissible datum over $`P`$, and write $`E=E_D`$. Let $`r,n`$ be finite index sets with $`n`$ nonempty, and let $`O\in\mathcal{AP}(E,r,n)`$. For each chosen index $`i`$ of $`O`$, write $`w_i=w^{\mathrm{ch}}(i)`$ and let $`c_i\in k_{w_i}[X]`$, where $`k_{w_i}`$ is the residue field. Let $`\vartheta`$ be a twist of $`D`$ and let $`Q`$ be its place set. Assume $`\mathrm{is\,apt}(O,c,\vartheta)`$ and assume that $`Q`$ is auxiliary for $`\mathrm{Bad}(D,\ell)`$, the finite places dividing $`\ell {\mathbf g_D}_0{\mathbf g_D}_1N_{\mathrm{lev}}`$, where $`N_{\mathrm{lev}}`$ is the distinguished prime level of $`D`$. Explicitly, every $`v\in Q`$ has prime absolute norm, its conjugate $`\bar v`$ lies outside $`Q`$, and both $`v`$ and $`\bar v`$ lie outside $`\mathrm{Bad}(D,\ell)`$.

Write $`V=I_n=I_{\bullet}(E,n)`$, $`\lambda=(\kappa_O,e_O)`$ with $`\kappa_O`$ the mixed weight of $`O`$, $`F=\mathcal F_V(O)`$, $`d=|n|-|r|=\Delta_O`$, and $`e_c=e^{\mathrm{pr}}(O,c)`$. Let $`m`$ be the chosen group order of $`D`$. The auxiliary pair has $`|r|<|n|`$. For $`y\in F`$, write $`y^{\mathrm{sm}}`$ for its image in the complex space of smooth forms of weight $`\lambda`$ on $`V`$. A smooth form is $`\ell`$-integral if, at every finite adelic unitary point integral at all places above $`\ell`$, every coordinate of its value belongs to the valuation ring of $`\overline{\mathbb Q}_\ell`$ after applying $`\iota_\ell`$. For a set of places $`A`$, put $`A^*=A\cup\bar A`$.

There exist a function $`J\colon\mathrm{Hom}_{\mathrm{ring}}(E,\mathbb C)\to\mathrm{Multiset}(\mathbb Z)`$ and a base level $`B`$ for $`(V,\lambda,m)`$ with the following properties.

1. For every $`y\in\mathrm{im}(e_c)`$, the form $`y^{\mathrm{sm}}`$ belongs to $`\mathrm{Forms}_B(\varnothing)`$, where $`\varnothing`$ denotes the empty family of places.
2. For every $`y\in F`$ with $`y^{\mathrm{sm}}`$ $`\ell`$-integral, the form $`m(e_c y)^{\mathrm{sm}}`$ is $`\ell`$-integral.
3. For every finite index set $`K`$ and every map $`u\colon K\to\Sigma_f(E)`$ with $`u(k)\notin\mathrm{Bad}(D,\ell)`$ for every $`k\in K`$, take any $`x\in \mathrm{Eig}_B(u)`$. This means that $`x`$ is an isotypic space of weight $`\lambda`$ on $`V`$ containing a nonzero form in $`\mathrm{Forms}_B(u)`$. Set $`R`$ equal to the twist of the chosen $`\ell`$-adic Galois representation $`R_0`$ of $`x`$ by the normalizing character of $`O`$, so that $`R`$ is a group homomorphism $`\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$, with $`\Omega`$ the fixed algebraic closure of $`\mathbb Q`$ containing the chosen image of $`E`$. Then

   $`\displaystyle \mathrm{is\,labelled\,column}\!\left(O,d,J,\bigl(\mathrm{twisted\,label}(O,c)_i(X-1)^d\bigr)_i,\,Q^*\cup(u(K))^*,\,R\right).`$

   Here $`\mathrm{twisted\,label}(O,c)_i`$ is $`c_i`$ with its roots scaled by the residue-field unit naming the inverse of the tame character $`\psi_{w_i}`$ of $`O`$ at $`w_i`$ under $`\mathrm{name}_T`$ for the chosen faithful character of $`\overline{k}_{w_i}`$. Moreover, for every $`g`$ in the union of the inertia groups of all places of $`\Omega`$ above the places in $`Q^*`$, the underlying matrix of $`R(g)`$ satisfies

   $`\displaystyle \bigl(R(g)-\psi_{\vartheta,\iota_\ell}(g)I\bigr)\bigl(R(g)-I\bigr)=0.`$

   The scalar $`\psi_{\vartheta,\iota_\ell}(g)`$ is the value at $`g`$ of the $`\ell`$-adic avatar of the base change of the inverse of $`\vartheta`$'s automorphic character. The quantifier on $`u`$ allows repeated places and includes the empty family.

## Proof

Let $`\mathcal F`$ be the complex space of smooth forms of weight $`\lambda`$ on $`V`$, and write $`\tau`$ for right translation. Put $`S=\Sigma_O`$, the union of the chosen and twist places of $`O`$. By [Definitions A.545](../definitions/grh_is_apt.md) and [A.409](../definitions/grh_aux_pair_2.md), the chosen family is the indexed chosen family of $`D`$, the twist family is the inclusion of $`Q`$, and the combined family is injective and contains no place conjugate to a place in that family. For a set of places $`M`$, let $`C_M`$ be the [component cutoff](../definitions/grh_component_on.md) that retains the components at $`M^*`$ and replaces the others by the identity. Set $`\pi(k)=\tau(C_S(k))`$. Since $`C_S`$ is an endomorphism, $`\pi`$ is an action. For $`k`$ supported on $`S^*`$, the local components of $`C_S(k)`$ and $`k`$ agree at every place, so $`C_S(k)=k`$ by [extensionality for the finite adelic unitary group](grh_gf_ext.md). At every split place in $`S`$, the local unitary embedding is supported on that place and its conjugate by the [support of the local unitary embedding at a split finite place](grh_at_split_mem_supported_on.md). Thus $`\pi`$ agrees with $`\tau`$ on the embedding.

Let $`K_0=K_f(E,n)`$, and let $`H_O\subseteq K_0`$ be the inverse image of the auxiliary residue subgroup $`\bar K_O`$ under reduction at the places of $`O`$. Let $`\chi_O`$ be the level character on $`H_O`$ that factors through this reduction, as in [Definition A.411](../definitions/grh_form_v.md). Let $`L`$ be the subspace of $`\mathcal F`$ on which $`\pi(h)`$ acts by $`\chi_O(h)`$ for every $`h\in H_O`$. For $`h\in H_O`$, [component truncation preserves the integral subgroup](grh_gf_component_on_mem_kf.md), so $`C_S(h)\in K_0`$. Its reductions at the places of $`O`$ are those of $`h`$. Thus $`C_S(h)\in H_O`$ and $`\chi_O(C_S(h))=\chi_O(h)`$. The transformation law of $`F`$ in [Definition A.411](../definitions/grh_form_v.md) gives a map $`j\colon F\to L`$ with underlying smooth form $`j(y)=y^{\mathrm{sm}}`$.

Let $`G=\prod_i\mathrm{GL}_r(k_{w_i})`$, with the product over the chosen indices, and let $`e=e^\otimes(r,c)\in\mathbb C[G]`$. For $`\gamma=(\gamma_i)_i\in G`$, let $`\widetilde\gamma\in K_0`$ be the chosen lift of the residue family with blocks $`\mathrm{diag}(\gamma_i,1)`$ along $`u_O`$ and its complement at the chosen places, and identities at the twist places. The [determinant-twisted action of the chosen residue groups on the level space](../definitions/grh_chosen_gl_rep.md) acts on $`L`$ at $`\gamma`$ by $`\pi(\widetilde\gamma)`$ multiplied by $`b(\gamma)=\prod_i\psi_{w_i}(\det\gamma_i)`$. The [support of the chosen residue lift](grh_lift_residue_mem_supported_on.md) lies in $`S^*`$. The action on the underlying form is therefore $`b(\gamma)\tau(\widetilde\gamma)`$, as in the chosen-place action on $`F`$. Write $`\Pi`$ for the action of $`e`$ on $`L`$. Extending the equality of actions linearly gives the following equality of underlying forms.

```math
\Pi j(y)=(e_c y)^{\mathrm{sm}}.
```

For the base level $`B`$ of [Definition A.166](../definitions/grh_base_level.md), take $`S_B^{\mathrm{base}}=S`$ and let $`Y_B=Y`$ be the image of the fixed space of $`\Pi`$ under $`L\hookrightarrow\mathcal F`$. Let $`T`$ be a complex-linear endomorphism of $`\mathcal F`$ commuting with $`\pi(k)`$ for every $`k\in K_0`$. For $`f\in L`$ and $`h\in H_O`$, we have $`\pi(h)Tf=T\pi(h)f=\chi_O(h)Tf`$, so $`T`$ preserves $`L`$. Commutation with $`\pi(\widetilde\gamma)`$ for each lift implies commutation with the $`G`$-action on $`L`$ and with $`\Pi`$. Thus $`T`$ preserves $`Y`$. The required open level and character are $`H_O`$ and $`\chi_O`$, since $`Y\subseteq L`$ and [Lemma A.148](grh_is_open_level_of.md) applies to the finite place family defining $`H_O`$. Finally, the [cardinality bound for an apt auxiliary pair](grh_is_apt_card_le.md) gives $`|n|\le 2n_D(m_D)`$. With $`\Gamma_f`$ the finite adelic image of the rational unitary group of $`V`$, apply [Lemma A.387](grh_card_class_aut_dvd_chosen_group_order.md) with subgroup $`K_0`$ to obtain $`|\Gamma_f\cap gK_0g^{-1}|\mid m`$ for every $`g\in G_f(E,n)`$. This completes the construction of $`B`$.

If $`y\in\mathrm{im}(e_c)`$, then $`e_cy=y`$ by [Lemma A.528](grh_tuple_proj_eq_self_of_mem_range.md), so $`y^{\mathrm{sm}}\in Y`$. In the definition of [forms in the base-level subspace fixed by principal congruence components away from the designated places](../definitions/grh_forms_of_level.md), the principal level for the empty family is $`K_0`$. Since $`(S^*)^c`$ is conjugation invariant, the off-base action at $`k\in K_0`$ is $`\tau(C_{(S^*)^c}(k))`$. The element $`C_{(S^*)^c}(k)`$ is integral because [component truncation preserves the integral subgroup](grh_gf_component_on_mem_kf.md). It has identity components at every place of $`O`$, and [an identity local component reduces to the identity](grh_kf_reduce_at_eq_one_of_at_place.md). Thus its simultaneous reduction is the identity, so it belongs to $`H_O`$ with character value $`1`$ and fixes $`y^{\mathrm{sm}}`$ by the transformation law in [Definition A.411](../definitions/grh_form_v.md). This proves property (1).

For property (2), aptness gives $`|r|\le r_D`$ by [Definition A.545](../definitions/grh_is_apt.md). Put $`L_X=\log x`$, the first logarithmic scale of $`D`$, and $`t_{\mathrm{aux},D}=5r_D`$. The size bounds of [Definition A.373](../definitions/grh_data_2.md) give $`r_D\le 3\exp(5L_X)\le\exp(5L_X+3)`$ and $`r_D,t_{\mathrm{aux},D}\ge\exp(5L_X)`$. Consequently $`\exp(10L_X)\le r_Dt_{\mathrm{aux},D}`$. The scale bounds in [Definitions A.373](../definitions/grh_data_2.md) and [A.305](../definitions/grh_data_n_2.md) give $`L_X\ge 100\log\log b_D\ge 10^{14}c(P)`$. Also, $`c(P)\ge N_0\ge 18480`$ because $`N_0`$ is a positive multiple of $`18480`$ and the other terms in $`c(P)`$ are nonnegative. Thus $`5L_X+3<10L_X`$. [Lemma A.345](grh_nat_le_of_has_log_bound.md) gives $`r_D\le r_Dt_{\mathrm{aux},D}`$, so $`|r|\le r_Dt_{\mathrm{aux},D}`$. Since the chosen indices and places of $`O`$ are those of $`D`$, [the order of a product of general linear groups at the chosen places divides the chosen group order](grh_card_gl_dvd_chosen_group_order.md) gives $`|G|\mid m`$. Write $`m=h|G|`$ with $`h\in\mathbb N`$.

The group $`G`$ is finite since the residue fields and index sets are finite. The tuple idempotent satisfies $`e^2=e`$ by [Lemma A.182](grh_tuple_idem_orthogonal.md). Each local coefficient is invariant under conjugation by [Definition A.180](../definitions/grh_label_idem.md), since it depends only on the similarity class in the label case and vanishes otherwise. The tuple coefficients are products of the local coefficients, so they are invariant under conjugation in $`G`$. Writing $`e_\gamma`$ for the coefficient of $`\gamma`$, [Lemma A.92](grh_is_central_proj_is_char.md) gives a complex character $`\gamma\mapsto |G|e_\gamma`$. Its value at $`\gamma`$ is a sum of roots of unity by restriction to the cyclic subgroup generated by $`\gamma`$. Hence $`|G|e_\gamma`$ is integral over $`\mathbb Z`$, and its image under $`\iota_\ell`$ belongs to the valuation ring by [Lemma A.194](grh_norm_le_one_of_is_integral.md). By [finite order of the product of tame character values on determinants](grh_is_of_fin_order_prod_psi_det.md), $`b(\gamma)`$ has finite multiplicative order, so its image has $`\ell`$-adic norm $`1`$.

Let $`K_\ell`$ be the subgroup of finite adelic unitary points integral at all places above $`\ell`$ as in [Definition A.139](../definitions/grh_integral_above.md), and let $`z\in K_\ell`$. By [Lemma A.136](grh_kf_le_local_level.md), $`K_0\subseteq K_\ell`$. Since $`\widetilde\gamma\in K_0`$, we have $`z\widetilde\gamma\in K_\ell`$. If $`y^{\mathrm{sm}}`$ is $`\ell`$-integral, the action formula gives, coordinatewise,

```math
m(e_c y)^{\mathrm{sm}}(z)=\sum_{\gamma\in G} h\,(|G|e_\gamma)\,b(\gamma)\,y^{\mathrm{sm}}(z\widetilde\gamma).
```

After applying $`\iota_\ell`$, every factor belongs to the valuation ring. Its closure under products and sums proves property (2).

For property (3), write $`N=|n|`$, $`a=|r|`$, and $`d=N-a>0`$. Identify $`E=E_D=E(P,s_D)`$ as in [Definitions A.351](../definitions/grh_data_e.md) and [A.367](../definitions/grh_parameters_e.md). Use the CM type consisting of the embeddings extending the chosen inclusion of the parameter quadratic field into $`\mathbb C`$, and use the chosen embedding of $`E`$ into $`\Omega`$. Take the prescribed [Weil data](grh_gap_inst_weil_data_e.md) $`\mathcal W_E`$ of $`P`$ at $`s_D`$ for this CM type, as in [Definitions A.85](../definitions/grh_weil_data.md) and [A.513](../definitions/grh_chi_one_inv.md). This Weil datum supplies a primitive $`5040`$th root of unity in $`E`$, so $`E`$ is stably unramified in the sense of [Definition A.111](../definitions/grh_stably_unram.md).

Let $`\eta`$ be the algebraic Hecke character constructed from $`a_O^{-1}`$ with integer arguments $`(-a,0)`$ using $`\mathcal W_E`$. Its avatar is the normalizing character of [Definition A.513](../definitions/grh_chi_one_inv.md). For each embedding $`\sigma\colon E\hookrightarrow\mathbb C`$, let $`m_\eta(\sigma)`$ be its infinity type and define $`J(\sigma)`$ by subtracting $`m_\eta(\sigma)`$ from each entry of the jump multiset $`J_{\lambda,N}(\sigma)`$, preserving multiplicities. This choice is made before choosing $`K,u,x`$.

Now fix $`K,u,x`$ as in property (3) and take $`0\ne f\in x\cap\mathrm{Forms}_B(u)`$. Then $`f\in Y\subseteq L`$ and $`\Pi f=f`$. The standard space $`V=I_{\bullet}(E,n)`$ has all signs $`1`$ and identity adelic point by [Definition A.121](../definitions/grh_std_space_2.md). [Lemma A.190](grh_isotypic_is_eigenform.md) applies to $`0\ne f\in x`$ over the stably unramified field $`E`$. Thus the underlying function of $`f`$ is an eigenform for the chosen Hecke polynomials of $`x`$. With $`n`$ nonempty, $`V`$ standard, the chosen embedding $`E\hookrightarrow\Omega`$, and the prescribed $`\mathcal W_E`$, [Lemma A.192](grh_attached_gal_rep.md) applies to the same $`f`$ and $`x`$. The chosen $`R_0`$ of $`x`$ is attached to that family with the identity comparison map.

Set $`A=Q^*\cup(u(K))^*`$ and let $`Z`$ consist of the finite places dividing $`\ell g_0g_1`$, where $`g_i=\mathbf g_D(i)`$. The bad set of [Definition A.540](../definitions/grh_bad_places.md) is conjugation invariant because it is defined by divisibility of a rational integer. The hypotheses on $`Q`$ and $`u`$ therefore give $`A\cap Z=\varnothing`$. If $`v\notin A\setminus Z`$ and $`v`$ is outside the conjugation closure of the chosen places, then $`v,\bar v`$ lie outside $`S\cup u(K)`$. By [right-translation invariance of base-level forms](grh_forms_of_level_le_level_space.md), $`f`$ is fixed by every element of $`K_0`$ trivial at $`S\cup u(K)`$. Every element of $`K_0`$ supported on $`\{v,\bar v\}`$ is trivial at $`S\cup u(K)`$, so $`f`$ is spherical at $`v`$ by [Definition A.286](../definitions/grh_spherical_at.md).

At a chosen place $`w_i`$, apply the lemma on the [parahoric type of the chosen general linear action at a split place](grh_has_parahoric_type_chosen_gl_rep.md) to the chosen-place action on $`L`$ and the injective map forgetting the level condition into the space of functions. The agreement of $`\pi`$ with right translation on the split-place embedding gives the required local equivariance on $`f`$. The resulting parahoric type has block $`0`$ indexed by $`u_O(r)`$ and block $`1`$ indexed by its complement of size $`d`$, with determinant characters $`\psi_{w_i}^{-1}`$ and the trivial character, respectively. The $`i`$th label idempotent acts nontrivially on $`f`$, since otherwise [Lemma A.43](grh_pi_tensor_elem_apply_eq_zero.md) would give $`\Pi f=0`$, whereas $`\Pi f=f\ne 0`$. The family of characters after block $`0`$ has a single entry, the trivial character, so the family is injective and the name of that character is $`1`$. By [Definition A.545](../definitions/grh_is_apt.md), $`1`$ is no root of $`\mathrm{twisted\,label}(O,c)_i`$. The result [Parahoric type implies product label](grh_has_parahoric_type_has_product_label.md) gives the product label with degree-$`a`$ polynomial $`\mathrm{twisted\,label}(O,c)_i`$ and one trivial-character slot of rank $`d`$. Its scaling uses the name of $`\psi_{w_i}^{-1}`$.

Apply [labelled columns from eigenforms with product labels](grh_is_labelled_column_of_has_product_label.md) with original apt labels $`c`$, product-label polynomials $`\mathrm{twisted\,label}(O,c)_i`$, one trivial-character slot of rank $`d`$, and place set $`A`$. The eigenform, attachment, and sphericity hypotheses hold by the preceding steps. The lemma gives a labelled column for $`R_0`$ with parameter $`N`$, jump function $`J_{\lambda,N}`$, place set $`A`$, and labels $`\mathrm{twisted\,label}(O,c)_i(X-1)^d`$. By [Definition A.513](../definitions/grh_chi_one_inv.md), $`a_O^{-1}`$ has weight equal to the negative of the number of negative signs of $`O`$ at every infinite place and trivial tame part at every finite place. Apply the lemma on twisting a labelled column by the $`\ell`$-adic avatar of an algebraic Hecke character [↗](grh_twist_avatar.md) to $`a_O^{-1}`$ with original apt labels $`c`$, target column parameter $`d`$, and arguments $`(-a,0)`$. The required numerical equality is $`(d-1)+a=N-1`$, since $`N,d>0`$. The trivial tame characters have name $`1`$, so the labels are unchanged. The jump shift subtracts $`m_\eta(\sigma)`$ at each $`\sigma`$, and the twisted representation is $`R`$. This proves the labelled-column assertion.

For the inertia assertion, fix a twist place $`w`$ of $`O`$. Use the parahoric type with empty block $`0`$, block $`1`$ the complement of $`u_O(r)`$, and block $`2`$ the image of $`u_O`$. Take $`k\in\mathrm{GL}_n(\mathcal O_w)`$ whose reduction is block upper triangular in this order. The entries in the rows of block $`2`$ and columns of block $`1`$ are zero, so the reduction belongs to the twist factor of $`\bar K_O`$ by the [entrywise characterization of the range parabolic subgroup](grh_mem_range_parabolic_iff.md). The split-place insertion of $`k`$ is integral, and [reduction of a split-place insertion along a family of finite places](grh_reduce_family_at_split.md) gives this matrix in the $`w`$ factor and the identity at each other place of $`O`$. Hence the insertion belongs to $`H_O`$. Its support lies in $`S^*`$, so right translation by it acts on $`f\in L`$ through $`\chi_O`$. In the product defining the level character in the [determinant-twisted action of the chosen residue groups on the level space](../definitions/grh_chosen_gl_rep.md), only the factor at $`w`$ contributes, giving $`\psi_w^{-1}(\det\bar k_2)`$, where $`\bar k_2`$ is the diagonal block on $`u_O(r)`$. The submatrix indexed through $`u_O`$ differs from that block only by simultaneous reindexing of its rows and columns. This gives the required parahoric transformation law at every twist place, with trivial characters on blocks $`0`$ and $`1`$.

Apply [a quadratic identity for the normalised representation on inertia](grh_normalised_rep_quadratic_on_inertia.md) to $`f`$ and the attached $`R_0`$, using aptness, the auxiliary-set hypothesis, and the twist-place types just established. Its normalized representation is $`R`$ and its scalar character is $`\psi_{\vartheta,\iota_\ell}`$. For every $`g`$ in the union of the inertia groups at places of $`\Omega`$ above $`Q^*`$ it gives

```math
\bigl(R(g)-\psi_{\vartheta,\iota_\ell}(g)I\bigr)\bigl(R(g)-I\bigr)=0.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/BaseLevelOfLabel.lean#L23-L74)

```lean
/-- For apt c and auxiliary Q, some `BaseLevel` over the integers of ℚ̄_ℓ contains im e_c, with
Mk·e_c preserving integrality (Mk = `Data.chosenGroupOrder`, e_c = `tupleProj`);
its eigensystems at finite levels u off `badPlaces` D ℓ give
normalised representations R that are `IsLabelledColumn` of one jump type, with (R − a)(R − 1) = 0
on inertia above Q ∪ Q̄, a the avatar of ϑ⁻¹. -/
lemma exists_baseLevel {ℓ} [ThePrime ℓ] [PadicIso ℓ] {P} {D : Data P} {r n} [Fintype r] [Fintype n]
  {O : AuxPair _ r n} [Nonempty n] {ϑ c} (h : IsApt O c ϑ) (hQ : IsAuxiliary (badPlaces D ℓ) ϑ.Q) :
  ∃ J, ∃ B : BaseLevel _ _ D.chosenGroupOrder, (∀ y ∈ (tupleProj O c).range, y.toSmoothForm ∈
  B.formsOfLevel ![]) ∧ (∀ y, y.toSmoothForm ∈ BaseLevel.ellIntegralForms → D.chosenGroupOrder •
  (tupleProj O c y).toSmoothForm ∈ BaseLevel.ellIntegralForms) ∧ ∀ K [Finite K] u,
  (∀ k, u k ∉ badPlaces D ℓ) → ∀ x ∈ B.Eigensystem (J := K) u, let R := normalisedRep O x.galRep;
    IsLabelledColumn O O.rankDiff J (twistedLabel O c · * (.X - 1) ^ O.rankDiff) (.conjClosure ϑ.Q ∪
    (Set.range u).conjClosure) R ∧ ∀ g ∈ inertiaAbove (.conjClosure ϑ.Q),
    ((R g).1 - ϑ.invAvatar g • 1) * ((R g).1 - 1) = 0 := let π :=
    ((stdSpace _ n).formTranslation (O.κ, O.detExp)).comp (Gf.componentOn n O.places.toFinset)
  have hπ {k} (h : k ∈ Gf.supportedOn n O.places) : π k = formTranslation _ _ k :=
    congrArg (formTranslation ..) (Gf.ext (by simp_all))
  let ρ := (O.chosenGLRep π).asAlgebraHom (tupleIdem r c)
  have hρ u := (show (ρ u).1 = _ by simp [ρ, AuxPair.chosenGLRep, levelRep]; rfl :)
  let j (y : O.FormV) : levelSpace π _ O.levelChar := ⟨y.toSmoothForm, fun k ↦
    congr(⟨$(levelSpace_levelOf_apply y.2 ⟨_, Gf.componentOn_mem_Kf (levelOf_le_Kf k.2)⟩ _ (funext
    fun j ↦ (Kf.reduceAt _).div_mem_ker_iff.1 (Kf.reduceAt_eq_one_of_atPlace (by simp)))), _⟩)⟩
  have hj y : (ρ (j y)).1 = (tupleProj O c y).toSmoothForm := by
    simp [hρ, tupleProj, AuxPair.groupAlgAction, hπ (liftResidue_mem_supportedOn _)]; rfl
  ⟨_, (⟨_, (ρ.eqLocus 1).map (Submodule.subtype _), fun T hT _ ⟨u, e, a⟩ ↦
    a ▸ ⟨⟨_, map_mem_levelSpace_of_commute u.2 (hT ⟨_, levelOf_le_Kf ·.2⟩)⟩, Subtype.ext (by
    simpa [hρ, π, ← Module.End.mul_apply, (hT _).eq, -Set.coe_toFinset, -Set.toFinset_range] using
      congr(T $e)), rfl⟩, ⟨_, _, isOpen_levelOf, Submodule.map_subtype_le ..⟩,
    D.card_classAut_dvd_chosenGroupOrder h.card_le le_rfl⟩ : BaseLevel ..), fun y m ↦ ⟨⟨j y,
    Subtype.ext ((hj y).trans congr($(IsApt.tupleProj_eq_self_of_mem_range m).toSmoothForm)), rfl⟩,
    fun k ↦ .trans congr(⟨$(y.algFormRep_eq_self_of_mem
    (inf_trivialOn_le_levelOf ⟨Gf.componentOn_mem_Kf (levelOf_le_Kf k.2), by simp_all⟩)), _⟩)
    (one_smul ..).symm⟩, fun y hy x m ↦ (h.1 ▸ D.card_GL_dvd_chosenGroupOrder (h.rank_le.1.trans
    D.nat_le_of_hasLogBound) : .card (O.ChosenGL r) ∣ D.chosenGroupOrder).elim fun t e
    i ↦ by simpa [← hj, hρ, e, Finset.mul_sum, mul_assoc, mul_left_comm _ (t :
    ℂ)] using! (sum_mem fun g _ ↦ mul_mem (by simp) (mul_mem (norm_le_one_of_isIntegral ιℓ.toRingHom
    ((isCentralProj_tupleIdem c).isChar.isIntegral g)) (mul_mem
    (ιℓ.toRingHom.isOfFinOrder (O.isOfFinOrder_prod_psi_det g)).norm_eq_one.le
    (hy _ (mul_mem m (Kf_le_localLevel (Gf.componentOn_mem_Kf (by simp)))) i)))), by
  rintro _ _ U hX x ⟨_, ⟨b, hf⟩, h₀⟩
  obtain ⟨⟨u, a, rfl⟩, he, hR⟩ := hf.1, x.isEigenform b h₀, x.attached_galRep b h₀
  have A j k := hπ (Gf.supportedOn_mono (by simp) (atSplit_mem_supportedOn (O.apart.2 j j) k))
  set_option backward.isDefEq.respectTransparency false in
    refine ⟨by simpa using! ((isLabelledColumn_of_hasProductLabel h u.1.2 he hR (fun v m k
      g ↦ congr($(And.elim levelSpace_le_sphericalAt (by simp; clear * - m k hX h hQ; grind [(h.1 ▸
      Subtype.range_coe : Set.range O.twistPlace = ϑ.Q)]) (BaseLevel.formsOfLevel_le_levelSpace hf)
      g))) fun i ↦ HasParahoricType.hasProductLabel ((forms ..).subtype.domRestrict _) (by simp)
      (a.trans_ne (h₀ ∘ congrArg _) <| piTensorElem_apply_eq_zero i ·)
      (D.hasParahoricType_chosenGLRep (A (.inl i) · ▸ rfl)) (.of_lt_imp_ne (by simp))
      (by simpa using h.isLabel_twistedLabel i)).twist_avatar (.inv (μ := O.a)) _ _ (by
      clear * -; grind only [O.rank_lt]) h (by simp)), normalisedRep_quadratic_on_inertia h hQ he hR
      fun i ↦ ⟨?_, fun k _ a _ ↦ congr($(A _ _ ▸ levelSpace_levelOf_apply u.2 _ ⟨_,
      (Subgroup.mulSingle_mem_pi ..).2 fun _ ↦ (mem_rangeParabolic_iff _).2 fun _ _ _ ↦
      a ?_⟩ (reduceFamily_atSplit ..)).1).trans ?_⟩⟩ <;> open Calc in simp +contextual [*,
      AuxPair.auxLevelChar, Fintype.prod_eq_single i, MulChar.one_apply, ite_eq_iff]
    rw [← Matrix.det_submatrix_equiv_self (O.incl.toEquivRange.trans (.subtypeEquivProp
      (by open Calc in simp)))]; rfl⟩
```
