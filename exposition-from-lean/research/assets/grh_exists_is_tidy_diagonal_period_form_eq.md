---
type: lemma
title: "A tidy grid formula for the initial diagonal period"
status: draft
source:
  kind: note
depends_on: [grh_triangle_order_eq_mul_level_index, grh_exists_is_level_tidy_iota_plus_eq, grh_card_matrix_le_tuple_bound, grh_edge_char_prod_mul, grh_diagonal_period_form_tuple_action, grh_m_eq_two_mul_varrho_add_two, grh_level_index_eq_untwisted]
uses_definitions: [grh_is_tidy, grh_data_path, grh_triangle_order, grh_diagonal_period_form, grh_iota_plus, grh_grid_period, grh_node_level, grh_grid_diag_equiv, grh_edge_char_prod, grh_tuple_action, grh_tuple_bound, grh_grid_path_map, grh_level_index, grh_parameters_2, grh_data_2, grh_grid_form, grh_grid_space, grh_grid_kernel, grh_triangle_modulus, grh_grid_modulus, grh_node_index, grh_edge_char, grh_grid_signs, grh_is_short_sum, grh_leg_descents]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isTidy_diagonalPeriodForm_eq"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "242-272"
  statement_hash: "db9a958fb272"
  proof_hash: "cd54c1d24d16"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with CM field $`E`$ and number of lifts $`m`$. Use $`V`$ and $`Z`$ for the Boolean grid labels false and true, and write $`p_{z,i}=(z,0,i)`$. Let $`F_{z,i,j}=\mathcal F_z(i,j)`$ be the complex [space of forms](../definitions/grh_grid_form.md) on the [grid space](../definitions/grh_grid_space.md) $`V_z(i,j)`$ of type $`e^-_z(i,j)`$, the [archimedean kernel](../definitions/grh_grid_kernel.md) at that node. Write $`\iota^+_{\vartheta,z,b}:F_{z,0,m}\to F_{z,0,b}`$ for the [iterated point descent](../definitions/grh_iota_plus.md), and write $`T_z(\vartheta,i)=\lvert\mathrm{GL}_{I_z(0,i)}(R_z)\rvert`$ for the [order of the general linear group](../definitions/grh_triangle_order.md) on the index set $`I_z(0,i)`$ over the residue ring $`R_z`$ of the [triangle modulus](../definitions/grh_triangle_modulus.md) $`\mathfrak m^{\triangle}_{z,\vartheta}`$. Write $`1`$ for the trivial $`m`$-fold twist.

For an $`m`$-fold twist $`\vartheta`$, let $`R_\vartheta=\mathcal O_E/\mathfrak m_\vartheta`$ be the residue ring of the [grid modulus](../definitions/grh_grid_modulus.md). An edge tuple $`S`$ assigns to every ordered pair of nodes $`e=(p,q)`$ an $`R_\vartheta`$-matrix $`S_e`$ with rows indexed by the [basis index set](../definitions/grh_node_index.md) $`I_q`$ and columns indexed by $`I_p`$. A grid datum is a complex linear functional on the space of all complex-valued functions of these tuples. Let $`w=\mathsf E_0`$ be the set of stage-$`0`$ [path edges](../definitions/grh_data_path.md), the union of the directed edges $`p_{z,i}\to p_{z,i+1}`$ for $`z\in\{V,Z\}`$ and $`0\le i< m`$.

