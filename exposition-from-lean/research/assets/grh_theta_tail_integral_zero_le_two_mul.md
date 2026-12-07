---
type: lemma
title: "The full weighted theta integral is at most twice its tail"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_theta_tail_integral, grh_gaussian_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaTailIntegral_zero_le_two_mul"
  module: "Lib.Analytic.DirichletTheta.MellinTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/DirichletTheta/MellinTheta.lean"
  lines: "168-178"
  statement_hash: "381e7a56deb0"
  proof_hash: "6e49b3ddf2d8"
---

## Statement

Let $`j\in\{0,1\}`$, let $`q`$ be a nonzero natural number, and let $`\chi`$ be a complex Dirichlet character modulo $`q`$. Assume that $`\chi\ne 1`$, that $`\chi(-1)=(-1)^j`$, and that $`\chi`$ is primitive. Put $`c(n)=\chi([n]_q)`$ for $`n\in\mathbb N`$, where $`[n]_q`$ is the residue class of $`n`$, and define the [Gaussian theta series](../definitions/grh_gaussian_theta.md) $`\theta_{j,c}`$ and its [weighted tail integral](../definitions/grh_theta_tail_integral.md) $`I_{j,c}`$ for $`t,r\in\mathbb R`$ by

```math
\theta_{j,c}(t)=\sum_{n=1}^{\infty}c(n)(nt)^j e^{-\pi(nt)^2},
\qquad I_{j,c}(r)=\int_{(r,\infty)}\frac{|\theta_{j,c}(t)|}{\sqrt t}\,dt,
```

where the real Gaussian factor is viewed as a complex number. The sum is zero if the family is nonsummable, and the Lebesgue integral is zero if the integrand is not integrable on its domain. The square root is zero for $`t\le 0`$, and division by zero gives zero.

For every real $`T>0`$ with $`q\le T^2`$, where $`q`$ is viewed as a real number, one has

```math
I_{j,c}(0)\le 2I_{j,c}(T^{-1}).
```

## Proof

Let $`f(t)=|\theta_{j,c}(t)|/\sqrt t`$. If $`f`$ is not integrable on $`(0,\infty)`$, the left side is $`0`$ and the right side is nonnegative. Otherwise $`I_{j,c}(0)=I_{j,c}(a)+\int_0^a f(t)\,dt`$ with $`a=T^{-1}`$. The substitution $`t=1/(qu)`$ and the absolute functional equation $`|\theta_{j,c}(1/(qt))|=\sqrt q\,t\,|\theta_{j,c}(t)|`$ give $`\int_0^a f(t)\,dt=\int_{T/q}^\infty f(u)\,du\le I_{j,c}(a)`$, because $`T/q\ge T^{-1}`$ by $`q\le T^2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/DirichletTheta/MellinTheta.lean#L168-L178)

```lean
/-- For j ≤ 1, primitive non-principal χ mod q with χ(−1) = (−1)^j, T > 0 and q ≤ T²: ∫_0^∞
|θ(t)| dt/√t ≤ 2 ∫_{1/T}^∞ |θ(t)| dt/√t, where θ = `gaussianTheta` j χ. -/
lemma thetaTailIntegral_zero_le_two_mul (hχ : χ.IsPrimitive) {T : ℝ} (hT : 0 < T) (h : q ≤ T ^ 2) :
    thetaTailIntegral j (χ ·) 0 ≤ 2 * thetaTailIntegral j (χ ·) T⁻¹ := by_cases (fun i ↦ by
  grw [two_mul, ← sub_le_iff_le_add, ← setIntegral_sdiff _ i, Ioi_sdiff_Ioi, thetaTailIntegral,
    ← show _ '' Ioo 0 T⁻¹ ⊆ Ioi T⁻¹ from forall_mem_image.2 fun t ⟨a, b⟩ ↦ inv_strictAnti₀
    (b := q * t) ?_ (by grw [h, b]; simp [sq]), integral_image_eq_integral_abs_deriv_smul _
    fun t k ↦ (hasDerivAt_const_mul _).hasDerivWithinAt.fun_inv (by simp [k.1.ne']),
    integral_Ioc_eq_integral_Ioo, setIntegral_congr_fun]
  any_goals simp +contextual [← norm_gaussianTheta_functional_equation, abs_div, field, EqOn,
    le_of_lt, -mul_inv_rev, *]
  exacts [.of_forall fun _ ↦ by positivity, i.mono_measure (by gcongr; bound)]) (integral_undef ·
    |>.trans_le (by positivity))
```
