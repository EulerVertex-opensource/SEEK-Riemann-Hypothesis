---
type: lemma
title: "Polar decomposition in the unitary group of a diagonal sign form"
status: draft
source:
  kind: note
depends_on: [lib_polar_decomposition_linear_group]
uses_definitions: [grh_exp_u_2, grh_max_compact_u, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_polar"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "196-205"
  statement_hash: "8bb6a242c178"
  proof_hash: "6ec6c3353cfe"
---

## Statement

Let $`n`$ be a finite index type and let $`\varepsilon\colon n\to\mathbb Z^\times=\{-1,1\}`$. Set $`J=J_\varepsilon`$, the complex diagonal matrix of signs, and write $`a^*`$ for conjugate transpose. Let $`U(J)=\{a\in\mathrm{GL}_n(\mathbb C):a^*Ja=J\}`$ be the indefinite unitary group and $`K_\varepsilon=U(J)\cap U(I)`$ its maximal compact subgroup. For every $`g\in U(J)`$, there exist $`k\in K_\varepsilon`$ and $`z\in U(J)`$ such that $`z`$ is positive definite, $`g=kz`$, and $`z`$ lies in the range of the [matrix exponential](../definitions/grh_exp_u_2.md) on the real vector space $`\mathfrak u(J)=\{X\in M_n(\mathbb C):X^*J+JX=0\}`$.

## Proof

By [Global Cartan decomposition of a linear group stable under conjugate transpose](../library/knapp_lie_groups_beyond/assets/lib_polar_decomposition_linear_group.md), applied to $`G=U(J)`$, every $`g\in U(J)`$ has the form $`g=k\exp X`$ with $`k\in U(J)\cap U(n)=K_\varepsilon`$ and $`X`$ a Hermitian element of the Lie algebra of $`U(J)`$. We check the hypotheses and identify the Lie algebra.

The equations $`a^*Ja=J`$ are real polynomial equations in the real and imaginary parts of the entries of $`a`$, so $`U(J)`$ is a closed subgroup of $`\mathrm{GL}_n(\mathbb C)`$ of the required kind. Since $`J^2=I`$, the equation $`a^*Ja=J`$ gives $`a^{-1}=Ja^*J`$, hence $`aJa^*=J`$, which says $`a^*\in U(J)`$. So $`U(J)`$ is stable under conjugate transpose. If $`X^*J+JX=0`$, then $`X^*=-JXJ`$ and $`\exp(sX)^*J\exp(sX)=J\exp(-sX)J\,J\exp(sX)=J`$ for all real $`s`$. Conversely, differentiating this identity at $`s=0`$ gives $`X^*J+JX=0`$. Hence the Lie algebra of $`U(J)`$ is $`\mathfrak u(J)`$.

Put $`z=\exp X`$. It is positive definite because $`X`$ is Hermitian, it lies in $`U(J)`$ because $`z=k^{-1}g`$, it lies in the range of the [matrix exponential](../definitions/grh_exp_u_2.md) on $`\mathfrak u(J)`$, and $`g=kz`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L196-L205)

```lean
/-- Polar decomposition: every g in U(diag ε) is kz with k in K = U(diag ε)∩U(n) and z in U(diag
ε) positive definite and the exponential of an element of the Lie algebra. -/
lemma exists_polar : ∃ᵉ (k : maxCompactU ε) (z), z.1.1.PosDef ∧ g = k * z ∧ z ∈ Set.range expU := by
  have e := CFC.exp_log (gᴴ * g.1.1) ⟨star_mul_self_nonneg _, by simp⟩
  have h := congr(signMatrix ε * CFC.log ((signMatrix ε)⁻¹ * $e⁻¹ * signMatrix ε))
  let z : USign ε := expU ((⅟2 : ℝ) • ⟨CFC.log (gᴴ * g.1.1), by
    rw [← Matrix.exp_neg, ← Matrix.exp_conj', CFC.log_exp _ _] at h <;> simp_all [unitaryLie,
      inv_eq_left_inv mul_self, star, IsSelfAdjoint, ← conjTranspose_nonsing_inv, isHermitian.eq,
      inv_mat] <;> grind [signMatrix_mul_self, add_neg_cancel, =_ star_eq_conjTranspose]⟩)
  have p := (z.1.isStrictlyPositive_of_le (by cfc_tac)).posDef
  exact ⟨⟨g * z⁻¹, mem_U.2 (by simp [p.inv.1.eq, show g.1.1ᴴ = z * z * g⁻¹ by
    simp [z, e, ← Matrix.exp_add_of_commute, -invOf_eq_inv]])⟩, z, by aesop⟩
```