Put $`H_p=\bar K_{\vartheta,p}`$, the [node level](../definitions/grh_node_level.md), in $`G_p=\mathrm{GL}_{I_p}(R_\vartheta)`$. A family $`g=(g_p)_p`$ acts on tuples by $`(A_gS)_{(p,q)}=g_q^{-1}S_{(p,q)}g_p`$. Write $`\chi_\vartheta(g)=\chi_w(g)`$ for the [edge character product](../definitions/grh_edge_char_prod.md), the product over $`e=(p,q)\in w`$ of the [edge characters](../definitions/grh_edge_char.md) $`\chi_e`$ for $`\vartheta`$ evaluated at $`\det g_q/\det g_p`$. A datum is [tidy](../definitions/grh_is_tidy.md) of order $`4m`$ on $`w`$ if it sends $`f\circ A_g`$ to $`\chi_\vartheta(g)`$ times its value at $`f`$ for every $`f`$ and every admissible $`g`$, and is a sum of at most $`N_\vartheta^{4m}`$ weighted point evaluations. Here admissibility means that $`g_{p_{z,m}}\in H_{p_{z,m}}`$ for both grids and that at every diagonal node $`(Z,a,a)`$ the matrix is the block extension by $`1`$ of the matrix at $`(V,a,a)`$, relabelled by the [diagonal bijection](../definitions/grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_a`$. In the point-evaluation sum, each nonzero coefficient is a root of unity and its tuple has a left inverse on each $`\mu`$-edge of $`w`$, which at stage zero means each edge in the $`V`$ leg. Here the [cardinality bound](../definitions/grh_tuple_bound.md) is $`N_\vartheta=|R_\vartheta|^{(2n_m)^2}`$, where $`n_m`$ is the [rank](../definitions/grh_data_n.md) of $`D`$ at stage $`m`$.

For $`u\in G_\infty(E,\epsilon^{0}_{Z,0,0})`$, with $`\epsilon^{0}_{Z,0,0}`$ the [signs](../definitions/grh_grid_signs.md) at $`(Z,0,0)`$, let $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{0,u}`$ be the [diagonal period pairing](../definitions/grh_diagonal_period_form.md) for $`\vartheta`$ at stage zero. This archimedean group is the product, over the infinite places of $`E`$, of the complex unitary group for the diagonal matrix of the indicated signs. This form is the bilinear period over $`[U(Y_0)]`$ with the prescribed quotient measure. Its integrand at $`x`$ is $`f(x)F(j_0(x)(u,1))`$, where $`j_0(x)`$ is $`x\oplus1`$ relabelled by $`\sigma^{\mathrm{diag}}_0`$. The finite scalar in the diagonal-period map occurs to the zeroth power at this stage. The stage-zero [grid period](../definitions/grh_grid_period.md) $`\mathscr P_0`$ applies $`\Lambda_\vartheta`$ to the function of $`S`$ obtained by descending $`[\mathrm{GL}_{I_p}(R_\vartheta):\bar K_{\vartheta,p}]\,\Xi`$, with $`p=(V,0,m)`$ and the [index of the node level](../definitions/grh_level_index.md), and $`\phi`$ down their respective legs using $`S`$, and evaluating $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{0,u}`$ on the resulting pair.

There exist a complex scalar $`C`$ and a family of grid data $`(\Lambda_\vartheta)_{\vartheta\in \mathrm{Twist}^{(m)}}`$ such that, for every $`\vartheta\in \mathrm{Twist}^{(m)}`$, the datum $`\Lambda_\vartheta`$ is tidy of order $`4m`$ on $`w`$, and for every $`u\in G_\infty(E,\epsilon^{0}_{Z,0,0})`$, $`\Xi\in F_{V,0,m}`$, and $`\phi\in F_{Z,0,m}`$,

```math
T_V(\vartheta,m)\,\bigl\langle \iota^+_{\vartheta,V,0}\Xi,\iota^+_{1,Z,0}\phi\bigr\rangle^{\mathrm{diag}}_{0,u}
= C\,\mathscr P_0\bigl(\Lambda;(\vartheta,\Xi,\phi),u\bigr).
```

The order $`T_V(\vartheta,m)`$ is viewed as a complex number in this identity.

## Proof

Write $`\nu_{z,i}=[\mathrm{GL}_{I_{p_{z,i}}}(R_\vartheta):\bar K_{\vartheta,p_{z,i}}]`$ for the index of the node level. Once a twist is fixed, $`\nu_{z,i}=[G_{p_{z,i}}:H_{p_{z,i}}]`$ as a complex number. By [the comparison of triangle orders with level indices](grh_triangle_order_eq_mul_level_index.md), choose complex numbers $`\kappa_i`$ for $`0\le i\le m`$ such that $`T_V(\vartheta,i)=\kappa_i \nu_{V,i}`$ for every twist. Set $`C=\kappa_m\prod_{i=0}^{m-1}\kappa_i`$. On the $`Z`$ leg, [the untwisted description of the level index](grh_level_index_eq_untwisted.md) identifies $`\nu_{Z,i}`$ with the order of the general linear group over the residue ring of the grid modulus $`\mathfrak m_1`$ of the trivial twist. This is $`T_Z(\vartheta,i)`$ because $`\mathfrak m^{\triangle}_{Z,\vartheta}=\mathfrak m_1`$.

For each twist, apply [the level-tidy expansion of the paired descents](grh_exists_is_level_tidy_iota_plus_eq.md) with $`b=0`$ to choose $`\Phi_\vartheta`$. The union of its two leg-edge sets is $`w`$, since the row-edge ranges at stage zero are empty. Thus $`\Phi_\vartheta`$ is a [short sum](../definitions/grh_is_short_sum.md) of order $`2m`$ on $`w`$. It also satisfies $`\Phi_\vartheta(f\circ A_k)=\chi_\vartheta(k)\Phi_\vartheta(f)`$ whenever $`k_{p_{z,i}}\in H_{p_{z,i}}`$ for both grids and all $`i\le m`$. For the rest of the proof fix $`\vartheta`$ and suppress it from $`\Phi`$, $`\chi`$, and the group and level notation.

Form the finite product of coset sets

```math
X=\prod_{z\in\{V,Z\}}\prod_{i=0}^{m-1}G_{p_{z,i}}/H_{p_{z,i}}.
```

Use cosets $`aH`$ with the left multiplication action. For $`x\in X`$, take a representative of $`x_{z,i}`$ at each $`p_{z,i}`$ with $`i< m`$, and use the identity at all other nodes. Modify the resulting family at $`p_{Z,0}`$ by setting its value there to the block extension by $`1`$ of the representative at $`p_{V,0}`$, relabelled by $`\sigma^{\mathrm{diag}}_0`$. Denote the modified family by $`t_x`$. Since $`m>0`$, both values $`t_x(p_{z,m})`$ are identities. Define

```math
\Lambda_\vartheta(f)=\Phi\left(S\longmapsto\sum_{x\in X}\chi(t_x) f(A_{t_x^{-1}}S)\right).
```

This is the extension of the grid datum $`\Phi`$ with weight $`\chi(t_x)`$ and tuple map $`A_{t_x^{-1}}`$. Each coset set in $`X`$ has cardinality at most that of its group by choosing representatives. The group embeds in the corresponding square matrix space, whose cardinality is at most the [cardinality bound](../definitions/grh_tuple_bound.md) $`N_\vartheta`$ by [the bound on the number of matrices on an edge](grh_card_matrix_le_tuple_bound.md), since both node coordinates are at most $`m`$. Thus $`|X|\le N_\vartheta^{2m}`$. Each factor of $`\chi(t_x)`$ evaluates a character on a unit of the finite ring $`R_\vartheta`$, so it has finite multiplicative order, and the product has finite order as well. If $`L S_{(p,q)}=1`$, then $`t_x(p)Lt_x(q)^{-1}`$ is a left inverse for $`(A_{t_x^{-1}}S)_{(p,q)}=t_x(q)S_{(p,q)}t_x(p)^{-1}`$. By the extension property of short sums, the new datum is a short sum of order $`2m+2m=4m`$ on $`w`$.

To prove equivariance, let $`g`$ be admissible. For $`x\in X`$ put $`y=gx`$ using the left actions on the coset factors, and define $`k=t_y^{-1}gt_x`$. At any unmodified node $`p_{z,i}`$ with $`i< m`$, the elements $`g_{p_{z,i}}t_x(p_{z,i})`$ and $`t_y(p_{z,i})`$ represent the same coset, so $`k_{p_{z,i}}`$ lies in the level. At $`i=m`$ this follows from admissibility and the identities at the terminal nodes. At the modified node $`p_{Z,0}`$, admissibility and multiplicativity of the block extension give $`k_{p_{Z,0}}=\mathrm{diag}(k_{p_{V,0}},1)`$ relabelled by $`\sigma^{\mathrm{diag}}_0`$, the block embedding. The level at $`p_{V,0}`$ is trivial by the definition of the node level, so this block extension is the identity. The level equivariance of $`\Phi`$ therefore applies to $`k`$.

The matrix formula for $`A`$ gives $`A_h\circ A_l=A_{lh}`$ for any two families $`h,l`$. Since $`x\mapsto y=gx`$ permutes $`X`$, the term indexed by $`y`$ in the expansion of $`\Lambda_\vartheta(f\circ A_g)`$ can be written as

```math
\chi(t_y)\,\Phi\bigl((f\circ A_{t_x^{-1}})\circ A_k\bigr)
=\chi(t_y)\chi(k)\,\Phi(f\circ A_{t_x^{-1}})
=\chi(g)\chi(t_x)\,\Phi(f\circ A_{t_x^{-1}}).
```

Indeed, $`t_y^{-1}g=kt_x^{-1}`$ gives the argument of the first functional, and [the multiplicativity of the edge character product](grh_edge_char_prod_mul.md) with $`t_yk=gt_x`$ gives the last scalar. Summing proves the required equivariance. Together with the short-sum bound, this proves tidiness.

Now fix $`u,\Xi,\phi`$ in the stated domains. Write $`\Theta^S_{z,0,0}`$ for the [composite of leg descents](../definitions/grh_leg_descents.md) and put

```math
Q(S)=\bigl\langle \Theta^S_{V,0,0}\Xi,\Theta^S_{Z,0,0}\phi\bigr\rangle^{\mathrm{diag}}_{0,u}.
```

By [the tuple-action covariance of the diagonal period](grh_diagonal_period_form_tuple_action.md), $`Q(A_{t_x}S)=\chi(t_x)Q(S)`$ for every $`x`$. The two hypotheses of that result are precisely the identities at the terminal nodes and the block relation at $`p_{Z,0}`$ built into $`t_x`$. Apply this covariance to $`A_{t_x^{-1}}S`$ to get $`\chi(t_x)Q(A_{t_x^{-1}}S)=Q(S)`$. At stage zero, the [grid path map](../definitions/grh_grid_path_map.md) $`\Theta^S_{z,0,0}`$ is the composite of leg descents on each leg. Its linearity and the bilinearity of the period yield

```math
\mathscr P_0(\Lambda;(\vartheta,\Xi,\phi),u)
=\nu_{V,m}\Lambda_\vartheta(Q)
=\nu_{V,m}|X|\Phi(Q).
```

Finally, apply the period identity of the level-tidy expansion for the chosen $`\Phi`$, with bilinear form $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{0,u}`$. It gives

```math
\bigl\langle \iota^+_{\vartheta,V,0}\Xi,\iota^+_{1,Z,0}\phi\bigr\rangle^{\mathrm{diag}}_{0,u}
=\left(\prod_{i=0}^{m-1}T_V(\vartheta,i)T_Z(\vartheta,i)\right)\Phi(Q).
```

The product of the coset cardinalities is $`|X|=\prod_{i=0}^{m-1}\nu_{V,i}\nu_{Z,i}`$ after casting to $`\mathbb C`$. Substituting the two triangle-order identities and multiplying by $`T_V(\vartheta,m)=\kappa_m\nu_{V,m}`$ gives $`C \nu_{V,m}|X|\Phi(Q)`$, which is $`C`$ times the stage-zero grid period. The choices of $`\Phi_\vartheta`$ and $`\Lambda_\vartheta`$ were made for each twist before choosing $`u,\Xi,\phi`$, and $`C`$ was chosen before fixing the twist.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L242-L272)

