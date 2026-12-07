---
type: lemma
title: "Equivariance of first-column theta descents under the edge-tuple action"
status: draft
source:
  kind: note
depends_on: [grh_m_eq_two_mul_varrho_add_two, grh_reduction_k0_lift_mod, grh_is_edge_family_grid, grh_pair_weil_mod_datum_single, grh_grid_char_det, grh_is_arrow_mod_datum, grh_form_rep_form_lift]
uses_definitions: [grh_grid_modulus, grh_leg_descents, grh_tuple_action, grh_edge_char_prod, grh_leg_edges, grh_lift_mod, grh_descent_move, grh_edge_char, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_grid_kernel, grh_mod_descent, grh_mod_datum, grh_grid_char, grh_is_mu_edge, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.formRep_legDescents_tupleAction"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "79-92"
  statement_hash: "0ab3d55c61e0"
  proof_hash: "3ede9cd3bea7"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with number of lifts $`m`$ and CM field $`E`$, and $`\vartheta`$ an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) for $`D`$. Put $`\mathfrak m=\mathfrak m_\vartheta`$, the [grid modulus](../definitions/grh_grid_modulus.md), and $`R=\mathcal O_E/\mathfrak m`$. For every node $`p\in\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$, write $`I_p`$ for its basis index set. Let $`g=(g_p)_p`$ with $`g_p\in\mathrm{GL}_{I_p}(R)`$, and assume $`g_{(z,0,m)}=1`$ for both Boolean values $`z`$.

For any $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`b\in\mathbb N`$, write $`p_i=(z,0,i)`$ and let $`\mathcal F_i`$ be the complex space of forms on the offset-zero grid space at $`p_i`$ of type $`e^-_z(0,i)`$, the [archimedean kernel](../definitions/grh_grid_kernel.md) at $`p_i`$. Write $`\rho_i`$ for finite adelic right translation on $`\mathcal F_i`$. Let $`S`$ be an edge tuple, assigning to each ordered pair of nodes $`(p,q)`$ a matrix $`S_{p,q}`$ over $`R`$ with rows indexed by $`I_q`$ and columns by $`I_p`$. Let $`F\in\mathcal F_m`$ and let $`k\in K_0(E,I_{p_b})`$, the stabilizer of the standard integral lattice in the finite adelic unitary group at $`p_b`$. Suppose $`k`$ reduces modulo $`\mathfrak m`$ to $`g_{p_b}`$ and that $`b=m`$ implies $`k=1`$.

Define $`(g\cdot S)_{p,q}=g_q^{-1}S_{p,q}g_p`$. Write $`\Theta^{S}_{z,0,b}`$ for the [composite of the theta descents](../definitions/grh_leg_descents.md) from $`p_m`$ to $`p_b`$, each using the indicator of the matrix assigned by $`S`$ to the corresponding upward edge. By convention $`\Theta^{S}_{z,0,m}`$ is the identity and $`\Theta^{S}_{z,0,b}`$ is the zero map for $`b>m`$. For $`e_i=(p_i,p_{i+1})`$, let $`\chi_{e_i}`$ be the residue-ring [edge character](../definitions/grh_edge_char.md) for $`\vartheta`$ on that edge, restricted to $`R^\times`$. Then in $`\mathcal F_b`$,
```math
\rho_b(k)\bigl(\Theta^{g\cdot S}_{z,0,b}F\bigr)
=\left(\prod_{b\le i< m}\chi_{e_i}\bigl(\det(g_{p_{i+1}})\det(g_{p_i})^{-1}\bigr)\right)\Theta^{S}_{z,0,b}F.
```
The determinants are units of $`R`$, and the product is $`1`$ when $`b\ge m`$.

## Proof

Fix $`P,D,\vartheta,g,z,S,F`$ and prove the identity for all $`b`$, keeping the choice of $`k`$ universally quantified at each index. At $`b=m`$ both composites are the identity, the product is empty, and $`k=1`$, so right translation is the identity as well. For $`b>m`$ both composites are zero and right translation is linear.

Suppose $`b< m`$ and the identity holds at $`b+1`$. Put $`u=1`$ at $`p_{b+1}`$ if $`b+1=m`$, and otherwise put $`u=\widetilde{g_{p_{b+1}}}`$, the [chosen lift](../definitions/grh_lift_mod.md). In the first case $`u`$ reduces to $`g_{p_{b+1}}`$ by the hypothesis on $`g`$ and because reduction is a homomorphism. In the second case this follows from [the reduction of the chosen lift](grh_reduction_k0_lift_mod.md). Thus $`u`$ satisfies both conditions on the translating element in the induction hypothesis.

Write $`y=S_{p_b,p_{b+1}}`$ and $`x=g_{p_{b+1}}^{-1}yg_{p_b}`$. For a matrix $`w`$ on this edge, write $`A_w=\theta^*_{z,0,b}(w)\colon\mathcal F_{b+1}\to\mathcal F_b`$ for the [theta descent](../definitions/grh_descent_move.md) with matrix $`w`$. By the definitions of $`\theta^*_{z,0,b}`$ and of the [theta descent with residue data](../definitions/grh_mod_descent.md), $`A_w`$ is the form lift for the swapped pair theta kernel, with datum $`\phi_w`$ the [modular datum](../definitions/grh_mod_datum.md) $`v\otimes\mathbf 1_{\{w\}}\otimes\varphi^\circ`$ built from the matrix indicator $`\mathbf 1_{\{w\}}`$ and the Fock vector $`v`$ of the grid harmonic for offset $`0`$, direction $`\mathrm{false}`$, Boolean parameter $`\neg z`$, and index $`b`$. The vertical case of [the edge-family property of the grid](grh_is_edge_family_grid.md) applies to the family indexed by twists via the identity, with coordinates $`(0,b)`$ and $`(0,b+1)`$. Its bounds are $`0\le m`$ and $`b+1\le m`$. The second component of [the arrow property of modular data in an edge family](grh_is_arrow_mod_datum.md) therefore gives the arrow condition for $`\phi_x`$ on the swapped kernel, from the type with Boolean argument $`\mathrm{true}`$ at $`p_{b+1}`$ to the type with the same argument at $`p_b`$.

For the unswapped pair, set $`a=\mu^{\neg z}_{\vartheta,b,I_{p_b}}`$ and $`a'=\mu^{\neg z}_{\vartheta,b,I_{p_{b+1}}}`$, the [grid characters](../definitions/grh_grid_char.md). Let $`\widetilde k=(1,k)`$ and $`\widetilde u=(1,u)`$ in the respective full adelic unitary groups, using the inclusions of the lattice stabilizers. The reduction identities give $`x=\overline u^{-1}y\overline k`$, where the bars denote reduction modulo $`\mathfrak m`$. Hence [the Weil action on a single-matrix modular datum](grh_pair_weil_mod_datum_single.md) sends $`\phi_x`$ to $`c\phi_y`$ under $`(\widetilde k,\widetilde u)`$ in the unswapped representation, with
```math
c=a(\det\widetilde u)\,a'(\det\widetilde k)^{-1}.
```
The swapped representation exchanges the two group arguments, so $`(\widetilde u,\widetilde k)`$ sends $`\phi_x`$ to $`c\phi_y`$ for the swapped kernel. Apply [equivariance of the theta lift under finite-adelic right translation](grh_form_rep_form_lift.md) to this kernel, using the arrow condition for $`\phi_x`$ from $`\mathcal F_{b+1}`$ to $`\mathcal F_b`$ and the finite translations by $`u`$ on the source and $`k`$ on the target. For every $`H\in\mathcal F_{b+1}`$, equivariance gives the chosen lift of $`\rho_{b+1}(u)H`$ with datum $`c\phi_y`$. Linearity in the datum gives
```math
\rho_b(k)A_xH=c\,A_y\bigl(\rho_{b+1}(u)H\bigr).
```

