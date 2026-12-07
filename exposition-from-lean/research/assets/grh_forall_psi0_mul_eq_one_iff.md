---
type: lemma
title: "Self-duality of the integral finite adeles under the Weil character"
status: draft
source:
  kind: note
depends_on: [lib_local_character_annihilator_inverse_different, lib_finite_adele_character_annihilator_inverse_different]
uses_definitions: [lib_standard_additive_character_adeles, grh_std_lattice_psi0, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "stdLattice.forall_psi₀_mul_eq_one_iff"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "43-47"
  statement_hash: "7f07f5097b91"
  proof_hash: "5af1ad22ac28"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Let $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the elements from the Weil datum. Write $`\psi_0(x)=\psi_{E,f}(j\alpha\overline\alpha\,x)`$, viewed in $`\mathbb C`$, for the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md), where $`\psi_{E,f}`$ is the [standard circle-valued additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) of $`\mathbb A_{E,f}`$, $`j`$ is embedded diagonally, and the bar denotes the CM involution on the finite adeles. For every $`z\in\mathbb A_{E,f}`$,

```math
\bigl(\forall u\in\widehat{\mathcal O}_E,\ \psi_0(zu)=1\bigr)
\quad\Longleftrightarrow\quad
z\in\widehat{\mathcal O}_E.
```

## Proof

The cited [local annihilator result](../library/tate_fourier_analysis/assets/lib_local_character_annihilator_inverse_different.md) says that the annihilator of $`\mathcal O_v`$ under the standard local character is the local inverse different $`\mathfrak D_v^{-1}`$. Its finite-adelic form, for the untwisted character $`\psi_{E,f}`$, is [the annihilator](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md) of $`\widehat{\mathcal O}_E`$ under $`\psi_{E,f}`$. The present character is twisted by $`t_0=\iota(j)\alpha\overline\alpha`$, and the Weil datum chooses $`\alpha`$ so that $`t_0`$ generates $`\mathfrak D_v^{-1}`$ at every finite place; this is why the annihilator becomes $`\widehat{\mathcal O}_E`$ itself.

Fix $`z\in\mathbb A_{E,f}`$. Since $`\psi_0(zu)=\psi_{E,f}(u\,t_0z)`$, the cited finite-adelic form applied to $`t_0z`$ shows that the left-hand side holds if and only if $`\iota(d)\,t_0z\in\widehat{\mathcal O}_E`$ for every $`d`$ in the different $`\mathfrak D_{E/\mathbb Q}`$. Apply the idelic generator of a nonzero ideal to $`I=\mathfrak D_{E/\mathbb Q}`$: there is a finite idele $`t`$ with $`v_w(t_w)=\exp(-m_w)`$ at every finite place $`w`$, where $`m_w`$ is the multiplicity of $`\mathfrak p_w`$ in the different, such that, for every $`y\in\mathbb A_{E,f}`$, the condition $`\iota(d)y\in\widehat{\mathcal O}_E`$ for all $`d\in\mathfrak D_{E/\mathbb Q}`$ is equivalent to $`ty\in\widehat{\mathcal O}_E`$. So the left-hand side holds if and only if $`tt_0z\in\widehat{\mathcal O}_E`$. By the self-duality condition of the [Weil datum](../definitions/grh_weil_data.md), $`v_w((t_0)_w)=\exp(m_w)`$, hence $`v_w((tt_0)_w)=1`$ at every finite place, so $`tt_0`$ is a unit of $`\widehat{\mathcal O}_E`$. Therefore $`tt_0z\in\widehat{\mathcal O}_E`$ if and only if $`z\in\widehat{\mathcal O}_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L43-L47)

```lean
/-- Self-duality of Ô: a finite adele z satisfies ψ₀(zu) = 1 for all u in Ô if and only if z
lies in Ô, where ψ₀ = ψ_f(ȷαᾱ·). -/
lemma forall_psi₀_mul_eq_one_iff z : (∀ u ∈ Ô E, psi₀ E (z * u) = 1) ↔
  z ∈ Ô E := by simpa [psi₀_apply, ← mul_rotate' _ _ z, coe_eq_one, forall_ψf_mul_eq_one] using
  ((exists_reduction_and_idele_generator differentIdeal_ne_bot).elim fun _ ⟨_, _, t,
  _, h, H⟩ ↦ (H _).trans (by simp [mem_Ô, h, -WithZero.inv_exp, WithZero.exp_neg,
    by simpa using ‹WeilData E›.self_dual]))
```