```lean
/-- For some C, every ϑ has a datum Λ, tidy of order 4m on `Data.path` 0, such that
`Data.triangleOrder` at node (0, m) of V times the period `Data.diagonalPeriodForm` over U(Y₀) of
the descents `Data.iotaPlus` of Ξ, φ equals C times `Data.gridPeriod` for Λ. -/
lemma exists_isTidy_diagonalPeriodForm_eq : ∃ C Λ, ∀ ϑ, IsTidy (4 * D.m) (D.path 0) (Λ ϑ) ∧ ∀ r Ξ φ,
  triangleOrder false ϑ D.m * diagonalPeriodForm ϑ zero_le r
  (iotaPlus ϑ _ 0 Ξ) (D.iotaPlus 1 _ 0 φ) = C * gridPeriod Λ (ϑ, Ξ, φ) zero_le r := by
  choose κ K using D.triangleOrder_eq_mul_levelIndex
  choose Φ q e using (@exists_isLevelTidy_iotaPlus_eq _ D · 0 zero_le)
  let t' {ϑ} (x : ∀ p : _ × Fin D.m, _ ⧸ D.nodeLevel ϑ (p.1, 0, p.2)) : ∀ p, GL _ _
    | (z, 0, i) => if h : _ then (x (z, ⟨i, h⟩)).out else 1 | _ => 1
  let t {ϑ} x := update (@t' ϑ x) (_, 0, 0) (blockInlGL (gridDiagEquiv ..) (t' x (_, 0, 0)))
  refine ⟨κ D.m * (range D.m).prod κ, (Φ · |>.bind (fun _ x ↦ edgeCharProd (t x) (D.path 0)) fun S
    x ↦ tupleAction (t x)⁻¹ S), fun ϑ ↦ ⟨⟨fun g ⟨G, G'⟩ f ↦ ?_, add_mul 2 2 _ ▸ (q ϑ).1.bind (by
    simp; grw [prod_le_pow_card _ _ (tupleBound ϑ)]; simp; exact fun p _ ↦ (card_le_of_embedding ⟨_,
    Units.val_injective.comp Quotient.out_injective⟩).trans (by simp [card_matrix_le_tupleBound]))
    fun S x _ n ↦ ⟨(CommMonoid.torsion ℂ).prod_mem fun _ _ ↦ (edgeChar ..).isOfFinOrder
    (Units.isUnit _).isOfFinOrder, fun e a b ↦ (n e a b).imp' ((t x e.1).1 * · * (t x e.2)⁻¹.1)
    fun L h ↦ by simp [tupleAction, ← L.mul_assoc, h]⟩⟩, fun r Ξ φ ↦ ?_⟩⟩
  · simp [LinearMap.pi, ← sum_fn, ← Pi.smul_def, -smul_eq_mul]
    rw [mul_sum, ← (piCongrRight fun p ↦ toPerm (g (p.1, 0, p.2))).sum_comp, eq_comm]
    congr with x
    set y := piCongrRight _ x
    have E z i (h : i ≤ D.m) : (t' y _)⁻¹ * (g _ * t' x _) ∈ nodeLevel ϑ (z, 0, i) := by
      obtain rfl | h := h.eq_or_lt <;> simp [t', ← QuotientGroup.eq, y, ← Quotient.mk_smul_out, *]
    erw [← mul_assoc, ← edgeCharProd_mul, ← mul_inv_cancel_left (t y) (g * _), edgeCharProd_mul,
      mul_assoc, ← (q ϑ).2]
    delta tupleAction; simp
    rintro ⟨⟩ ⟨⟩ _ <;> simp [t, *, ← map_inv, ← map_mul, Subgroup.mem_bot.1 (E false ..)]
  simp +unfoldPartialApp [-diagonalPeriodForm, LinearMap.pi, gridPathMap, ← fun x ↦
    @diagonalPeriodForm_tupleAction _ D ϑ (t x) (by simp [t, t', m_eq_two_mul_varrho_add_two])
    (by simp [t]), tupleAction, mul_left_comm _ (levelIndex ..)]
  erw [e, (Φ ϑ).map_smul, (Φ ϑ).map_smul]
  simp [prod_prod_type, prod_range, K]
  simp [← Nat.card_eq_fintype_card, ← Subgroup.index_eq_card, levelIndex_eq_untwisted]; ac_rfl
```