On the edge $`e_b`$ the first natural-number coordinates agree, so $`e_b`$ is a $`\mu`$-edge [↗](../definitions/grh_is_mu_edge.md) exactly when $`z`$ is false. Thus the edge character selects the tame character with Boolean parameter $`\neg z`$ and index $`b`$. By [the determinant formula for grid characters](grh_grid_char_det.md), the two character values in $`c`$ are evaluations of this same residue-ring character on $`\det(g_{p_{b+1}})`$ and $`\det(g_{p_b})`$, respectively. Multiplicativity on units gives
```math
c=\chi_{e_b}\bigl(\det(g_{p_{b+1}})\det(g_{p_b})^{-1}\bigr).
```

Denote the character product in the statement at index $`j`$ by $`C_j`$. The recursion for the leg descents, the single-step identity with $`H=\Theta^{g\cdot S}_{z,0,b+1}F`$, and the induction hypothesis give
```math
\begin{aligned}
\rho_b(k)\Theta^{g\cdot S}_{z,0,b}F
&=c\,A_y\bigl(\rho_{b+1}(u)\Theta^{g\cdot S}_{z,0,b+1}F\bigr)\\
&=c\,C_{b+1}\,A_y\bigl(\Theta^{S}_{z,0,b+1}F\bigr)\\
&=c\,C_{b+1}\,\Theta^{S}_{z,0,b}F.
\end{aligned}
```
The second equality uses complex linearity of $`A_y`$. The edges $`e_i`$ are distinct because their source nodes have distinct last coordinates. Splitting the interval $`b\le i< m`$ into its first index $`b`$ and the indices $`b+1\le i< m`$ gives $`C_b=cC_{b+1}`$. This proves the induction step. Starting from $`b=m`$ and inducting on $`m-b`$ for $`b\le m`$ proves the identity there, and the zero-map case covers every larger natural number.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L79-L92)

```lean
/-- Let g be 1 at both nodes (0, m), and k in K_0 reduce to g(0, b), with k = 1 if b = m. Then k
translates the descent `Data.legDescents` for the moved tuple g·S to that for S, times
`Data.edgeCharProd` over its edges. -/
lemma formRep_legDescents_tupleAction {z b} S F k (e : g (z, 0, b) = (gridModulus ϑ).reductionK₀ k)
  (n : b = D.m → k = 1 := by simp [m_eq_two_mul_varrho_add_two]) : formRep _ _ k.1 (legDescents
  (tupleAction g S) z b F) = edgeCharProd g (D.legEdges z b) • legDescents S z b F := by
  fun_induction legDescents S z b <;> rw [legDescents]
  rename_i b l i
  let u := ite (b + 1 = D.m) 1 (liftMod (g (z, 0, b + 1)))
  have U : g _ = Modulus.reductionK₀ _ u := by grind [reductionK₀_liftMod]
  simp [tupleAction, *]
  refine ((isEdgeFamily_grid id false rfl zero_le l).isArrow_modDatum.2.formRep_formLift_of_eq_smul
    (pairWeil_modDatum_single k u) _).trans (congr(_ • descentMove _
      $(i u U (ite_eq_left ·))).trans ?_)
  simp [gridChar_det, smul_smul, edgeCharProd, legEdges, prod_eq_prod_Ico_succ_bot,
    edgeChar, *]; ring
  by_cases ‹ℕ› = D.m <;> simp_all [legEdges, edgeCharProd, not_lt.2]
```
