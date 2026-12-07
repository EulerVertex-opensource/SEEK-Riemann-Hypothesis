---
type: lemma
title: "Uniform derivative bound near 1 for regularized Dirichlet $L$-functions"
status: draft
source:
  kind: note
depends_on: [grh_entire_l_ne_zero, grh_analytic_at_entire_l]
uses_definitions: [grh_entire_l]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "eventually_mul_norm_deriv_entireL_lt"
  module: "Lib.Analytic.Primes.AuxiliaryPrimes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Primes/AuxiliaryPrimes.lean"
  lines: "36-63"
---

## Statement

Let $`A \in \mathbb{N}`$ and let $`M > 0`$ be a multiple of $`4`$. Then for all sufficiently small $`\eta > 0`$ (along the right-neighborhood filter $`\mathcal{N}_{>}(0)`$ on $`\mathbb R`$, with basis $`(0,\delta)`$ for $`\delta>0`$), for every integer $`k > 1`$ with $`M^k \le \eta^{-A}`$, every Dirichlet character $`\chi`$ modulo $`M^k`$, and every $`s \in \mathbb{C}`$ with $`|s - 1| \le \eta`$,

```math
\eta \left|\widetilde{L}'(s, \chi)\right| < \left|\widetilde{L}(s, \chi)\right|,
```

where $`\widetilde{L}(\cdot, \chi)`$ is the [regularized Dirichlet](../definitions/grh_entire_l.md) $`L`$-function.

## Proof

Choose $`r > 0`$ such that $`r(20A + 18) < 1`$ (so $`2r < 1/9`$ and $`1 - 20Ar > 0`$). By the uniform convexity bound on the disc $`|z - 1| \le 2r`$, there is a constant $`K \ge 0`$ such that $`|L(z, \psi)| \le K q^{4r}`$ for every modulus $`q`$, every non-principal character $`\psi \pmod q`$, and all $`|z - 1| \le 2r`$. By [Analyticity of the modified Dirichlet L-function](../assets/grh_analytic_at_entire_l.md), both $`\widetilde{L}(\cdot, g)`$ and its derivative are continuous and locally bounded near $`1`$. Since $`\widetilde{L}(1, g)`$ is [nonzero](../assets/grh_entire_l_ne_zero.md), its norm is bounded away from zero near $`1`$. Thus for all sufficiently small $`\eta \in (0, r]`$ and all $`|s - 1| \le \eta`$ we have $`\eta |\widetilde{L}'(s, g)| < |\widetilde{L}(s, g)|`$ and $`\eta^{1 - 20Ar} |\widetilde{L}(s, g)|^3 (3/r)^4 K^5 < 1`$. There are only finitely many characters modulo $`M^2`$, so the same threshold for $`\eta`$ works for every $`g \pmod{M^2}`$.

Now suppose for contradiction that $`|\widetilde{L}(s, \chi)| \le \eta |\widetilde{L}'(s, \chi)|`$ for some $`k > 1`$ with $`M^k \le \eta^{-A}`$, $`\chi \pmod{M^k}`$, and $`|s - 1| \le \eta`$. If $`\chi^2 = 1`$, take a unit $`u`$ in the kernel of reduction modulo $`M^2`$ and write an integer representative as $`U=1+M^2a`$. Write $`M=4m`$ and set $`t=(U-1)/4=Mma`$. In $`R=\mathbb Z/M^k\mathbb Z`$ we have $`t^k=0`$ since $`M\mid t`$. Thus $`0`$ is a root of $`P(X)=X^2+X-t`$ modulo the nilradical of $`R`$, and $`P'(0)=1`$ is a unit. Hensel lifting gives $`c\in R`$ with $`c^2+c=t`$, so $`(1+2c)^2=1+4t=u`$. Since its square is a unit, $`1+2c`$ is a unit as well, and $`\chi(u)=\chi(1+2c)^2=1`$. Reduction on units is surjective because $`M^k`$ and $`M^2`$ have the same prime divisors. Triviality on its kernel therefore gives a character $`g\pmod{M^2}`$ inducing $`\chi`$. Since $`M^k`$ and $`M^2`$ have the same prime factors, $`\widetilde{L}(\cdot, \chi) = \widetilde{L}(\cdot, g)`$, contradicting the small-$`\eta`$ inequality.

