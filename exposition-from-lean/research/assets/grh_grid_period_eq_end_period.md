---
type: lemma
title: "The final grid period is a scalar multiple of the end period"
status: draft
source:
  kind: note
depends_on: [grh_of_alg_form_to_alg_form, grh_exists_lift_of_alg_form_eq_smul, grh_is_edge_family_grid, grh_m_eq_two_mul_varrho_add_two, grh_is_std_signed_space, grh_grid_signs_eq_one, grh_level_index_eq_untwisted, grh_std_level_index_level_of_subgroup, grh_is_arrow_mod_datum, grh_coe_form_lift, grh_jet_scale_ne_zero, grh_principal_level_le_level_of_subgroup, grh_principal_forms_finite_dim, grh_is_primitive_root_zeta, grh_gap_inst_weil_data_e, grh_mu0_has_weight, grh_splitting_char_u1_weights, grh_grid_space_diag]
uses_definitions: [grh_grid_period, grh_end_period, grh_edge_tuple, grh_grid_path_map, grh_of_alg_form, grh_grid_param, grh_level_index, grh_end_chain, grh_end_weight_data, grh_leg_descents, grh_end_index, grh_grid_harmonic, grh_grid_space, grh_space_y, grh_end_kernel, grh_vacuum_datum, grh_chain_2, grh_end_level, grh_end_datum, grh_end_branching, grh_period_pairing, grh_end_block_point, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_grid_modulus, grh_grid_signs, grh_grid_form, grh_end_to_alg_form, grh_vacuum_scale, grh_kernel_lift, grh_lift_move, grh_mod_datum, grh_is_lift_weight, grh_jet_scale, grh_flip_scalar, grh_diagonal_period_form, grh_grid_diag_equiv, grh_reindex, grh_end_pairing, grh_space_is_std, grh_signed_space, grh_stably_unram, grh_std_space_2, grh_grid_char, grh_grid_tame_part, grh_grid_weight, grh_class_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridPeriod_eq_endPeriod"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "110-134"
  statement_hash: "de0860c86dc2"
  proof_hash: "9161059787ce"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D'`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with stage number $`m`$ and CM field $`E`$. For each $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$, let $`\Lambda_\vartheta`$ be a complex-linear functional on the space of complex-valued functions on the set $`\mathcal S_\vartheta`$ of [edge tuples](../definitions/grh_edge_tuple.md). An edge tuple assigns to every ordered pair of grid nodes a matrix over the residue ring of the [grid modulus](../definitions/grh_grid_modulus.md) $`\mathfrak m_\vartheta`$, with rows indexed by the target node and columns by the source node. Fix $`g\in G_\infty(E,\epsilon^{0}_{\mathrm{true},m,m})`$, with $`\epsilon^{0}_{\mathrm{true},m,m}`$ the [signs](../definitions/grh_grid_signs.md) at $`(\mathrm{true},m,m)`$. Here $`G_\infty(E,\epsilon)`$ is the product over the infinite places of $`E`$ of the complex unitary groups of $`\mathrm{diag}(\epsilon)`$.

There exists $`\beta\in\mathbb C`$ such that, for every $`\vartheta\in\mathrm{Twist}^{(m)}`$, every $`\Xi\in\mathcal F_{\mathrm{false}}(0,m)`$, and every $`\phi\in\mathcal F_{\mathrm{true}}(0,m)`$, one has

```math
\mathscr P_m(\Lambda;(\vartheta,\Xi,\phi),g)
=\beta\,\mathscr P^{\mathrm{end}}(\Lambda_\vartheta,F),
\qquad F(\mathrm{false})=\Xi,\quad F(\mathrm{true})=\phi.
```

The subscript $`m`$ indicates that the [grid period](../definitions/grh_grid_period.md) $`\mathscr P_m`$ is taken at stage $`m`$, with the bound $`m\le m`$, and $`\mathscr P^{\mathrm{end}}`$ is the [end period](../definitions/grh_end_period.md). The [space of forms](../definitions/grh_grid_form.md) $`\mathcal F_z(0,m)`$ consists of bounded automorphic forms on the offset-zero grid space at $`(z,0,m)`$ that are fixed by right convolution with the type kernel for the [doubled parameter](../definitions/grh_grid_param.md) $`-l^{0}_{z,0,m}`$ whenever that kernel is integrable.

## Proof

Write $`z=0,1`$ for the two Boolean labels, with $`0`$ standing for false. In column $`m`$ put

```math
I_{z,j}=I_z(j,m),\qquad
K_{\vartheta,z,j}=K^{\mathrm{end}}_{z,j},\qquad
L_{\vartheta,z,j}=[\mathrm{GL}_{I_{p}}(R_\vartheta):\bar K_{\vartheta,p}],\quad p=(z,j,m).
```

Here $`I_z(j,m)`$ is the [index set of the end node](../definitions/grh_end_index.md), $`K^{\mathrm{end}}_{z,j}`$ is the [end level](../definitions/grh_end_level.md) of $`\vartheta`$, and $`L_{\vartheta,z,j}`$ is the [index of the node level](../definitions/grh_level_index.md), with $`R_\vartheta=\mathcal O_E/\mathfrak m_\vartheta`$. The grid modulus is nonzero and coprime to its conjugate. The end level lies in the standard integral subgroup and contains the [principal congruence subgroup at the absolute norm of the grid modulus](grh_principal_level_le_level_of_subgroup.md), since that norm belongs to the ideal. This principal subgroup is open, being cut out by congruences at finitely many finite places, so the end level is open as well. By the definition of the end level and [the standard level index of a level defined by a subgroup](grh_std_level_index_level_of_subgroup.md), the standard level index of $`K_{\vartheta,z,j}`$ equals $`L_{\vartheta,z,j}`$ after casting to $`\mathbb C`$. These indices are nonzero because they are indices of subgroups of general linear groups over the finite residue ring of the grid modulus. Write $`\mathbf 1`$ for the trivial twist. By [the untwisted description of the level index](grh_level_index_eq_untwisted.md), $`L_{\vartheta,z,j}=L_{\mathbf 1,z,j}`$ whenever $`z=1`$ or $`j>0`$, since both sides then equal the cardinality of the general linear group over the residue ring of the untwisted grid modulus.

Fix $`z`$. For $`j\le m`$, let $`A_{z,j}`$ denote the [highest-vector coefficient map](../definitions/grh_of_alg_form.md) $`\phi\mapsto F_\phi`$ at the signs of node $`(z,j,m)`$ and doubled parameter $`-l^{0}_{z,j,m}`$. Its input is an algebraic form of the weight at that node given by the [end weight data](../definitions/grh_end_weight_data.md). The same weight data supply the Harish–Chandra parameter conditions for all $`j\le m`$. All the spaces in this column at offset zero are [standard](../definitions/grh_space_is_std.md). By the definition of the [grid space](../definitions/grh_grid_space.md), the space at $`(0,0,m)`$ is the [chosen space](../definitions/grh_space_y.md) $`Y_m`$. At $`m\le m`$ its signs are all $`+1`$ and its adelic frame is the identity, by part 1 of [standardness of the terminal spaces](grh_principal_forms_finite_dim.md). The [lift count formula](grh_m_eq_two_mul_varrho_add_two.md) gives $`m=2\varrho+2\ge 2`$, so every other space in this column is a [signed diagonal space](../definitions/grh_signed_space.md). Its signs are all $`+1`$ by [the sign formula at and beyond column](grh_grid_signs_eq_one.md) $`m`$, applied at $`m\le m`$. The field $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). It contains the [chosen primitive root of unity of order](grh_is_primitive_root_zeta.md) $`N_1`$, and $`5040\mid N_1`$ since $`18480\mid N_0`$ and $`3^5\mid N_1/N_0`$. Raising this root to $`N_1/5040`$ gives one of order $`5040`$. Thus [standardness of the all-positive signed space](grh_is_std_signed_space.md) supplies the identity frame at each remaining node.

