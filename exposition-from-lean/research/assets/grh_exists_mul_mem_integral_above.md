---
type: lemma
title: "Weak approximation for simultaneous integrality above a prime"
status: draft
source:
  kind: note
depends_on: [lib_weak_approximation_rational_group, grh_mem_kf_iff]
uses_definitions: [grh_std_space_2, grh_local_level, grh_emb_fin]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_mul_mem_integralAbove"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "21-25"
  statement_hash: "0d75417dbc83"
  proof_hash: "59fa6ace7cc4"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, let $`n`$ be a finite matrix index set, and let $`p`$ be a rational prime. Write $`G_f=\{h\in\mathrm{GL}_n(\mathbb A_{E,f}):h^*h=I_n\}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles and $`*`$ is conjugate transpose for the CM involution. Fix $`g,d\in G_f`$. Let $`V=(J,x)`$ consist of $`J\in M_n(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*J_{\mathbb A_E}x=I_n`$, where $`J_{\mathbb A_E}`$ is obtained via the adelic embedding defined by the chosen complex embeddings at infinity. The default is the [standard space](../definitions/grh_std_space_2.md) $`V=I_n=(I_n,I_n)`$.

Define $`U(J)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^*J\gamma=J\}`$ and let $`\iota_f(\gamma)=(x^{-1}\gamma x)_f`$ be the [finite component](../definitions/grh_emb_fin.md) of $`x^{-1}\gamma x`$, with $`\gamma`$ embedded adelically. There exists $`\gamma\in U(J)(E)`$ such that, at every finite place $`w`$ above $`p`$, both $`\iota_f(\gamma)g`$ and $`d(\iota_f(\gamma)g)d^{-1}`$ have components in $`\mathrm{GL}_n(\mathcal O_w)`$, that is, both lie in the level subgroup $`K_p`$ integral above $`p`$. Here $`\mathcal O_w`$ is the ring of integers in the completion $`E_w`$, so the condition requires integral entries for both the local matrix and its inverse.

## Proof

Let $`F`$ be the maximal real subfield of $`E`$, and let $`S_p`$ be the finite set of finite places of $`E`$ above $`p`$. For an adelic matrix $`h`$, write $`h_p=(h_w)_{w\in S_p}`$ for its components above $`p`$. The cited result is stated for a rational group over $`F`$ and the places of $`F`$; we transfer it to the places of $`E`$ above $`p`$ and then pass from density to the required $`\gamma`$.

**The group.** Comparing components of $`x^*J_{\mathbb A_E}x=I_n`$ at a finite place shows that $`J`$ is invertible, and $`J^*=J`$ because $`J_{\mathbb A_E}=(xx^*)^{-1}`$ is Hermitian and the adelic embedding is injective. So $`J`$ is a nondegenerate Hermitian form on $`E^n`$ relative to $`E/F`$. Let $`H=U(J)`$ be its unitary group, a connected linear algebraic group over $`F`$ with $`H(F)=U(J)(E)`$. For a place $`v`$ of $`F`$, $`E\otimes_FF_v=\prod_{w\mid v}E_w`$, and $`H(F_v)`$ is the group of $`(h_w)_{w\mid v}`$ with $`h^*Jh=J`$, where $`*`$ is induced by the conjugation of $`E`$. The places of $`E`$ above $`p`$ are exactly the places above the finitely many places $`v`$ of $`F`$ above $`p`$. Hence, by [weak approximation for unitary groups](../library/platonov_algebraic_groups/assets/lib_weak_approximation_rational_group.md), the image of $`U(J)(E)`$ is dense in
```math
H_p=\prod_{v\mid p}H(F_v)=\Bigl\{(h_w)_{w\in S_p}\in\prod_{w\in S_p}\mathrm{GL}_n(E_w):h^*Jh=J\Bigr\}.
```

**Change of frame.** Let $`G_p=\{(h_w)_{w\in S_p}:h^*h=I_n\}`$, the group of components above $`p`$ of elements of $`G_f`$. Since $`x_p^*Jx_p=I_n`$, the map $`h\mapsto x_p^{-1}hx_p`$ is a homeomorphism from $`H_p`$ onto $`G_p`$. Thus the elements $`\iota_f(\gamma)_p=x_p^{-1}\gamma x_p`$, for $`\gamma\in U(J)(E)`$, are dense in $`G_p`$.

**Choice of $`\gamma`$.** Membership in $`K_p`$ depends only on the components above $`p`$. The set
```math
O=\Bigl\{h\in G_p:\ hg_p\in\prod_{w\in S_p}\mathrm{GL}_n(\mathcal O_w),\ d_phg_pd_p^{-1}\in\prod_{w\in S_p}\mathrm{GL}_n(\mathcal O_w)\Bigr\}
```
is open, since each $`\mathrm{GL}_n(\mathcal O_w)`$ is open in $`\mathrm{GL}_n(E_w)`$, $`S_p`$ is finite, and multiplication and conjugation are continuous. It contains $`g_p^{-1}`$. By density there is $`\gamma\in U(J)(E)`$ with $`\iota_f(\gamma)_p\in O`$, which says that $`\iota_f(\gamma)g`$ and $`d(\iota_f(\gamma)g)d^{-1}`$ lie in $`K_p`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L21-L25)

```lean
variable (p) in /-- Weak approximation above `p`. -/

lemma exists_mul_mem_integralAbove (V := stdSpace E n) : ∃ γ, V.embFin γ * g ∈ integralAbove n p ∧
  d * (V.embFin γ * g) *
  d⁻¹ ∈ integralAbove n p := ((V.weak_approximation (finite_natCast_mem p)).exists_mem_open
  ((isOpen_Kf.inter (isOpen_Kf.preimage_of_continuous (f := (d * · * d⁻¹)))).preimage_of_continuous
  (f := (·.2 * g))) ⟨g⁻¹, by simp⟩).rec (by simp [localLevel, mem_Kf_iff, embFin, Γ]; grind)
```
