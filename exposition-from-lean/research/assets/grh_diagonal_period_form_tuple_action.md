---
type: lemma
title: "Transformation of the diagonal period under the grid tuple action"
status: draft
source:
  kind: note
depends_on: [grh_diagonal_period_form_form_rep, grh_form_rep_leg_descents_tuple_action, grh_reduction_k0_lift_mod, grh_m_eq_two_mul_varrho_add_two]
uses_definitions: [grh_grid_diag_equiv, grh_diagonal_period_form, grh_leg_descents, grh_tuple_action, grh_edge_char_prod, grh_data_path, grh_grid_modulus, grh_lift_mod, grh_leg_edges, grh_grid_path, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_node_index, grh_grid_signs, grh_grid_form, grh_grid_kernel, grh_edge_tuple, grh_edge_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.diagonalPeriodForm_tupleAction"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "97-106"
  statement_hash: "be11b192d0f2"
  proof_hash: "610dbf9322aa"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and $`\vartheta\in\mathrm{Twist}^{(m)}`$ an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md), where $`E`$ is the CM field and $`m`$ the number of lifts of $`D`$. Put $`\mathfrak m=\mathfrak m_\vartheta`$, the [grid modulus](../definitions/grh_grid_modulus.md) of $`\vartheta`$, and $`R=\mathcal O_E/\mathfrak m`$. The nodes are triples $`p=(z,a,b)`$ with $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`a,b\in\mathbb N`$. Write $`I_p`$ for the [basis index set](../definitions/grh_node_index.md) at $`p`$. Let $`e_0=\sigma^{\mathrm{diag}}_0`$ be the specified [bijection](../definitions/grh_grid_diag_equiv.md) from $`I_{(\mathrm{false},0,0)}\sqcup\{\ast\}`$ to $`I_{(\mathrm{true},0,0)}`$. For a matrix $`A`$ on the first index set, write $`\mathrm{diag}_{e_0}(A,1)`$ for the block diagonal extension by the one-dimensional identity, with both indices relabelled by $`e_0`$.

Let $`g=(g_p)_p`$ be a family with $`g_p\in\mathrm{GL}_{I_p}(R)`$. Assume $`g_{(z,0,m)}=1`$ for every $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`g_{(\mathrm{true},0,0)}=\mathrm{diag}_{e_0}(g_{(\mathrm{false},0,0)},1)`$.

For every $`r\in G_\infty(E,\epsilon^{0}_{\mathrm{true},0,0})`$, with $`\epsilon^{0}_{\mathrm{true},0,0}`$ the [signs](../definitions/grh_grid_signs.md) at $`(\mathrm{true},0,0)`$, every $`\Xi\in\mathcal F_{\mathrm{false}}(0,m)`$, every $`\phi\in\mathcal F_{\mathrm{true}}(0,m)`$, and every $`S\in\mathcal S_\vartheta`$, the following identity holds. Here $`\mathcal F_z(a,b)`$ is the complex [space of forms](../definitions/grh_grid_form.md) on the offset-zero grid space at $`(z,a,b)`$ of type $`e^-_z(a,b)`$, the [archimedean kernel](../definitions/grh_grid_kernel.md) at that node, and $`\mathcal S_\vartheta`$ is the set of [edge tuples](../definitions/grh_edge_tuple.md). The tuple $`S`$ assigns to each ordered pair $`(p,q)`$ of nodes a matrix over $`R`$ with rows indexed by $`I_q`$ and columns by $`I_p`$. Write $`(g\cdot S)_{p,q}=g_q^{-1}S_{p,q}g_p`$. Let $`\Theta^{S}_{z,0,0}`$ be the [composite of leg descents](../definitions/grh_leg_descents.md) from $`(z,0,m)`$ down to $`(z,0,0)`$ using the matrix of $`S`$ on each successive edge. Let $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{0,r}`$ denote the [diagonal period pairing](../definitions/grh_diagonal_period_form.md) for $`\vartheta`$ at stage $`0\le m`$, the complex bilinear period over the unitary quotient at $`(\mathrm{false},0,0)`$.

```math
\bigl\langle\Theta^{g\cdot S}_{\mathrm{false},0,0}\Xi,\Theta^{g\cdot S}_{\mathrm{true},0,0}\phi\bigr\rangle^{\mathrm{diag}}_{0,r}
=\chi_{\mathsf E_0}(g)\,\bigl\langle\Theta^{S}_{\mathrm{false},0,0}\Xi,\Theta^{S}_{\mathrm{true},0,0}\phi\bigr\rangle^{\mathrm{diag}}_{0,r}.
```

The set $`\mathsf E_0`$ of stage-$`0`$ [path edges](../definitions/grh_data_path.md) consists of the ordered edges $`((z,0,i),(z,0,i+1))`$ for both Boolean values of $`z`$ and $`0\le i< m`$. For any finite edge set $`A`$, the [edge character product](../definitions/grh_edge_char_prod.md) is

```math
\chi_A(g)=\prod_{(p,q)\in A}\chi_{p,q}\bigl(\det(g_q)\det(g_p)^{-1}\bigr),
```

where $`\chi_{p,q}`$ is the [edge character](../definitions/grh_edge_char.md) of $`(p,q)`$ for $`\vartheta`$, restricted to $`R^\times`$.

## Proof

Write $`\mathrm{red}_{\mathfrak m}`$ for the entrywise reduction homomorphism on the integral finite adelic unitary subgroup $`K_f`$ for each index set. Take $`u=\widetilde{g_{(\mathrm{false},0,0)}}`$, the [chosen lift](../definitions/grh_lift_mod.md) in $`K_f`$ on $`I_{(\mathrm{false},0,0)}`$. [The reduction of the chosen lift](grh_reduction_k0_lift_mod.md) gives $`\mathrm{red}_{\mathfrak m}(u)=g_{(\mathrm{false},0,0)}`$. Form the finite adelic unitary block extension $`v=\mathrm{diag}_{e_0}(u,1)`$. Apply the compatibility of block extensions with ring maps to the reduction modulo $`\mathfrak m`$ of integral adeles and the two integral blocks $`u`$ and $`1`$. It puts $`v`$ in $`K_f`$ on $`I_{(\mathrm{true},0,0)}`$ and gives $`\mathrm{red}_{\mathfrak m}(v)=\mathrm{diag}_{e_0}(\mathrm{red}_{\mathfrak m}(u),1)`$, since reduction sends the one-dimensional identity to the identity. The hypothesis at $`(\mathrm{true},0,0)`$ therefore gives $`\mathrm{red}_{\mathfrak m}(v)=g_{(\mathrm{true},0,0)}`$.

For each $`z`$, put $`A_z=\mathsf E_{z,0,0}`$, the set of [leg edges](../definitions/grh_leg_edges.md) of grid $`z`$ from $`0`$ to $`m`$, and $`c_z=\chi_{A_z}(g)`$. Let $`T_z(k)=\rho_{V_z(0,0),e^-_z(0,0)}(k)`$ be [finite-adelic right translation](../definitions/grh_form_rep.md) on $`\mathcal F_z(0,0)`$ by the adelic element $`(1,k)`$. Apply [the equivariance of leg descents under the tuple action](grh_form_rep_leg_descents_tuple_action.md) with $`b=0`$, first with $`z=\mathrm{false}`$, $`F=\Xi`$, and $`k=u`$, and then with $`z=\mathrm{true}`$, $`F=\phi`$, and $`k=v`$. The hypothesis at $`(z,0,m)`$ is the required identity at the top of both legs. The two reduction equalities give the required lift conditions at $`(z,0,0)`$. The additional endpoint condition $`b=m\Rightarrow k=1`$ is vacuous here because $`m=2\varrho+2`$ [↗](grh_m_eq_two_mul_varrho_add_two.md) with $`\varrho\in\mathbb N`$. Thus

```math
\begin{aligned}
T_{\mathrm{false}}(u)\Theta^{g\cdot S}_{\mathrm{false},0,0}\Xi
  &=c_{\mathrm{false}}\Theta^{S}_{\mathrm{false},0,0}\Xi,\\
