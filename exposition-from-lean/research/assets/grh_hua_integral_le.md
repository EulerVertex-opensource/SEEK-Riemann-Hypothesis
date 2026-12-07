---
type: lemma
title: "Hua’s bound for a determinant integral over complex rows"
status: draft
source:
  kind: note
depends_on: [lib_hua_matrix_integral]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "hua_integral_le"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "192-209"
  statement_hash: "8780ffe90c92"
  proof_hash: "057508a7321d"
---

## Statement

Let $`\iota`$ be any index set and let $`\kappa`$ be a finite index set of cardinality $`k`$. Fix a complex $`\kappa\times\kappa`$ matrix $`M`$. Let $`S`$ be a complex $`\kappa\times\kappa`$ matrix with $`\det S\ne 0`$, and let $`a\colon\iota\to\mathbb C^\kappa`$ be a family of row vectors. Assume that $`M`$ is Hermitian positive definite. Let $`c\in\mathbb R`$ satisfy $`c\ge 0`$, let $`s\subseteq\iota`$ be finite, and let $`r\in\mathbb N`$ satisfy $`r\ge k`$.

For every family $`x\colon\iota\to\mathbb C^\kappa`$, integrate over the rows $`x_i`$ with $`i\in s`$, keeping the other rows fixed. Write $`y_i=x_iS+a_i`$ and let $`y_i^*`$ denote the conjugate transpose of $`y_i`$. Then

```math
\int_{(\mathbb C^\kappa)^s}
 c\left|\det\left(M+\sum_{i\in s}y_i^*y_i\right)\right|^{-(|s|+r)}
 \prod_{i\in s}dx_i
\;\le\;
 c\left(\frac{\pi^k}{k!\,|\det S|^2}\right)^{|s|}|\det M|^{-r}.
```

The integral is a nonnegative integral valued in $`[0,\infty]`$, with product Lebesgue volume on each complex row. The finite right-hand side is viewed in $`[0,\infty]`$. When $`s=\varnothing`$, the integral is the value of the integrand with no rows integrated. When $`k=0`$, the row space is a singleton of volume one and the empty matrix has determinant one.

## Proof

If $`k=0`$, every determinant is $`1`$, the row spaces are points of volume one, and both sides equal $`c`$. Assume $`k\ge1`$. All integrands are nonnegative, so by Tonelli's theorem the integral over $`(\mathbb C^\kappa)^s`$ may be computed as an iterated integral in any order of the rows. Write $`C_k=\pi^k/k!`$.

**Claim.** Let $`M'`$ be a Hermitian positive definite $`\kappa\times\kappa`$ matrix, $`b\in\mathbb C^\kappa`$ a row vector and $`\lambda>k`$ real. Then

```math
\int_{\mathbb C^\kappa}\left|\det\bigl(M'+(xS+b)^*(xS+b)\bigr)\right|^{-\lambda}dx=\frac{\pi^k\,\Gamma(\lambda-k)}{\Gamma(\lambda)}\,|\det S|^{-2}\,(\det M')^{1-\lambda}.
```

*Proof of the claim.* The map $`x\mapsto xS+b`$ is a complex affine bijection of $`\mathbb C^\kappa`$ whose linear part has complex determinant $`\det S`$, hence real Jacobian $`|\det S|^2`$; substituting $`u=xS+b`$ turns the integral into $`|\det S|^{-2}\int|\det(M'+u^*u)|^{-\lambda}\,du`$. Write $`M'=C^*C`$ with $`C`$ invertible. Then

```math
\det(M'+u^*u)=\det(C^*C)\,\det\bigl(I_k+(uC^{-1})^*(uC^{-1})\bigr)=\det M'\,\bigl(1+\|uC^{-1}\|^2\bigr),
```

which is real and positive; the last equality is the matrix determinant lemma for the rank-one matrix $`z^*z`$, $`z=uC^{-1}`$. Substituting $`z=uC^{-1}`$, with real Jacobian $`|\det C|^{-2}=(\det M')^{-1}`$, so that $`du=\det M'\,dz`$, gives

```math
\int_{\mathbb C^\kappa}|\det(M'+u^*u)|^{-\lambda}du=(\det M')^{1-\lambda}\int_{\mathbb C^{1\times k}}\det(I_k+z^*z)^{-\lambda}\,dz.
```