Hence $`\chi^2 \neq 1`$ and $`\chi \neq 1`$. By Cauchy's derivative bound on the sphere of radius $`r`$ around any $`z`$ with $`|z - 1| \le \eta`$, $`|L'(z, \chi)| \le K (M^k)^{4r} / r`$. Combining the contradiction hypothesis at $`s`$ with the mean value inequality between $`s`$ and $`1 + \eta`$ (at distance at most $`2\eta`$) gives $`|L(1 + \eta, \chi)| \le 3\eta K (M^k)^{4r} / r`$. Together with $`|L(1 + \eta, \chi^2)| \le K (M^k)^{4r}`$, $`|L(1 + \eta, \chi_0)| = \eta^{-1}|\widetilde{L}(1 + \eta, \chi_0)|`$, and $`M^k \le \eta^{-A}`$, we obtain $`|L(1 + \eta, \chi_0)|^3 |L(1 + \eta, \chi)|^4 |L(1 + \eta, \chi^2)| \le \eta^{1 - 20Ar} |\widetilde{L}(1 + \eta, \chi_0)|^3 (3/r)^4 K^5 < 1`$, contradicting the classical $`3`$-$`4`$-$`1`$ inequality. Here $`\chi_0`$ is the principal character modulo $`M^k`$, so the preceding change of level identifies its regularized function with that of the principal character modulo $`M^2`$. This gives the strict upper bound at $`1+\eta`$, since $`|(1+\eta)-1|=\eta`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Primes/AuxiliaryPrimes.lean#L36-L63)

```lean
lemma eventually_mul_norm_deriv_entireL_lt A {M : ℕ} [NeZero M] (e : 4 ∣ M) : ∀ᶠ η : ℝ in 𝓝[>] 0,
  ∀ k > 1, ∀ χ s,
  M ^ k ≤ (η ^ A)⁻¹ → dist s 1 ≤ η → ¬‖entireL χ s‖ ≤ η * ‖deriv (@entireL (M ^ k) _ χ) s‖ := by
  obtain ⟨⟨r, h0, _⟩, m, f⟩ := exists_pos_mul_lt one_pos (20 * A + 18 : ℝ), e
  have ⟨K, _, hC⟩ := exists_norm_LFunction_le (add_pos h0 h0) (by nlinarith)
  filter_upwards [mem_inf_of_left (eventually_closedBall_subset (by
    simp; intro; and_intros <;> apply ContinuousAt.eventually_lt <;> first
      | fun_prop (disch := grind) | simp (disch := bound) [entireL_ne_zero] : ∀ᶠ x in 𝓝 (0, 1), ∀ f
    ∈ range (@entireL (M ^ 2) _), x.1 * ‖deriv f x.2‖ < ‖f x.2‖ ∧ x.1 ^ (-A * (2 * (r + r)) * 5 + 1)
    * ‖f x.2‖ ^ 3 * (3 / r) ^ 4 * K ^ 5 < 1)), Ioc_mem_nhdsGT h0] with η H ⟨hη, j⟩ k o χ s hk hs h7
  have H {s} hs χ (h : χ ^ 2 = 1) := @H (η, s) (max_le (c := η) (by simp; grind) hs) (entireL χ)
    (((χ.factorsThrough_iff_ker_unitsMap (pow_dvd_pow M o)).2 fun u hu ↦
    ((intCast_eq_intCast_iff_dvd_sub u.1.cast 1 _).1 (by simp; use congr($hu.1))).elim fun t a ↦ by
    obtain ⟨⟨c⟩⟩ := (C (M * m * t) + X ^ 2 + X).existsUnique_nilpotent_sub_and_aeval_eq_zero
      (x := 0 * u.1) ⟨k, by simp [mul_pow, natCast_pow_eq_zero_of_le]⟩ (by simp), congr($a + u.1)
    ext; simpa [show u = (1 + 2 * c) ^ 2 by simp [f, map_ofNat] at *; grind, ← pow_apply', h] using
      one_apply_coe u).2.imp fun g a ↦ by ext s; fun_cases entireL g <;> by_cases s =
    1 <;> simp [LFunction_changeLevel, Nat.primeFactors_pow, *, entireL, o.ne_zero,
    LFunctionTrivChar_eq_mul_riemannZeta] <;>
    simpa [*, Nat.primeFactors_pow] using g.LFunction_changeLevel dvd_rfl)
  have ⟨h, n, h1⟩ : χ ^ 2 ≠ 1 ∧ χ ≠ 1 ∧ dist (1 + η : ℂ) 1 ≤ η := by simp; grind [one_pow]
  have hd (z : ℂ) (b : dist z 1 ≤ η) := norm_deriv_le_of_forall_mem_sphere_norm_le h0
    (differentiable_LFunction n).diffContOnCl fun w a ↦ hC n (by grw [dist_triangle, a.le, b, j])
  apply ((H h1 1 (by simp)).2.trans_le (norm_LFunction_product_ge_one χ hη 0)).not_ge
  simp [entireL, hη.ne', abs_of_pos, rpow_add, rpow_mul hη.le, *, -neg_mul] at h7 ⊢
  nth_grw 1 [norm_le_insert' (χ.LFunction _), h7, hd, (convex_closedBall
    ..).norm_image_sub_le_of_norm_deriv_le (by fun_prop) hd hs h1, ← dist_eq_norm,
    dist_triangle_right, hs, h1, hC h, ← hk] <;> grind
```
