---
type: definition
title: "Determinant-twisted right translation on algebraic forms"
status: draft
depends_on: [grh_form_v, grh_chosen_gl_rep, lib_unitary_group_hermitian_adelic, grh_aux_pair_2, grh_weyl_index, grh_emb_fin, grh_weight_rep, grh_conj_weyl_rep, grh_lift_residue]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.formAction"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "115-115"
  statement_hash: "1736a64c4572"
  proof_hash: "530ca79248de"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Write $`M`$ and $`Q`$ for its chosen and twist index sets, $`w_i`$ for the finite place at index $`i`$, and $`k_w`$ for the residue field of $`E_w`$. Write $`u_O\colon r\hookrightarrow n`$ for the injection of $`O`$, and let $`\psi_w\colon k_w^\times\to\mathbb C^\times`$ be the restriction of the tame residue character supplied by $`O`$.

The acting group is $`D=\mathcal G^{\mathrm{ch}}_{O,r}=\prod_{i\in M}\mathrm{GL}_r(k_{w_i})`$, where the matrices are indexed by $`r`$. The space $`\mathcal F_V`$ of [algebraic forms at auxiliary level](grh_form_v.md) consists of algebraic forms on the standard definite Hermitian space $`V=I_n`$. In the following weight formulas, $`k^+_O`$ and $`k^-_O`$ denote the column multiplicities of $`O`$. For each infinite place $`\tau`$ and each $`j\in\mathbb N`$, set
```math
\kappa_O(\tau,j)=k^+_O(\tau,j)+k^-_O(\tau,\max(|n|-j,0)),\qquad e_O(\tau)=-\sum_{1\le j<|n|}k^-_O(\tau,j),
```
where the sum in $`e_O`$ is taken in $`\mathbb Z`$.

Let $`G_f`$ be the finite adelic unitary group of $`I_n`$. The forms are functions $`F`$ on $`G_f`$ with values in the complex coordinate space indexed by $`I_{n,\kappa_O}`$, the [set of families of chosen standard fillings](grh_weyl_index.md). They have open right stabilizer and satisfy $`F(\gamma_f x)=\rho^{I_n}_{\kappa_O,e_O}(\gamma)F(x)`$ for $`\gamma\in U(I_n)(E)`$ and $`x\in G_f`$, where $`\gamma_f`$ is the [finite adelic component](grh_emb_fin.md) of $`\gamma`$ and $`\rho^{I_n}_{\kappa_O,e_O}`$ is the [weight representation](grh_weight_rep.md) on the standard space, obtained from the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa_O,e_O}`$ through the infinite components.

The level condition uses the subgroup $`H`$ of the product of the residue general linear groups at the indices in $`M\sqcup Q`$. At each index in $`M`$, the component of $`H`$ fixes every basis vector indexed by $`u_O(r)`$. At each index in $`Q`$, it preserves the span of the complementary basis vectors. Let $`K_O`$ be the inverse image of $`H`$ under reduction from the [standard integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_f`$. For $`h\in H`$ let $`h_{i,00}`$ be the block of $`h_i`$ with rows and columns selected by $`u_O`$. The remaining condition on the forms is
```math
F(xk)=\bar\chi_O(\overline{k})F(x)\quad(x\in G_f,\ k\in K_O),\qquad
\bar\chi_O(h)=\prod_{i\in Q}\psi_{w_i}(\det h_{i,00})^{-1},
```
where $`\overline{k}`$ is the tuple of residue reductions of $`k`$.

For $`s=(s_i)_{i\in M}\in D`$, let $`b(s)`$ be the residue tuple that is $`\mathrm{diag}(s_i,I)`$ at each index $`i\in M`$, using $`s_i`$ on the coordinates indexed by $`u_O(r)`$ and the identity on the complement. At each index in $`Q`$ the tuple is the identity. Writing $`\mathbf w=(w_i)_{i\in M\sqcup Q}`$, let $`\widetilde s=\widetilde{b(s)}_{\mathbf w}`$ be the [chosen lift](grh_lift_residue.md) of $`b(s)`$ in $`K_f`$. We write $`\rho_O`$ for the determinant-twisted right translation, the monoid homomorphism from $`D`$ to the complex-linear endomorphisms of $`\mathcal F_V`$ under composition given by
```math
\bigl(\rho_O(s)F\bigr)(x)
=\left(\prod_{i\in M}\psi_{w_i}(\det s_i)\right)F(x\widetilde s)
\quad(F\in\mathcal F_V,\ x\in G_f).
```
It is the [determinant-twisted action of the chosen residue groups on the level space](grh_chosen_gl_rep.md) $`\rho_{O,\pi}`$ for $`\pi`$ the right translation. It sends the identity to the identity endomorphism and multiplication to composition. Empty products are $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L115-L115)

```lean
/-- The representation of ∏_M GL_r(k_w) on the forms on V in which s acts by ∏ψ_w(det s_w) times
translation by diag(s,1). -/
def formAction : Representation ℂ (O.ChosenGL r) O.FormV := chosenGLRep ..
```
