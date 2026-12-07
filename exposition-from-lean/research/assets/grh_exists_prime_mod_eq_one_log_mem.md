---
type: lemma
title: "A prime congruent to one in every sufficiently large logarithmic window"
status: draft
source:
  kind: note
depends_on: [lib_siegel_walfisz, grh_eventually_mul_norm_deriv_entire_l_lt]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_prime_modEq_one_log_mem"
  module: "Lib.Analytic.Primes.AuxiliaryPrimes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Primes/AuxiliaryPrimes.lean"
  lines: "69-119"
  statement_hash: "a810a3e4b4b4"
  proof_hash: "04e369db629c"
---

## Statement

Let $`M,A\in\mathbb N`$, with $`M\ne0`$ and $`4\mid M`$. For all sufficiently large real numbers $`W`$, the following holds: for every $`k\in\mathbb N`$ with $`k>1`$, if $`M^k\le W^A`$, then for every $`U\in\mathbb R`$ satisfying $`W\le U\le W^A`$, there exists a natural number $`p`$ such that

```math
p\text{ is prime},\qquad p\equiv1\pmod{M^k},\qquad U\le\log p\le U+W.
```

The threshold for $`W`$ may depend on $`M`$ and $`A`$, but is independent of $`k`$ and $`U`$. Here $`\log`$ is the natural logarithm, and both endpoints of each interval are included.

## Proof

If $`A=0`$, then $`M\ge4`$ gives $`M^k>1=W^A`$ for every $`k>1`$, so the assertion is vacuous. Assume $`A\ge1`$. Let $`\pi(t;q,1)`$ count primes $`p\le t`$ with $`p\equiv1\pmod q`$, put $`\mathrm{li}(t)=\int_2^t du/\log u`$, and write $`\varphi`$ for Euler's totient.

Davenport [Davenport, *Multiplicative Number Theory*, §22, (2), p. 132, and (4), p. 133] gives the inclusive range $`q\le(\log u)^N`$ for fixed $`N>0`$ in (2), the uniform weighted estimate on that range in (4), and the conversion by partial summation in the following paragraph. We use the estimate only on the strict subrange $`1\le q<(\log u)^N`$. Since $`\gcd(1,q)=1`$, there are $`b_N,K_N>0`$ and a threshold depending only on $`N`$ such that for every real $`u`$ beyond that threshold and every positive integer modulus $`q`$ in this subrange,

```math
\left|\psi(u;q,1)-\frac{u}{\varphi(q)}\right|
\le K_N u e^{-b_N\sqrt{\log u}},
\qquad
\psi(u;q,1)=\sum_{\substack{n\le u\\n\equiv1\pmod q}}\Lambda(n),
```

where $`\Lambda`$ is the von Mangoldt function.

Let $`\theta(u;q,1)=\sum_{p\le u,\ p\equiv1\pmod q}\log p`$, where the sum is over primes. The difference $`\psi(u;q,1)-\theta(u;q,1)`$ is the contribution from powers $`p^m\le u`$ with $`m\ge2`$. There are at most $`\log u/\log 2`$ possible exponents and at most $`\sqrt u`$ bases per exponent, and each weight is at most $`\log u`$. Thus the difference is $`O(\sqrt u(\log u)^2)`$ uniformly in $`q`$. Increasing $`K_N`$ absorbs this difference into $`K_N u e^{-b_N\sqrt{\log u}}`$, so the same bound holds for $`\left|\theta(u;q,1)-u/\varphi(q)\right|`$.

Fix $`t`$ sufficiently large in terms of $`A`$, with $`1\le q\le(\log t)^A`$, and put $`z=\sqrt t`$. For every $`z\le u\le t`$ we have

```math
q\le(\log t)^A<\left(\tfrac12\log t\right)^{A+1}\le(\log u)^{A+1},
```

where the strict inequality holds once $`\log t>2^{A+1}`$. Take $`t`$ large enough that $`z`$ exceeds the threshold for $`N=A+1`$ and $`z\ge e`$. The bound for $`\theta`$ then holds throughout $`[z,t]`$. Partial summation gives

```math
\pi(t;q,1)-\pi(z;q,1)
=\frac{\theta(t;q,1)}{\log t}-\frac{\theta(z;q,1)}{\log z}
+\int_z^t\frac{\theta(u;q,1)}{u(\log u)^2}\,du.
```

