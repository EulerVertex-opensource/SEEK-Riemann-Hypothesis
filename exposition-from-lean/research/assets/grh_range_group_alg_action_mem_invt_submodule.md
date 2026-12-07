---
type: lemma
title: "Invariance of the image of a group-algebra operator on algebraic forms"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_form_action, grh_aux_pair_2, grh_form_v, grh_chosen_gl, grh_group_alg_action]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.range_groupAlgAction_mem_invtSubmodule"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "72-74"
  statement_hash: "564a6559de91"
  proof_hash: "a216e807e0bb"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index sets and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`\mathcal F_V`$ for the complex vector space of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) on the standard definite space $`I_n`$ with the weight, level, and character attached to $`O`$. Let $`j`$ be the inclusion of $`\mathcal F_V`$ into the ambient space of algebraic forms. Let $`G=\mathcal G^{\mathrm{ch}}_{\mathsf P,r}`$ be the [product of general linear groups at the chosen places](../definitions/grh_chosen_gl.md) of the level places $`\mathsf P`$ of $`O`$, that is, the product of $`\mathrm{GL}_r(k_{w^{\mathrm{ch}}_i})`$ over the chosen indices $`i`$ of $`O`$, where $`w^{\mathrm{ch}}_i`$ is the associated finite place and $`k_{w^{\mathrm{ch}}_i}`$ its residue field. Write $`\rho=\rho_O`$ for the [determinant-twisted right translation](../definitions/grh_form_action.md) of $`G`$ on $`\mathcal F_V`$, and $`\widetilde\rho`$ for its extension to $`\mathbb C[G]`$. For any $`e_0'\in\mathbb C[G]`$ and any complex-linear endomorphism $`f`$ of $`\mathcal F_V`$, assume that for every $`g\in G`$ and every $`y\in \mathcal F_V`$,
```math
j\bigl(f(\rho(g)y)\bigr)=j\bigl(\rho(g)f(y)\bigr).
```
Then the image of $`\widetilde\rho(e_0')`$ is an $`f`$-invariant subspace of $`\mathcal F_V`$.

## Proof

The inclusion $`j`$ is injective, so the hypothesis gives $`f(\rho(g)y)=\rho(g)f(y)`$ in $`\mathcal F_V`$ for every $`g\in G`$ and $`y\in \mathcal F_V`$.

Let $`a_g`$ be the coefficient of $`g`$ in $`e_0'`$ and put $`T=\widetilde\rho(e_0')`$. The group $`G`$ is finite because the chosen index set and each residue field are finite, and each $`\mathrm{GL}_r(k_{w^{\mathrm{ch}}_i})`$ is a subset of a finite matrix space. By the definition of the [group algebra action on the auxiliary form space](../definitions/grh_group_alg_action.md) and the expansion of a group-algebra element acting through a representation of a finite group,
```math
T=\sum_{g\in G} a_g\rho(g).
```
Take $`x\in\mathrm{im}T`$ and choose $`y\in \mathcal F_V`$ with $`x=T(y)`$. By complex linearity of $`f`$ and the commutation identity for each $`g`$,
```math
\begin{aligned}
f(x)&=f\left(\sum_{g\in G}a_g\rho(g)y\right)\\
&=\sum_{g\in G}a_g f(\rho(g)y)\\
&=\sum_{g\in G}a_g\rho(g)f(y)\\
&=T(f(y)).
\end{aligned}
```
Thus $`f(x)`$ lies in $`\mathrm{im}T`$, with preimage $`f(y)`$. Since $`x`$ was arbitrary, the image is $`f`$-invariant.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L72-L74)

```lean
lemma AuxPair.range_groupAlgAction_mem_invtSubmodule {f} (h : ∀ g y, (f (O.formAction g y)).1 =
  (O.formAction g (f y)).1) : (O.groupAlgAction e₀').range ∈
  End.invtSubmodule f := fun _ ⟨k, e⟩ ↦ e ▸ ⟨f k, by simp [asAlgebraHom_eq_sum, Subtype.ext (h ..)]⟩
```
