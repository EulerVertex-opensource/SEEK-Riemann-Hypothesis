---
type: definition
title: "Representation on a congruence-level character space"
status: draft
depends_on: [grh_lift_residue, lib_unitary_group_hermitian_adelic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "levelRep"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "205-210"
  statement_hash: "74dd4d52f7c9"
  proof_hash: "fff71833b553"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite matrix index set, and let $`A`$ be a commutative ring and $`W`$ an $`A`$-module. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Set $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=1\}`$, where $`g^*`$ is the conjugate transpose for the CM involution, and let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Let $`\pi\colon G_f\to\mathrm{End}_A(W)`$ be a representation, with multiplication of endomorphisms given by composition.

Let $`\iota`$ be a finite index set and let $`\mathbf w=(w_i)_{i\in\iota}`$ be an injective family of finite places of $`E`$ such that $`\overline{w_i}\ne w_j`$ for all $`i,j\in\iota`$. Write $`k_{w_i}`$ for the residue field of the completion at $`w_i`$. Put $`P=\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i})`$ and let $`r\colon K_0\to P`$ be componentwise reduction at the places $`w_i`$. Let $`H\le P`$ and let $`\chi\colon H\to A`$ be a monoid homomorphism into the multiplicative monoid of $`A`$. Set $`K=r^{-1}(H)\le G_f`$, and write $`r_H\colon K\to H`$ for the reduction with codomain restricted to $`H`$. The representation space is the level space, the $`A`$-submodule

```math
W^{K,\chi}=\{v\in W\mid \forall g\in K,\ \pi(g)v=\chi(r_H(g))\,v\}.
```

Let $`S`$ be a group and let $`\phi\colon S\to P`$ be a monoid homomorphism. Assume that for every $`s\in S`$ and every $`x\in H`$, the element $`\phi(s)^{-1}x\phi(s)`$ belongs to $`H`$ and, regarded as an element of $`H`$, satisfies $`\chi(\phi(s)^{-1}x\phi(s))=\chi(x)`$.

For $`a\in P`$, let $`\widetilde a_{\mathbf w}\in K_0`$ be the [chosen lift](grh_lift_residue.md) of $`a`$, the chosen element of $`K_0`$ reducing to $`a`$, with component equal to the identity at every finite place outside $`\{w_i,\overline{w_i}\mid i\in\iota\}`$. We write $`\rho^{\mathrm{lev}}_\phi\colon S\to\mathrm{End}_A(W^{K,\chi})`$ for the representation on the level space whose underlying map is

```math
\rho^{\mathrm{lev}}_\phi(s)=\left.\pi\bigl(\widetilde{\phi(s)}_{\mathbf w}\bigr)\right|_{W^{K,\chi}}\colon W^{K,\chi}\to W^{K,\chi}.
```

The restriction is well defined because for $`g\in K`$, the conjugate $`\widetilde{\phi(s)}_{\mathbf w}^{\,-1}g\,\widetilde{\phi(s)}_{\mathbf w}`$ belongs to $`K`$ and has the same value under $`\chi\circ r_H`$ as $`g`$. Applying the defining relation of $`W^{K,\chi}`$ to this conjugate and using $`A`$-linearity of $`\pi(\widetilde{\phi(s)}_{\mathbf w})`$ gives the defining relation for $`\rho^{\mathrm{lev}}_\phi(s)v`$. The identity law $`\rho^{\mathrm{lev}}_\phi(1_S)=\mathrm{id}_{W^{K,\chi}}`$ holds because [a residue lift has the same action as any element with the same reduction](../assets/grh_apply_lift_residue_eq.md), applied with the identity of $`K_0`$ as the representative of $`\phi(1_S)`$. The multiplication law is $`\rho^{\mathrm{lev}}_\phi(st)=\rho^{\mathrm{lev}}_\phi(s)\circ\rho^{\mathrm{lev}}_\phi(t)`$ for all $`s,t\in S`$. The same result gives equality of the actions on $`W^{K,\chi}`$ of $`\widetilde{\phi(st)}_{\mathbf w}`$ and $`\widetilde{\phi(s)}_{\mathbf w}\widetilde{\phi(t)}_{\mathbf w}`$, since the latter reduces to $`\phi(s)\phi(t)=\phi(st)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L205-L210)

```lean
/-- For φ : S → ∏ GL_n(k_{w_i}) normalising H and fixing χ, the representation s ↦ π(`liftResidue`
φ(s)) of S on vectors of level `levelOf` w H and character χ. -/
noncomputable def levelRep {S} [Group S] (φ : S →* _) (h : ∀ s (x : H), ∃ hx, χ ⟨(φ s)⁻¹ * x * φ s,
    hx⟩ = χ x) : Representation A S (levelSpace π _ (χ.comp (levelOf.reduction ..))) :=
  ⟨⟨fun s ↦ (π (liftResidue (φ s))).restrict fun v hv g ↦ by erw [← map_smul, ← (h ..).2,
  ← levelSpace_levelOf_apply hv ((liftResidue (φ s))⁻¹ * ⟨_,
  levelOf_le_Kf g.2⟩ * _)] <;> aesop, by ext; simp [apply_liftResidue_eq _ 1]⟩,
  by intros; ext; simpa using! apply_liftResidue_eq _ (_ * _) (by simp)⟩
```
