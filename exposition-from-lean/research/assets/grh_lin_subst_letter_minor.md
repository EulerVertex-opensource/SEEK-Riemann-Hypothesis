---
type: lemma
title: "Linear substitution on a letter minor of one sign"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_pair_hom_inf, grh_principal_minor, grh_cm_type_2, grh_g_inf_2, grh_letter_minor]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "linSubst_letterMinor"
  module: "Lib.Weil.Fock.ReproducingFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/ReproducingFormula.lean"
  lines: "27-34"
---

## Statement

Let $`E`$ be a [CM field equipped with a choice of complex embedding above each infinite place](../definitions/grh_cm_type_2.md). Let $`n, n', p`$ be finite index sets, let $`s : n \to \mathbb{Z}^\times`$ and $`s' : n' \to \mathbb{Z}^\times`$ be sign tuples, and let $`\kappa \in \mathbb{Z}^\times`$ be a sign. Let $`i : p \to n'`$ satisfy $`s'(i(a)) = \kappa`$ for all $`a \in p`$, allowing repeated rows. Let $`c : p \to n`$ be an injection whose range is exactly $`\{k \in n \mid s(k) = \kappa\}`$.

The substitution $`\mathrm{linSubst}(A)`$ sends $`X_b`$ to $`\sum_t A_{tb}X_t`$. For the decomposition of the variable indices $`(\tau,a,k)`$ by the product sign $`s'(a)s(k)`$, $`\mathrm{complexLinearPart}`$ keeps the positive diagonal block, conjugates the negative diagonal block entrywise, and sets both off-diagonal blocks to zero.

For every $`u \in`$ $`G_\infty(E, s)`$ [↗](../definitions/grh_g_inf_2.md) and every infinite place $`\tau`$, linear substitution by the complex-linear part of $`\mathrm{pairHomInf}(u^{-1}, 1)`$ [↗](../definitions/grh_pair_hom_inf.md) acts on the [letter minor](../definitions/grh_letter_minor.md) $`\mathrm{letterMinor}(\tau, i, c)`$ by multiplication by the [principal minor](../definitions/grh_principal_minor.md) of $`u_\tau`$ on $`\{k \mid s(k) = \kappa\}`$. Thus

```math
\mathrm{linSubst}\bigl(\mathrm{complexLinearPart}(\mathrm{pairHomInf}(u^{-1}, 1))\bigr)\bigl(\mathrm{letterMinor}(\tau, i, c)\bigr) = \mathrm{principalMinor}(u_\tau, s = \kappa) \cdot \mathrm{letterMinor}(\tau, i, c).
```

## Proof

Since linear substitution is an algebra homomorphism, it commutes with taking the determinant of the $`p \times p`$ matrix of indeterminates defining $`\mathrm{letterMinor}(\tau, i, c)`$. Under the bijection $`c : p \xrightarrow{\sim} \{k \in n \mid s(k) = \kappa\}`$, the principal minor $`\mathrm{principalMinor}(u_\tau, s = \kappa)`$ is the determinant of the $`p \times p`$ matrix $`(u_{\tau, c(a), c(b)})_{a,b \in p}`$. Because $`s'(i(a)) = \kappa`$ and $`s(c(b)) = \kappa`$, every indeterminate in the minor has positive product sign $`+1`$, so the complex-linear part of $`\mathrm{pairHomInf}(u^{-1}, 1)`$ multiplies the transposed matrix of indeterminates on the left by $`(u_{\tau, c(a), c(b)})`$ (using $`(u_\tau^{-1})^* J_s = J_s u_\tau`$ on the $`\kappa`$-block, where $`J_s = \mathrm{diag}(s)`$ and $`^*`$ denotes conjugate transpose). Taking determinants yields the stated scalar multiple.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/ReproducingFormula.lean#L27-L34)

```lean
lemma linSubst_letterMinor {i} {c : p → n} {κ} (hi : ∀ a, s' (i a) = κ) (hc : c.Injective) (h : ∀ k,
  s k = κ ↔ k ∈ range c) (u : GInf E s) τ : linSubst (complexLinearPart (pairHomInf (s' :=
  s') (u⁻¹, 1))) (letterMinor τ i c) = principalMinor (u τ) (s · = κ) • letterMinor τ i c := by
  rw [letterMinor, ← det_transpose, AlgHom.map_det, ← C_mul', principalMinor, ← det_reindex_self
    (.trans (.subtypeEquivRight h) (.symm (.ofInjective c hc))), C.map_det, ← det_mul]
  congr with; simp [complexLinearPart, linSubst, posProj, blockDiagonal_apply, (h _).2,
    @Matrix.mul_apply p, sum_prod_type, mul_eq_one_iff_eq_inv']
  rw [sum_of_injective c] <;> aesop
```