By [Hua's integral](../library/hua_harmonic_analysis/assets/lib_hua_matrix_integral.md) with $`m=1`$, valid since $`\lambda>k=m+k-1`$, the last integral equals $`\pi^k\Gamma(\lambda-k)/\Gamma(\lambda)`$. Lebesgue measure on $`\mathbb C^{1\times k}\cong\mathbb R^{2k}`$ is the product Lebesgue volume on the complex row. This proves the claim.

**Induction on $`|s|`$.** We prove the inequality for all positive definite $`M`$, all $`r\ge k`$ and all fixed values of the rows outside $`s`$. If $`s=\varnothing`$, the left side is the integrand $`c|\det M|^{-r}`$ itself, equal to the right side. Otherwise let $`s=s'\sqcup\{i\}`$. For fixed $`x_i`$, the matrix $`M'=M+y_i^*y_i`$ is positive definite, because $`y_i^*y_i`$ is positive semidefinite, and

```math
M+\sum_{j\in s}y_j^*y_j=M'+\sum_{j\in s'}y_j^*y_j,\qquad |s|+r=|s'|+(r+1),
```

with $`r+1\ge k`$. Integrating first over the rows in $`s'`$ and applying the induction hypothesis to $`M'`$ and $`r+1`$ bounds the inner integral by $`c\,(C_k|\det S|^{-2})^{|s'|}(\det M')^{-(r+1)}`$. Integrating this over $`x_i`$ by the claim with $`\lambda=r+1>k`$ and $`b=a_i`$ gives

```math
\int_{\mathbb C^\kappa}(\det(M+y_i^*y_i))^{-(r+1)}dx_i=\frac{\pi^k\,(r-k)!}{r!}\,|\det S|^{-2}\,(\det M)^{-r}\le C_k\,|\det S|^{-2}\,|\det M|^{-r},
```

since $`\Gamma(r+1-k)/\Gamma(r+1)=(r-k)!/r!=1/(k!\binom rk)\le1/k!`$. Multiplying the two bounds, with $`c\ge0`$,

```math
\int_{(\mathbb C^\kappa)^s}c\left|\det\Bigl(M+\sum_{j\in s}y_j^*y_j\Bigr)\right|^{-(|s|+r)}\prod_{j\in s}dx_j\le c\,\bigl(C_k|\det S|^{-2}\bigr)^{|s'|+1}|\det M|^{-r},
```

which is the assertion, since $`|s'|+1=|s|`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L192-L209)

```lean
/-- Hua's integral bound: for M positive definite and S invertible of size k, c ≥ 0, r ≥ k, y_i
= x_iS + a_i, the integral of c|det(M + Σ_{i∈s} y_iᴴy_i)|^{−(|s|+r)} over rows x_i ∈ ℂ^k, i
∈ s, is at most c(π^k/(k!|det S|²))^{|s|}|det M|^{−r}.

Known result: an upper bound for Hua's determinant integral. -/
lemma hua_integral_le {ι κ : Type} [Fintype κ] {M : Matrix κ κ ℂ} S (hS : det S ≠ 0) (a :
  ι → _) (hM : M.PosDef) {c} (hc : 0 ≤ c) s {r} (hr : Fintype.card κ ≤ r) x :
  (∫⋯∫⁻_s, fun x ↦ .ofReal (c * ‖(M + ∑ i ∈ s,
  vecMulVec (star (x i ᵥ* S + a i)) (x i ᵥ* S + a i)).det‖⁻¹ ^ (s.card + r))) x ≤ .ofReal (c *
  ((π ^ Fintype.card κ / (Fintype.card κ).factorial / ‖S.det‖ ^ 2) ^ s.card * ‖M.det‖⁻¹ ^ r)) := by
  induction' s using Finset.induction with i s hi ih generalizing M r x; simp
  grw [lmarginal_insert _ (by fun_prop) hi, lintegral_mono fun v ↦ (ih (hM.add_posSemidef
    (posSemidef_vecMulVec_star_self (v ᵥ* S + a i))) hr.step (update x i v)).trans' (by
    grind [updateFinset, lmarginal])]
  obtain ⟨C, _, rfl⟩ := CStarAlgebra.isStrictlyPositive_iff_eq_star_mul_self.1 hM.isStrictlyPositive
  have := by exact_mod_cast lintegral_inv_add_rpow (V := κ → ℂ) one_pos (lt_add_one _)
  simp_all [Real.Gamma_nat_eq_factorial, isUnit_iff_isUnit_det, star_eq_conjTranspose]
  grw [pow_succ' (_ / _), mul_assoc, div_mul_comm, ENNReal.ofReal_mul, ← this, add_le_add_left hr,
    ← lintegral_add_right_eq_self _ (-a i ᵥ* S⁻¹), lintegral_eq_det_mul (C * S⁻¹)ᵀ]
  simp (disch := finiteness) only [← lintegral_const_mul', ← ENNReal.ofReal_mul]; congr! 3
  any_goals simp [vecMulVec_eq Unit, mul_apply, RCLike.mul_conj, mul_pow, ↓mulVec_transpose, *,
    ← conjTranspose_replicateRow, replicateRow_vecMul, Matrix.mul_assoc, det_add_mul, add_vecMul]
  rw_mod_cast [norm_of_nonneg]; field; repeat finiteness
```
