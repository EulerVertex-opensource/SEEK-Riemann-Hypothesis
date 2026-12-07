---
type: lemma
title: "Hecke invariance of the image of the tuple projector"
status: draft
source:
  kind: note
depends_on: [grh_range_group_alg_action_mem_invt_submodule, grh_mem_spherical_at, grh_level_of_le_kf]
uses_definitions: [grh_tuple_proj, grh_hecke_poly_on_forms, grh_lift_residue, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_form_v, grh_hecke_poly_op, grh_first_block_hom, grh_supported_on, grh_form_action]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsApt.range_tupleProj_mem_invtSubmodule"
  module: "New.Selmer.AptTuples"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTuples.lean"
  lines: "73-77"
  statement_hash: "4ef7be730f2f"
  proof_hash: "62363c19d480"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`E`$ be the CM field of $`D`$ with its specified CM type. Let $`r,n`$ be finite index sets and $`O`$ an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ on $`r`$ and $`n`$. For each $`i`$ in the index set $`I_{\mathrm{ch}}`$ of chosen places of $`O`$, put $`v_i=w^{\mathrm{ch}}_i`$, the chosen place, and let $`k_{v_i}`$ be the residue field of the completion at $`v_i`$. Fix an arbitrary tuple $`c=(c_i)_i`$ with $`c_i\in k_{v_i}[T]`$. Let $`S=\mathrm{places}(O)`$ be the set of chosen and twist places. Fix a finite place $`w`$ of $`E`$ such that $`\bar w\ne w`$ and $`w\notin S\cup\bar S`$, where the bar denotes CM conjugation. Then for every $`X\in\mathbb C`$,

```math
H_{O,w}(X)\bigl(\mathrm{im} e_c^O\bigr)\subseteq\mathrm{im} e_c^O.
```

Both operators act on the complex space $`\mathcal F_V`$ of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) on the definite space $`I_n`$. Its weight data at an infinite place $`\tau`$ are $`\kappa(\tau,j)=k^+_O(\tau,j)+k^-_O(\tau,\max(|n|-j,0))`$ for $`j\in\mathbb N`$ and determinant exponent $`-\sum_{1\le j<|n|}k^-_O(\tau,j)`$, with the sum taken in $`\mathbb Z`$, where $`k^\pm_O`$ are the column multiplicities of $`O`$. The level is the preimage under reduction at $`S`$ of the subgroup that fixes the basis vectors indexed by $`u_O(r)`$ at the chosen places and preserves the span of the complementary basis vectors at the twist places, where $`u_O\colon r\hookrightarrow n`$ is the injection of $`O`$. The level character is the product over the twist places of the inverse tame characters evaluated on the determinants of the blocks indexed by $`u_O(r)`$, pulled back by reduction.

Here $`e_c^O`$ is the [endomorphism associated with the tuple of labels](../definitions/grh_tuple_proj.md) $`c`$, the action on $`\mathcal F_V`$ of the tensor product of the label idempotents attached to the $`c_i`$ in the complex group algebra of $`\prod_i\mathrm{GL}_r(k_{v_i})`$. The operator $`H_{O,w}(X)`$ is the [Hecke polynomial operator on auxiliary-pair forms](../definitions/grh_hecke_poly_on_forms.md), the restriction to $`\mathcal F_V`$ of the split Hecke polynomial $`\sum_{j=0}^{|n|}(-X)^j q_w^{\binom{j}{2}}T_{w,j}`$, where $`q_w`$ is the norm of $`w`$.

## Proof

Let $`R_{\kappa,e}`$ be the right-translation representation of the finite adelic unitary group on the ambient space of algebraic forms, where $`e`$ is the determinant exponent of $`\mathcal F_V`$. Write $`\widetilde H_w(X)=\mathcal H_{R_{\kappa,e},w}(X)`$ for the [Hecke polynomial operator at the split place](../definitions/grh_hecke_poly_op.md) $`w`$. Since [level forms are spherical outside the level places and their conjugates](grh_mem_spherical_at.md), every vector in $`\mathcal F_V`$ is spherical at $`w`$. The level lies in $`K_f`$ by [the inclusion of a level subgroup attached to finite places](grh_level_of_le_kf.md) in $`K_f`$, so the preservation of the level by split Hecke operators shows that each $`T_{w,j}`$ preserves $`\mathcal F_V`$. The polynomial sum therefore preserves $`\mathcal F_V`$ and restricts to $`H_{O,w}(X)`$.