T_{\mathrm{true}}(v)\Theta^{g\cdot S}_{\mathrm{true},0,0}\phi
  &=c_{\mathrm{true}}\Theta^{S}_{\mathrm{true},0,0}\phi.
\end{aligned}
```

By [the invariance of the diagonal period under block translations](grh_diagonal_period_form_form_rep.md) at $`j=0`$, applying these two translations to the respective inputs leaves $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{0,r}`$ unchanged, because the second translation is exactly the block extension of the first along $`e_0`$. Substituting the two descent identities and using complex bilinearity gives

```math
\bigl\langle\Theta^{g\cdot S}_{\mathrm{false},0,0}\Xi,\Theta^{g\cdot S}_{\mathrm{true},0,0}\phi\bigr\rangle^{\mathrm{diag}}_{0,r}
=c_{\mathrm{false}}c_{\mathrm{true}}\,\bigl\langle\Theta^{S}_{\mathrm{false},0,0}\Xi,\Theta^{S}_{\mathrm{true},0,0}\phi\bigr\rangle^{\mathrm{diag}}_{0,r}.
```

In the [grid path](../definitions/grh_grid_path.md) $`\mathsf E_{z,a,b}`$ at $`a=b=0`$, the row-edge set is empty because it is indexed by the empty range of $`i`$ with $`0\le i<0`$. Thus $`\mathsf E_0=A_{\mathrm{false}}\cup A_{\mathrm{true}}`$. These finite sets are disjoint because their source nodes have distinct Boolean coordinates. Splitting the character product over this disjoint union identifies $`c_{\mathrm{false}}c_{\mathrm{true}}`$ with $`\chi_{\mathsf E_0}(g)`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L97-L106)

```lean
/-- Let g be 1 at both nodes (0, m), and its value at (0, 0) in Z be that in V extended by 1.
Moving S by g multiplies the period over U(Y₀) of the descents of Ξ, φ by `Data.edgeCharProd`
over their edges. -/
lemma diagonalPeriodForm_tupleAction (h : ∀ z, g (z, 0, D.m) = 1) (k : g (true, 0, 0) =
  blockInlGL (D.gridDiagEquiv 0) (g (_, 0, 0))) r Ξ φ S : diagonalPeriodForm ϑ zero_le r
  (legDescents (tupleAction g S) _ 0 Ξ) (legDescents (tupleAction g S) _ 0 φ) = edgeCharProd g
  (D.path 0) * diagonalPeriodForm ϑ zero_le r (legDescents S _ 0 Ξ) (legDescents S _ 0 φ) := by
  have ⟨w, W⟩ :=
    map_block_eq_blockGL (gridModulus ϑ).reduction (D.gridDiagEquiv 0) (liftMod (g (_, 0, 0))) 1
  erw [← diagonalPeriodForm_formRep,
    formRep_legDescents_tupleAction h S Ξ _ (reductionK₀_liftMod _).symm,
    formRep_legDescents_tupleAction h S φ ⟨_, w⟩ (by erw [k, W, reductionK₀_liftMod]; simp)]
  simp [edgeCharProd, legEdges, gridPath, prod_union, disjoint_left, field]
```
