---
type: lemma
title: "Sum of Jacobi-twisted Gaussian theta tail integrals"
status: draft
source:
  kind: note
depends_on: [grh_sum_sq_gaussian_theta_jacobi_sym_le]
uses_definitions: [grh_theta_tail_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_thetaTailIntegral_le"
  module: "Lib.Analytic.QuadraticTwist.ZeroFreeTwist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean"
  lines: "131-140"
  statement_hash: "138b113198a4"
  proof_hash: "95da2683e732"
---

## Statement

Fix $`j\in\{0,1\}`$ and $`\eta\in\mathbb R`$ with $`\eta>0`$. Let $`\left(\frac{a}{n}\right)`$ denote the integer-valued Jacobi symbol for $`a\in\mathbb Z`$ and $`n\in\mathbb N`$, and let $`g_j(x)=x^j e^{-\pi x^2}`$ for $`x\in\mathbb R`$ be the Gaussian monomial. There exists $`C\in\mathbb R`$ such that for every real $`T>0`$, every $`X\in\mathbb N`$ with $`X\le T^2`$ after viewing $`X`$ as a real number, and every $`c\colon\mathbb N\to\mathbb C`$ with $`|c(n)|\le1`$ for all $`n\in\mathbb N`$, one has
```math
\sum_{v=1}^{X}\int_{(T^{-1},\infty)}\frac{1}{\sqrt t}\left|\sum_{n=1}^{\infty}c(n)\left(\frac{-v}{n}\right)g_j(nt)\right|\,dt
\le C T^{2+\eta}.
```
In other words, the $`v`$-th term is the [weighted tail integral](../definitions/grh_theta_tail_integral.md) $`I_{j,c_v}(T^{-1})`$ with coefficients $`c_v(n)=c(n)\left(\frac{-v}{n}\right)`$. The Jacobi symbol and Gaussian monomial are viewed as complex numbers in the inner sum. The series is assigned the value zero for a nonsummable family. Each tail integral is a Lebesgue integral, with the convention that a nonintegrable integrand has integral zero. The outer sum is empty when $`X=0`$.

## Proof

Apply the [mean-square bound for Jacobi-twisted Gaussian theta series](grh_sum_sq_gaussian_theta_jacobi_sym_le.md) at $`j`$ and $`\eta`$ to obtain a real constant $`A`$. For every admissible $`T`$, $`X`$, and $`c`$, and every $`t\ge T^{-1}`$, this lemma gives
```math
\sum_{v=1}^{X}|\Theta_v(t)|^2\le A T^2t^{-1-2\eta},\qquad
\Theta_v(t)=\sum_{n=1}^{\infty}c(n)\left(\frac{-v}{n}\right)g_j(nt).
```
Taking $`T=t=1`$, $`X=0`$, and $`c`$ identically zero gives $`A\ge0`$. Set $`C=\sqrt A/\eta`$, which depends only on the fixed $`j`$ and $`\eta`$ through the choice of $`A`$ and the displayed formula.

Fix admissible $`T`$, $`X`$, and $`c`$. Let $`U=(T^{-1},\infty)`$ and $`f_v(t)=|\Theta_v(t)|/\sqrt t`$ on $`U`$. Let $`S`$ be the subset of $`\{1,\ldots,X\}`$ for which $`f_v`$ is integrable on $`U`$. By the convention for nonintegrable integrands, the terms with $`v\notin S`$ contribute zero. The finite sum over $`S`$ is integrable on $`U`$, and linearity of the integral gives
```math
\sum_{v=1}^{X}\int_U f_v(t)\,dt=\int_U\sum_{v\in S} f_v(t)\,dt.
```
For $`t\in U`$, we have $`t>0`$. Cauchy–Schwarz for the finite sum, followed by $`|S|\le X\le T^2`$ and the second-moment bound on the full index set, yields
```math
\left(\sum_{v\in S}|\Theta_v(t)|\right)^2
\le |S|\sum_{v\in S}|\Theta_v(t)|^2
\le T^2\sum_{v=1}^{X}|\Theta_v(t)|^2
\le A T^4 t^{-1-2\eta}.
```
The sum of norms is nonnegative. Taking square roots and dividing by the positive $`\sqrt t`$ gives
```math
0\le\sum_{v\in S}f_v(t)\le\sqrt A\,T^2 t^{-1-\eta}.
```
The upper bound is integrable on $`U`$, since $`T^{-1}>0`$ and $`-1-\eta<-1`$. Monotonicity of the integral for nonnegative integrands therefore bounds the asserted left-hand side by its integral. The integral of $`t^{-1-\eta}`$ on $`U`$ is $`(T^{-1})^{-\eta}/\eta=T^\eta/\eta`$. Multiplying by $`\sqrt A\,T^2`$ gives $`CT^{2+\eta}`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean#L131-L140)

```lean
/-- For j ≤ 1, η > 0, T > 0, X ≤ T² and |c| ≤ 1: ∑_{1 ≤ v ≤ X} ∫_{1/T}^∞ |∑_{n ≥ 1} c(n) (−v/n)
g(nt)| dt/√t ≤ C T^{2+η}, with g = `gaussianMonomial` j and C = C(j, η). -/
lemma sum_thetaTailIntegral_le (hη : 0 < η) : ∃ C, ∀ T > (0 : ℝ), ∀ X : ℕ, X ≤ T ^ 2 → ∀ c : ℕ → ℂ,
    (∀ n, ‖c n‖ ≤ 1) → ∑ v ∈ Ioc 0 X, thetaTailIntegral j (fun n ↦ c n * J(-v | n)) T⁻¹ ≤ C * T ^
  (2 + η) := (sum_sq_gaussianTheta_jacobiSym_le j hη).imp' (√· / η) fun C H T hT X hX c hc ↦ by
  grw [← sum_filter_of_ne fun _ _ ↦ mt integral_undef, ← integral_finsetSum,
    setIntegral_mono_of_nonneg _ (fun t ht ↦ ?_) ((integrableOn_Ioi_rpow_of_lt (a := -1 + -η)
    ..).const_mul (√C * T ^ 2)), integral_const_mul, integral_Ioi_rpow_of_lt]
  any_goals have := (inv_pos.2 hT).trans ht; nth_grw 1 [filter_subset, ← sum_div,
    le_sqrt_of_sq_le sq_sum_le_card_mul_sum_sq, show #_ ≤ T ^ 2 by simpa, H T hT t ht.le]
  all_goals simp (disch := positivity) [inv_rpow, rpow_sub, rpow_neg, two_mul, rpow_add, field, *]
  intros; positivity
```