For an edge tuple $`S`$ for $`\vartheta`$ and a starting form $`F_z`$ at $`(z,0,m)`$, write $`T_j=\Theta^{S,\mathrm{end}}_{z,j}(F_z)`$ for the [chain of end lifts](../definitions/grh_end_chain.md) and $`Q_j=\Theta^{S}_{z,j,m}(F_z)`$ for the [grid path map](../definitions/grh_grid_path_map.md).

We prove by induction that for each $`j\le m`$ there is a complex number $`c_{z,j}`$, uniform in $`\vartheta,S,F_z`$, for which the underlying function of $`Q_j`$ is

```math
Q_j=A_{z,j}\left(\frac{c_{z,j}L_{\vartheta,z,j}}{L_{\vartheta,z,0}}\,T_j\right).
```

At $`j=0`$, the [composite of leg descents](../definitions/grh_leg_descents.md) is the identity at column $`m`$, so $`Q_0=F_z`$. The empty algebraic chain is the identity on the algebraic input, so $`T_0=\phi_{F_z}`$, the algebraic form attached by the [endpoint isomorphism](../definitions/grh_end_to_alg_form.md). The space at $`(z,0,m)`$ is standard by the preceding argument, and the end weight data supply the Harish–Chandra condition at $`0\le m`$. [The recovery of the form from its algebraic coefficient](grh_of_alg_form_to_alg_form.md) then gives $`A_{z,0}(T_0)=F_z`$ as an equality of underlying functions. Thus $`c_{z,0}=1`$ works.