The contribution from $`u/\varphi(q)`$ is $`[\mathrm{li}(t)-\mathrm{li}(z)]/\varphi(q)`$, as follows by differentiating $`u/\log u`$. Put $`c=b_{A+1}/\sqrt2`$. Since $`\log u\ge\tfrac12\log t`$ and $`\log u\ge1`$ on $`[z,t]`$, each endpoint error is $`O_A(t e^{-c\sqrt{\log t}})`$. After canceling the factor $`u`$, the integral error is bounded by a constant times $`(t-z)e^{-c\sqrt{\log t}}`$. Also, $`\pi(z;q,1)\le z`$ and $`0\le\mathrm{li}(z)/\varphi(q)\le z/\log 2`$. Both lower-end terms are absorbed by $`O_A(t e^{-c\sqrt{\log t}})`$. We obtain constants $`c,C>0`$ depending only on $`A`$ such that

```math
\left|\pi(t;q,1)-\frac{\mathrm{li}(t)}{\varphi(q)}\right|
\le C t e^{-c\sqrt{\log t}}
\qquad\bigl(t\ge2,\ 1\le q\le(\log t)^A\bigr).
```

Enlarging $`C`$ covers the bounded range of $`t\ge2`$, since the left-hand side is bounded there and $`t e^{-c\sqrt{\log t}}`$ has a positive lower bound on that range.

Choose $`W_0\ge1`$ depending only on $`A`$ so that $`e^{c\sqrt U}>8C U^{A+1}`$ for all $`U\ge W_0`$. Such a threshold exists because the exponential in $`\sqrt U`$ eventually dominates every fixed power of $`U`$.

For $`W\ge W_0`$ and $`k,U`$ satisfying the hypotheses, put $`q=M^k`$, $`x=e^U`$, and $`y=e^{U+W}`$. We have $`x\ge e>2`$ and $`q\le W^A\le U^A=(\log x)^A\le(\log y)^A`$, so the estimate applies at both endpoints. Since $`W\ge1`$, we have $`y-x\ge y/2`$. Using $`\varphi(q)\le q\le W^A`$ and $`U+W\le2U`$, we obtain

```math
\frac{\mathrm{li}(y)-\mathrm{li}(x)}{\varphi(q)}
\ge \frac{y-x}{(U+W)q}
\ge \frac{y}{2(U+W)W^A}
\ge \frac{y}{4U^{A+1}}.
```

The two error bounds sum to at most $`2Cy e^{-c\sqrt U}`$ because $`x\le y`$ and $`U=\log x\le\log y`$. Hence

```math
\pi(y;q,1)-\pi(x;q,1)
\ge y\left(\frac{1}{4U^{A+1}}-2C e^{-c\sqrt U}\right)>0
```

by the choice of $`W_0`$ and $`U\ge W\ge W_0`$. A prime counted by this difference satisfies $`p\equiv1\pmod{M^k}`$ and $`U<\log p\le U+W`$, which gives the required closed interval. The threshold depends only on $`A`$.

*Results from the literature on which this result depends:* Siegel–Walfisz theorem [Davenport, *Multiplicative Number Theory*, §22, (2), p. 132, and (4), p. 133].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Primes/AuxiliaryPrimes.lean#L69-L119)

