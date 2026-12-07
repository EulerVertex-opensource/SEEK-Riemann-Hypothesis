---
type: lemma
title: "Determinant of the identity plus a matrix as the exponential of a trace"
status: draft
source:
  kind: note
depends_on: [grh_inv_one_add_bounds, grh_norm_smul_le_of_le_one]
uses_definitions: [grh_log_one_add]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "det_one_add_eq_exp_trace_logOneAdd"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "52-63"
---

## Statement

Let $`n`$ be a finite index set and let $`X \in M_n(\mathbb{C})`$ satisfy $`\|X\| \le \frac{1}{2}`$ in the Frobenius norm. Then

```math
\det(I + X) = \exp\bigl(\mathrm{tr}(\mathrm{logOneAdd}(X))\bigr),
```

where $`\mathrm{logOneAdd}(X) = \int_0^1 (I + s X)^{-1} X \, ds`$ is the [matrix logarithm near the identity](../definitions/grh_log_one_add.md).

## Proof

For every $`s \in [0, 1]`$, [the scalar norm bound](../assets/grh_norm_smul_le_of_le_one.md) gives $`\|s X\| \le \frac{1}{2}`$, so [invertibility of small perturbations of the identity](../assets/grh_inv_one_add_bounds.md) implies that $`I + s X`$ is invertible and hence $`s \mapsto \mathrm{tr}\bigl((I + s X)^{-1} X\bigr)`$ is continuous on $`[0, 1]`$, with integral $`\mathrm{tr}(\mathrm{logOneAdd}(X))`$. Consider the function

```math
f(t) = \frac{\det(I + t X)}{\exp\bigl(\int_0^t \mathrm{tr}((I + s X)^{-1} X)\,ds\bigr)}, \qquad t \in [0, 1].
```

By Jacobi’s formula for the derivative of the determinant (`hasDerivAt_det`) and the fundamental theorem of calculus for the integral in the exponent, the derivative of $`f`$ vanishes identically on $`[0, 1]`$. Therefore $`f(1) = f(0) = 1`$, which gives $`\det(I + X) = \exp\bigl(\mathrm{tr}(\mathrm{logOneAdd}(X))\bigr)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L52-L63)

```lean
lemma det_one_add_eq_exp_trace_logOneAdd (h : ‖X‖ ≤ 2⁻¹) :
  (1 + X).det = cexp (logOneAdd X).trace := by
  obtain ⟨⟨i, e⟩, u⟩ := trace_mul_logOneAdd h 1,
    (inv_one_add_bounds <| norm_smul_le_of_le_one · h ·)
  refine have := integral_eq_sub_of_hasDerivAt ?_ (i.sub i) (f := fun t ↦
      (1 + t • X).det / exp (∫ s in 0..t, ((1 + s • X)⁻¹ * X).trace)); by simp_all; grind
  simp_intro s hs
  convert! ((hasDerivAt_det (nonsing_inv_mul ..) ((((hasDerivAt_id s).smul_const X).const_add
    1).const_mul _)).const_mul (1 + s • X).det).div (integral_hasDerivAt_right (i.mono_set
    ?_) ⟨⊤, ?_⟩ ?_).cexp _
  any_goals simp [field, Set.Icc_subset_Icc, *]
  all_goals simp [Matrix.inv_def]; fun_prop (disch := simp [*])
```