Suppose the formula holds at $`j`$ and $`j+1\le m`$. Let $`f_{\vartheta,S}=\Psi\otimes\varphi^\circ`$ be the [vacuum datum](../definitions/grh_vacuum_datum.md) for the indicator $`\Psi`$ of the matrix that $`S`$ assigns to the edge from $`(z,j,m)`$ to $`(z,j+1,m)`$. Write $`k_{\vartheta,z,j}=k^{\mathrm{end}}_{z,j}`$ for the [end kernel](../definitions/grh_end_kernel.md) of $`\vartheta`$ and put

```math
v_{z,j}=c_{\mathrm{vac}}^{|I_{z,j+1}\times I_{z,j}|},
```

where $`c_{\mathrm{vac}}`$ is the [vacuum scaling factor](../definitions/grh_vacuum_scale.md) of $`P`$ at the exponent $`s`$ of $`D'`$. This factor is chosen with a nonvanishing certificate, so $`v_{z,j}\ne 0`$. The definitions of the [end datum](../definitions/grh_end_datum.md), of the [chain](../definitions/grh_chain_2.md), and of the composite $`L_{j-1}\circ\cdots\circ L_0`$, together with the linearity of the [theta lift](../definitions/grh_kernel_lift.md) $`\Theta_K`$ in the datum, give

```math
T_{j+1}=v_{z,j}\,\Theta_{k_{\vartheta,z,j}}(f_{\vartheta,S})T_j.
```

The recursion for the grid path map gives $`Q_{j+1}`$ by applying the [theta lift along a grid step](../definitions/grh_lift_move.md) $`\theta_{z,j,m}`$ to $`Q_j`$ along this same edge. Since $`j+1\le m`$, both target coordinates are at most $`m`$, so [the edge-family property of the grid](grh_is_edge_family_grid.md) applies to the step increasing the first coordinate. For the grid modulus and the indicator datum above, [the arrow property of modular data](grh_is_arrow_mod_datum.md) supplies the forward arrow for this step. It identifies the underlying function of this move with the adelic theta lift by [the underlying function of a form lift](grh_coe_form_lift.md). Its adelic datum is the integrated Fock vector of the grid joint harmonic with $`f_{\vartheta,S}`$, by the definitions of the [modular datum](../definitions/grh_mod_datum.md) and of the vacuum datum.

To compare this adelic lift with the algebraic one, use standardness at $`(z,j,m)`$ and $`(z,j+1,m)`$. The positive signs and identity frames force both Gram matrices to be identities by the defining frame relation, so the two spaces are the [standard spaces](../definitions/grh_std_space_2.md) on their index sets. Use the [Weil datum](grh_gap_inst_weil_data_e.md) of $`P`$ at $`s`$.

At either index set $`I`$, the [grid character](../definitions/grh_grid_char.md) starts with $`\mu^0_{j+1}`$, of weight $`-w_{j+1}`$ and tame part $`\omega^{j+1}`$ by [the weight formula for the indexed character](grh_mu0_has_weight.md). On the true grid, the $`(j+1)`$-st power of the weight-zero twist leaves that weight unchanged and multiplies the tame part by the corresponding power of the twist's residue characters. Part 4 of [the splitting character weight rules](grh_splitting_char_u1_weights.md) adds $`\lfloor (|I|+1-z)/2\rfloor`$ to the weight while preserving the [tame part](../definitions/grh_grid_tame_part.md), which is the same at both ranks. The result is the [grid weight](../definitions/grh_grid_weight.md) at rank $`|I|`$. The step condition in the end weight data supplies a [lift weight](../definitions/grh_is_lift_weight.md) with the target-rank grid character's weight and identifies the source-rank grid character's weight with the determinant exponent at $`j+1`$. The Harish–Chandra conditions at both nodes follow from $`j\le m`$ and $`j+1\le m`$. With these substitutions, the [grid harmonic](../definitions/grh_grid_harmonic.md) $`P^{\mathrm{grid}}`$ is exactly the joint harmonic used in [the comparison of adelic and algebraic lifts](grh_exists_lift_of_alg_form_eq_smul.md), with the negated doubled grid parameters at both nodes. The definition of $`k^{\mathrm{end}}_{z,j}`$ identifies $`k_{\vartheta,z,j}`$ with the theta kernel at level $`K_{\vartheta,z,j}`$ and scale $`1\cdot\mathrm{per}_P(s)`$, with $`\mathrm{per}_P`$ the [Taylor scale](../definitions/grh_jet_scale.md). This scale is [nonzero](grh_jet_scale_ne_zero.md).