Put $`G=\prod_i\mathrm{GL}_r(k_{v_i})`$ and fix $`s=(s_i)_i\in G`$. Let $`k_s=\widetilde{\mathrm{diag}_u(s,1)}`$ be the [chosen lift](../definitions/grh_lift_residue.md) of the [first-block embedding](../definitions/grh_first_block_hom.md) $`\mathrm{diag}_u(s,1)`$. Its reductions are the block extensions $`\mathrm{diag}(s_i,1)`$ at the chosen places, with $`s_i`$ acting on the indices in the image of $`u_O`$, and the identity at the twist places. The combined place family is finite and conjugate-apart by the data of $`O`$. The support clause of the lifting of residue matrices with prescribed support, used in the construction of the chosen lift, gives identity components for $`k_s`$ outside $`S\cup\bar S`$. In particular its component at $`w`$ is the identity.

If $`g`$ is any adelic element supported on $`\{w,\bar w\}`$, then $`g`$ belongs to the [subgroup](../definitions/grh_supported_on.md) $`G_{f,\{w\}}`$ of elements supported on $`\{w,\bar w\}`$ by the membership criterion for this subgroup, and $`k_s`$ belongs to the subgroup $`G_f^{\{w\}}`$ of elements trivial at $`w`$ by the membership criterion for that subgroup. Thus the commutation of elements with complementary local conditions gives $`gk_s=k_sg`$. Applying the representation shows that the complex-linear map $`R_{\kappa,e}(k_s)`$ commutes with $`R_{\kappa,e}(g)`$ for every such $`g`$. Apply the intertwining of the Hecke polynomial operator by semilinear maps with both representations equal to $`R_{\kappa,e}`$, the map $`L=R_{\kappa,e}(k_s)`$, and the identity scalar homomorphism. For every ambient form $`y`$ this gives

```math
R_{\kappa,e}(k_s)\widetilde H_w(X)y=\widetilde H_w(X)R_{\kappa,e}(k_s)y.
```

On $`\mathcal F_V`$, the [chosen-place action](../definitions/grh_form_action.md) $`\rho_O(s)`$ is represented in the ambient space by $`a_sR_{\kappa,e}(k_s)`$, where $`a_s=\prod_i \psi_{v_i}(\det s_i)`$ with $`\psi_{v_i}`$ the tame characters of $`O`$. Complex linearity lets $`\widetilde H_w(X)`$ pass through $`a_s`$, and the preceding equality lets it pass through $`R_{\kappa,e}(k_s)`$. Since $`H_{O,w}(X)`$ is the restriction of $`\widetilde H_w(X)`$, it commutes on $`\mathcal F_V`$ with $`\rho_O(s)`$ for every $`s\in G`$.

The group-algebra action extends this representation complex-linearly, so $`H_{O,w}(X)`$ commutes with the action of every finite linear combination of elements of $`G`$. This is the range argument in [the invariance of the image of a group-algebra operator on algebraic forms](grh_range_group_alg_action_mem_invt_submodule.md). Applying it to the tensor product defining $`e_c^O`$, we obtain $`H_{O,w}(X)e_c^O z=e_c^OH_{O,w}(X)z`$ for every $`z\in \mathcal F_V`$. Every element of $`\mathrm{im}e_c^O`$ has the form $`e_c^O z`$, and its image under $`H_{O,w}(X)`$ is therefore again in $`\mathrm{im}e_c^O`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTuples.lean#L73-L77)

```lean
lemma range_tupleProj_mem_invtSubmodule X : (tupleProj O c).range ∈ (O.heckePolyOnForms hw hS
  X).invtSubmodule := O.range_groupAlgAction_mem_invtSubmodule fun _ _ ↦ (map_smul ..).trans
  (congrArg _ (map_heckePolyOp (algFormRep _ _ _) X fun _ h ↦ by rw [← Module.End.mul_apply,
  ← (commute_supportedOn_trivialOn h (by grind [liftResidue, mem_trivialOn, mem_supportedOn])).map,
  Module.End.mul_apply]).symm)
```