```lean
lemma exists_prime_modEq_one_log_mem (M A : ℕ) [NeZero M] (hM : 4 ∣ M) : ∀ᶠ W : ℝ in atTop, ∀ k > 1,
  M ^
  k ≤ W ^ A → ∀ U ∈ Icc W (W ^ A), ∃ p, p.Prime ∧ p ≡ 1 [MOD M ^ k] ∧ .log p ∈ Icc U (U + W) := by
  obtain ⟨t, n, C, hC⟩ := tendsto_sqrt_atTop, (hasDerivAt_term · · · |>.differentiableAt),
    (LSeriesSummable_of_sum_norm_bigO_and_nonneg (s := 3 / 4) (by simpa [sum_filter,
    psi_sub_theta_eq_sum_not_prime, sqrt_eq_rpow] using! isBigO_psi_sub_theta_sqrt.natCast_atTop)
    (by bound) (by simp) (by bound)).norm
  filter_upwards [mem_atTop (C ⊔ 0), t (tendsto_inv_atTop_nhdsGT_zero
    (eventually_mul_norm_deriv_entireL_lt (2 * A) hM)), t (tendsto_exp_mul_div_rpow_atTop (2 *
    A * 2) 4⁻¹ (by simp) (Ioi_mem_atTop (.exp 2))), t (mem_atTop 9)] with W _ h hW g k o hq U hV
  set q := M ^ k; simp_all [← natCast_eq_natCast_iff, rpow_mul, pow_mul]
  have ⟨D, d, p, _⟩ : ∃ D > 0, 0 < W ∧ U * D = 1 := ⟨U⁻¹, by grind [inv_pos]⟩
  let a n : ℂ := @residueClass q 1 n
  let F z := (1 - z * ∑ χ, logDeriv (@entireL q _ χ) (1 + z)) / q.totient
  have e z (h : 0 < z.re) : LSeriesHasSum a (1 + z) (F z / z) := by
    convert (LSeriesHasSum.sum (S := ⊤) fun χ _ ↦ @LSeriesHasSum_mul_vonMangoldt q χ _ _ ?_).smul
      q.totient⁻¹ <;> simp [a, residueClass_eq, h, ite_div]
    field [ne_zero_of_re_pos h]
  have hb {z} (u : ‖z‖ ≤ (√W)⁻¹) : _ ∧ ‖F z‖ ≤ 2 := have h := (h k o · (1 + z) hq (by simpa))
    ⟨(norm_pos_iff.1 <| h · |>.trans_le' (by bound)), by
    grw [norm_div, mul_sum, norm_sub_le, norm_sum_le]; simp [logDeriv, mul_div]
    grw [u, h, div_self_le_one]
    simp [← card_eq_totient_of_hasEnoughRootsOfUnity ℂ, field, mul_two, NeZero.one_le]⟩
  by_contra
  apply (@norm_iteratedDeriv_le_of_forall_mem_sphere_norm_le _ _ _ _ 0 √W⁻¹ U (fun z ↦ (F z - z *
    ∑ n ∈ range ⌈U.exp⌉₊ with .log (n : ℕ) < U, term a (1 + z) n) / (2 - U * z - √W / 4 *
    (1 + √W * z) ^ 2).exp) 0 (by simpa) (DifferentiableOn.diffContOnCl_ball (fun s b ↦
    DifferentiableAt.differentiableWithinAt (by fun_prop (disch := simp_all) [logDeriv])) le_rfl)
    fun z u ↦ ?_).not_gt
  simp [F, field, Real.exp_sub] at *
  grw [hV.2, q.totient_le, M.cast_pow, hq]; grind
  obtain := z.sq_norm_sub_sq_re, z.abs_re_le_norm, sq_sqrt p.le
  simp [div_le_iff₀, exp_pos, -sub_re, sq, abs_le] at *; set E := re _
  obtain ⟨⟨⟩ : ∃ τ ≥ 0, τ ≤ W ∧ 2 - (U + τ) * z.re ≤ E, b : re (F D / D) ≤ 2 * U⟩ :=
    ⟨W / 2 * (1 + √W * z.re), by simp [u, field, E] at *; split_ands <;> nlinarith⟩, by
    grw [re_le_norm, norm_div, (hb _).2] <;> simp [abs_of_pos d, field] <;> nlinarith
  have G := (hasSum_re (e D d)).congr_fun fun n ↦ (re_eq_norm.2 (mod_cast term_nonneg
    (by simp [a, residueClass_nonneg]) _)).symm
  have key (n : ℕ) σ (h : .log n * (σ - z.re) ≤ E) : ‖term a (1 + z) n‖ ≤ E.exp *
      ‖term a (1 + σ) n‖ := by grw [← h]; by_cases n = 0 <;>
    simp [*, ↓cpow_add, cpow_def, field, mul_sub, Real.exp_sub, ← natCast_log]
  obtain ⟨v, x | x⟩ := u ▸ inv_anti₀ (by simp) g, le_or_gt z.re D
  · grw [norm_sub_le, norm_mul, (hb u.le).2, v, norm_sum_le, key, ← mul_sum,
      sum_le_hasSum _ (by simp) G, b] <;> simp at * <;> nlinarith [E.one_le_exp (by nlinarith)]
  grw [← mul_div_cancel₀ (F z) (ne_zero_of_re_pos (d.trans x)), ← mul_sub, norm_mul, v,
    sum_filter, (HasSum.sub (e z (by bound)) (hasSum_sum_of_ne_finset_zero (by grind [Nat.lt_ceil,
    lt_exp_of_log_lt]))).norm_le_of_bounded ((hC.add G).mul_left E.exp) fun n ↦ ?_, b]
  nlinarith [exp_pos E]
  split <;> simp; bound
  by_cases U + W < .log n <;> [grw [key n D (by nlinarith)]; grw [← @norm_term_le a _ _ _
    (by simp [a, indicator]; grind), key n (-4⁻¹) (by nlinarith)]] <;> bound
```