The comparison theorem therefore supplies a scalar $`b_{z,j}`$ before the twist, level, finite datum, and input algebraic form are specified. Applied to an algebraic input $`\psi`$, it expresses the adelic lift of $`A_{z,j}(\psi)`$ as

```math
\frac{b_{z,j}}{L_{\vartheta,z,j}}\,A_{z,j+1}\bigl(\Theta_{k_{\vartheta,z,j}}(f_{\vartheta,S})\psi\bigr).
```

Substitute $`\psi=(c_{z,j}L_{\vartheta,z,j}/L_{\vartheta,z,0})T_j`$ from the induction hypothesis. Linearity, the formula for $`T_{j+1}`$, and cancellation of $`L_{\vartheta,z,j}`$ give

```math
Q_{j+1}=A_{z,j+1}\left(\frac{b_{z,j}c_{z,j}}{v_{z,j}L_{\vartheta,z,0}}\,T_{j+1}\right).
```

Take $`c_{z,j+1}=b_{z,j}c_{z,j}/(v_{z,j}L_{\mathbf 1,z,j+1})`$. Since $`j+1>0`$, the level index in this choice equals $`L_{\vartheta,z,j+1}`$ for every twist. This proves the induction formula.

Now fix the given $`g`$. The integral identity for the [branching matrix](../definitions/grh_end_branching.md) $`B^{\mathrm{end}}`$ supplies a scalar $`a_g`$ uniformly for all pairs of terminal algebraic forms, all rank-one finite adelic points, and all levels on the first terminal group. Apply it at the standard space of the first terminal node, with the open subgroup $`K_{\vartheta,0,m}`$ of the standard integral subgroup and rank-one point $`u_\vartheta^m`$, where $`u_\vartheta=\mathsf f_{\mathfrak m_\vartheta}`$ is the [flip scalar](../definitions/grh_flip_scalar.md) of the grid modulus. Both terminal chains have the required end weights by construction. At $`m\le m`$, the [orthogonal sum description of the diagonal grid spaces](grh_grid_space_diag.md) identifies the second terminal space with the first plus the signed line, relabelled by the diagonal bijection. The adelic block map in the [diagonal period pairing](../definitions/grh_diagonal_period_form.md) is the block sum with $`(1,u_\vartheta^m)`$ followed by relabelling via the [diagonal bijection](../definitions/grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_m`$. At the finite places this is the [end block point](../definitions/grh_end_block_point.md) $`h\mapsto\mathrm{diag}(h,u_\vartheta^{m})`$ by the definitions of the block sum and of [relabelling](../definitions/grh_reindex.md). The real translate is right multiplication by $`(g,1)`$ in both the diagonal period and the branching identity.

For each $`S`$, let $`T^0`$ and $`T^1`$ be the terminal algebraic chains from $`\Xi`$ and $`\phi`$, respectively, and let $`J(S)`$ be the [class integral](../definitions/grh_class_integral.md) of $`h\mapsto\bigl\langle T^0(h),T^1(\mathrm{diag}(h,u_\vartheta^{m}))\bigr\rangle_{\mathrm{end}}`$, with the [end pairing](../definitions/grh_end_pairing.md), over $`\Gamma_f\backslash G_f(E,I_{0,m})`$, normalized to give $`K_{\vartheta,0,m}`$ volume one. Here $`\Gamma_f`$ is the finite adelic image of the rational unitary group of the identity form on $`I_{0,m}`$. The integrand is left $`\Gamma_f`$-invariant by rational equivariance of the two algebraic forms and the branching matrix's invariance for a rational block with last entry $`1`$. The branching identity evaluates the diagonal pairing of $`A_{0,m}(T^0)`$ and $`A_{1,m}(T^1)`$ as $`a_g J(S)/L_{\vartheta,0,m}`$. The branching pairing is complex bilinear, with matrix expression $`v'^{\mathsf T}B^{\mathrm{end}}v`$ for the integer branching matrix $`B^{\mathrm{end}}`$.

In the grid period, the first input is scaled by $`L_{\vartheta,0,0}`$ before applying the path map. The path map is linear and the [period pairing](../definitions/grh_period_pairing.md) is complex bilinear. Thus the induction formula at $`m`$ and the branching calculation give the following value for the function of $`S`$ to which $`\Lambda_\vartheta`$ is applied:

```math
L_{\vartheta,0,0}
\frac{c_{0,m}L_{\vartheta,0,m}}{L_{\vartheta,0,0}}
\frac{c_{1,m}L_{\vartheta,1,m}}{L_{\vartheta,1,0}}
\frac{a_g}{L_{\vartheta,0,m}}\,J(S)
=\left(a_g c_{0,m}c_{1,m}\frac{L_{\mathbf 1,1,m}}{L_{\mathbf 1,1,0}}\right)J(S).
```

The last equality cancels the nonzero indices on the first grid and uses the untwisted index identity on the second grid at both endpoints. Take $`\beta`$ to be the scalar in parentheses. Applying $`\Lambda_\vartheta`$ and moving $`\beta`$ outside by complex linearity gives $`\beta\Lambda_\vartheta(J)`$. By the definition of $`\mathscr P^{\mathrm{end}}`$, $`\Lambda_\vartheta(J)`$ is the end period of the Boolean-indexed pair with entries $`\Xi`$ and $`\phi`$. The construction of $`\beta`$ precedes the choice of twist and both starting forms, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L110-L134)

