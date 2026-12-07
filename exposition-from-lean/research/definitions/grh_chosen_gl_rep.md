---
type: definition
title: "Determinant-twisted action of the chosen residue groups on the level space"
status: draft
depends_on: [grh_level_char, grh_level_rep, grh_first_block_hom, grh_aux_level_char, grh_aux_level, grh_place_at, grh_aux_pair_2, grh_chosen_gl, grh_lift_residue, grh_level_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.chosenGLRep"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "106-111"
  statement_hash: "17f343c60465"
  proof_hash: "7bf255f59f06"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Write $`u\colon r\hookrightarrow n`$ for its index embedding. Write $`I_M`$ and $`I_Q`$ for its chosen and twist index sets, with $`w_i`$ the [finite place attached to](grh_place_at.md) $`i\in I_M\sqcup I_Q`$. Let $`k_w`$ be the residue field of the ring of integers of $`E_w`$, and let $`\psi_w`$ be the tame multiplicative character supplied by $`O`$, viewed on $`k_w^\times`$ when applied to determinants. Let $`W`$ be a complex vector space and let $`\pi`$ be a complex-linear representation of the finite adelic unitary group $`G_f(E,n)=\{a\in\mathrm{GL}_n(\mathbb A_{E,f}):a^\dagger a=1\}`$ on $`W`$, where $`\dagger`$ is conjugate transpose.

Let $`K_0`$ be the stabilizer in $`G_f(E,n)`$ of the standard integral lattice, and let $`\mathrm{red}`$ denote reduction on $`K_0`$ at the indexed places. In the product of the groups $`\mathrm{GL}_n(k_{w_i})`$, let $`H=\bar K_{O,u}`$ be the [auxiliary level subgroup](grh_aux_level.md), whose chosen components fix every standard basis vector indexed by $`u(r)`$ and whose twist components preserve the span of the standard basis vectors indexed by $`n\setminus u(r)`$. The level subgroup is $`K=\mathrm{red}^{-1}(H)\subseteq K_0`$. For $`k\in K`$, write $`\bar k_i`$ for its reduction at $`w_i`$ and $`(\bar k_i)_{00}`$ for the submatrix with rows and columns selected by $`u`$. The [level character](grh_level_char.md) $`\chi=\chi_O`$, obtained from the [auxiliary level character](grh_aux_level_char.md) $`\bar\chi_O`$, and its level space $`V=W^{\chi}`$ are

```math
\chi(k)=\prod_{i\in I_Q}\psi_{w_i}\!\left(\det((\bar k_i)_{00})\right)^{-1},
\qquad
V=\{v\in W:\forall k\in K,\ \pi(k)v=\chi(k)v\}.
```

We write $`\rho_{O,\pi}`$ for the representation of $`\mathcal G^{\mathrm{ch}}_{O,r}=\prod_{i\in I_M}\mathrm{GL}_r(k_{w_i})`$, the [product of general linear groups at the chosen places](grh_chosen_gl.md), on $`V`$ defined as follows. For $`g=(g_i)_{i\in I_M}`$, form the residue family $`b(g)=\mathrm{diag}_u(g,1)`$, the [first-block homomorphism](grh_first_block_hom.md), with chosen components $`\mathrm{diag}(g_i,1)`$ relative to the coordinates $`u(r)`$ and their complement, and with identity components at the twist indices. Let $`\widetilde{b(g)}\in K_0`$ be the [chosen lift](grh_lift_residue.md) of this family. The defining action on $`v\in V`$ is

```math
\rho_{O,\pi}(g)v=\left(\prod_{i\in I_M}\psi_{w_i}(\det g_i)\right)\pi\bigl(\widetilde{b(g)}\bigr)v.
```

Empty products are $`1`$. The block family normalizes $`H`$ because its chosen components preserve the subspace fixed pointwise by the chosen components of $`H`$, and its twist components are identities. Conjugation by the block family also leaves the character on $`H`$ unchanged, since that character uses only the twist components. Thus the [representation on the level space](grh_level_rep.md) $`\rho^{\mathrm{lev}}_{b}`$ supplies the lift action on $`V`$, and [a residue lift has the same action as any element with the same reduction](../assets/grh_apply_lift_residue_eq.md), so any lift in $`K_0`$ with the same reductions may be used in the displayed formula. The representation laws are the identity law $`\rho_{O,\pi}(1)=\mathrm{id}_V`$ and the multiplication law $`\rho_{O,\pi}(gg')=\rho_{O,\pi}(g)\circ\rho_{O,\pi}(g')`$, which follow from those laws for the lift action and the multiplicativity of the determinant character.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L106-L111)

```lean
/-- The representation of ∏_{w∈M} GL_r(k_w) on the vectors of π of level `O.levelGroup` and
character `O.levelChar`: g acts by ∏ ψ_w(det g_w) times π of a lift of diag(g, 1). -/
def chosenGLRep {W} [AddCommGroup W] [Module ℂ W] (π : Representation ℂ _ W) :
  Representation ℂ (O.ChosenGL r) (levelSpace π _ O.levelChar) :=
  ⟨⟨fun g ↦ (∏ i, O.ψ _ (g i).1.det) • levelRep π _ (firstBlockHom _ O.incl) (by
  delta auxLevelChar firstBlockHom auxLevel LevelPlaces.placeAt Sum.elim
  simp [mem_pi, ↓mem_stabilizer_col_iff, inv_mul_eq_iff_eq_mul_of_invertible]
  simp_all [← Matrix.mul_assoc]) g, by simp⟩, by simp [← smul_mul_smul]⟩
```