```lean
/-- At the last stage j = m, for each real point g there is β with period `Data.gridPeriod` equal
to β·`Data.endPeriod`(Λ(ϑ), Ξ, φ) for all (ϑ, Ξ, φ). -/
lemma gridPeriod_eq_endPeriod Λ g : ∃ β, ∀ x, D'.gridPeriod Λ x le_rfl g =
  β * endPeriod (Λ x.1) (·.rec x.2.1 x.2.2) := by
  -- the lifts along a last column are chains of theta kernels
  have C z {j} (hj : j ≤ D'.m) : ∃ c, ∀ ϑ (S : EdgeTuple ϑ) F, (gridPathMap S z j _ F).1 =
      ofAlgForm (-D'.gridParam z 0 j _) _
    ((c * levelIndex ϑ z j D'.m / levelIndex ϑ z 0 D'.m) • endChain S z j F) := by
    induction' j with j ih <;> obtain ⟨U, W⟩ := (D'.endWeightData z).2.2
    · exact ⟨1, by simp [gridPathMap,
        legDescents]; intros; erw [ofAlgForm_toAlgForm (W 0 hj)]⟩
    obtain ⟨⟨c, ih⟩, H, e⟩ := ih (by omega), U j
    refine (exists_lift_ofAlgForm_eq_smul (W j (by omega)) (W _ hj) H (c := 1 * P.jetScale D'.s)
      (by simp)).imp' (· * c / P.vacuumScale D'.s ^ Fintype.card
      (D'.EndIndex z j.succ × D'.EndIndex z j) / D'.levelIndex 1 z j.succ D'.m)
      fun _ u _ _ _ ↦ ((isEdgeFamily_grid id true rfl).isArrow_modDatum.1.coe_formLift _).trans ?_
    rw [ih, gridHarmonic, e]; repeat refine isStd_gridSpace.std_induction ?_
    erw [u _ _ (endKernel.eq_1 ..).symm (vacuumDatum ..)]; simp [compUpTo, chain, endChain,
      levelIndex_eq_untwisted, endLevel, Modulus.stdLevelIndex_levelOfSubgroup, endDatum,
      funext_iff, field]
  choose c hc using (C · le_rfl)
  choose β H using D'.endBranching.2.2 g
  use β * (∏ z, c z) * D'.levelIndex 1 true D'.m D'.m / D'.levelIndex 1 true 0 D'.m,
    fun _ ↦ congr(Λ _ fun S ↦ $(by
    simp [periodPairing]; erw [hc, hc, H _ _ _ _ (endLevel ..)]
    simp [endLevel, Modulus.stdLevelIndex_levelOfSubgroup, levelIndex_eq_untwisted, field,
      endBlockPoint])).trans ((Λ _).map_smul ..)
```
