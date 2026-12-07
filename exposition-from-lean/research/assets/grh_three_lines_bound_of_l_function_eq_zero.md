---
type: lemma
title: "Three-lines bound for the Gaussian Mellin factor at a Dirichlet L-function zero"
status: draft
source:
  kind: note
depends_on: [grh_mellin_gaussian_theta_char, grh_theta_tail_integral_zero_le_two_mul]
uses_definitions: [grh_theta_tail_integral, grh_gaussian_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "three_lines_bound_of_LFunction_eq_zero"
  module: "Lib.Analytic.QuadraticTwist.ZeroFreeTwist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean"
  lines: "25-69"
  statement_hash: "e6c285e52476"
  proof_hash: "dff2a2bf9bc1"
---

## Statement

For $`j\in\{0,1\}`$, let $`g_j(t)=t^j e^{-\pi t^2}`$ be the Gaussian monomial. For a coefficient sequence $`a\colon\mathbb N\to\mathbb C`$, let $`\theta_{j,a}(t)=\sum_{n\ge1}a(n)g_j(nt)`$ be its [Gaussian theta series](../definitions/grh_gaussian_theta.md) at $`t>0`$, and recall the [weighted tail integral](../definitions/grh_theta_tail_integral.md) and the Mellin transform of the Gaussian monomial,

```math
I_{j,a}(r)=\int_r^\infty |\theta_{j,a}(t)|\,\frac{dt}{\sqrt t},\qquad
\mathcal M g_j(z)=\int_0^\infty g_j(t)t^{z-1}\,dt.
```

Here the series and integrals are used where they converge, and $`t^{z-1}=\exp((z-1)\log t)`$ for $`t>0`$.

For every $`j\in\{0,1\}`$ there exists $`C\in\mathbb R`$ with the following property. For all $`\eta,T\in\mathbb R`$, all positive integers $`q`$, all complex Dirichlet characters $`\chi`$ modulo $`q`$, and all $`s\in\mathbb C`$, set $`c(n)=\chi(n\bmod q)`$ and $`d(n)=c(n)\mu(n)`$, where $`\mu`$ is the Möbius function. Suppose $`\eta>0`$, $`\chi`$ is primitive, $`\chi\ne1`$, $`\chi(-1)=(-1)^j`$, $`T>0`$, and $`q\le T^2`$, with $`q`$ viewed as a real number in this inequality. If

```math
I_{j,c}(T^{-1})+I_{j,d}(T^{-1})\le T^{2\eta},\qquad
L(\chi,s)=0,\qquad
\tfrac12+9\eta\le\mathrm{Re}s\le1,
```

then

```math
|\mathcal M g_j(s)|^2\le\frac{C}{T^{2\eta}}.
```

## Proof

Fix $`j`$. First note that for any measurable function $`f\colon(0,\infty)\to\mathbb C`$ satisfying $`|f(t)|\le De^{-t}`$ on $`t>0`$ with a constant $`D\ge0`$, the Mellin integral $`\int_0^\infty f(t)t^{z-1}\,dt`$ converges absolutely for $`\mathrm{Re}z>0`$, defines a holomorphic function there (by Morera's theorem and Fubini's theorem against local integrable majorants $`De^{-t}(t^{\alpha-1}+t^{\beta-1})`$ on any sub-strip $`0<\alpha\le\mathrm{Re}z\le\beta`$), and is uniformly bounded on the closed strip $`\tfrac12\le\mathrm{Re}z\le2`$ by $`D\int_0^\infty e^{-t}(t^{-1/2}+t)\,dt`$, since $`t^{\mathrm{Re}z-1}\le t^{-1/2}+t`$ for all $`t>0`$ in that strip. For every $`x\ge0`$, we have $`x^j\le x+1\le e^x`$ (as $`j\in\{0,1\}`$), $`\pi>3`$, $`x-3x^2\le 1-2x`$ (since $`3x^2-3x+1=3(x-\tfrac12)^2+\tfrac14>0`$), and $`e<3`$, so

```math
0\le g_j(x)=x^j e^{-\pi x^2}\le e^{x-3x^2}\le e^{1-2x}\le 3e^{-2x}.
```

In particular, $`|g_j(t)|\le 3e^{-2t}\le 3e^{-t}`$ for $`t>0`$, so $`\mathcal M g_j`$ is holomorphic on $`\mathrm{Re}z>0`$ and satisfies a uniform bound $`|\mathcal M g_j(z)|\le G`$ on $`\tfrac12\le\mathrm{Re}z\le2`$ for a constant $`G`$ depending only on $`j`$. Choose $`C=9+G^2`$ before fixing any of the other parameters. Since $`1\le q\le T^2`$ and $`T>0`$, we have $`T\ge1`$. Put $`r=T^{-1}`$ and $`U=T^{2\eta}`$, so $`U\ge1`$.

Define

```math
P(z)=\int_0^\infty \theta_{j,c}(t)t^{z-1}\,dt,\qquad
Q(z)=\int_r^\infty \theta_{j,d}(t)t^{z-1}\,dt,\qquad
H(z)=\bigl(\mathcal M g_j(z)\bigr)^2-P(z)Q(z).
```

Since $`\chi`$ takes values of modulus at most $`1`$ and $`\mu(n)\in\{-1,0,1\}`$, we have $`|c(n)|,|d(n)|\le1`$ for all $`n`$. For any sequence $`a\colon\mathbb N\to\mathbb C`$ with $`|a(n)|\le1`$ and any $`t>0`$, the bound on $`g_j`$ gives $`|a(n)g_j(nt)|\le 3e^{-2nt}`$ for every $`n\ge1`$. Since $`0< e^{-2t}<1`$ and $`e^t-e^{-t}\ge(1+t)-1=t>0`$, summing the geometric series yields absolute convergence of $`\theta_{j,a}(t)`$ and

```math
|\theta_{j,a}(t)|\le\sum_{n=1}^{\infty}3e^{-2nt}=\frac{3e^{-2t}}{1-e^{-2t}}=\frac{3e^{-t}}{e^t-e^{-t}}\le\frac{3e^{-t}}{t}.
```

The theta functions $`\theta_{j,c}`$ and $`\theta_{j,d}`$ are measurable on $`(0,\infty)`$ as pointwise limits of their continuous partial sums.

For $`c`$, we claim that $`|\theta_{j,c}(t)|\le3qe\,e^{-t}`$ for all $`t>0`$. When $`t\ge1`$, this follows immediately from $`|\theta_{j,c}(t)|\le 3e^{-t}/t\le 3e^{-t}\le 3qe\,e^{-t}`$ since $`q\ge1`$ and $`e\ge1`$. For $`0< t\le1`$, we apply Poisson summation to the Schwartz function $`x\mapsto g_j((x+a)u)`$ ($`a\in\mathbb R`$, $`u>0`$), whose Fourier transform is $`\xi\mapsto (-i)^j u^{-1}e^{2\pi i a\xi}g_j(\xi/u)`$; thus

```math
\sum_{n\in\mathbb Z}e^{2\pi ian}g_j(n/u)=i^j u\sum_{m\in\mathbb Z}g_j\bigl((m+a)u\bigr).
```

Set $`u=qt`$. For each $`k\in\{0,\dots,q-1\}`$, substitute $`a=k/q`$ and multiply the identity by $`\chi(k)/q`$. Summing over these residues gives

```math
\sum_{n\in\mathbb Z}\varphi(n)g_j\bigl(n/(qt)\bigr)=i^j t\sum_{n\in\mathbb Z}\chi(n\bmod q)g_j(nt),\qquad
\varphi(n)=\frac{1}{q}\sum_{k=0}^{q-1}\chi(k)e^{2\pi ikn/q},
```

where the right-hand side combines the residue classes $`n=qm+k`$ modulo $`q`$ (both $`\mathbb Z`$-series converge absolutely since $`|g_j(x)|\le 3e^{-2|x|}`$). Since $`\chi\ne1`$, we have $`q>1`$, hence $`\chi(0)=0`$, and orthogonality of characters gives $`\varphi(0)=0`$. Moreover, $`\chi(-1)=(-1)^j`$ implies $`\chi(-k)=(-1)^j\chi(k)`$ and $`\varphi(-n)=(-1)^j\varphi(n)`$, while $`g_j(-x)=(-1)^j g_j(x)`$, so both summands are even in $`n`$ and vanish at $`n=0`$. Grouping positive and negative indices yields $`2\theta_{j,\varphi}((qt)^{-1})=2i^j t\,\theta_{j,c}(t)`$, and taking moduli gives $`t|\theta_{j,c}(t)|=|\theta_{j,\varphi}((qt)^{-1})|`$. Since $`|\varphi(n)|\le q^{-1}\sum_{k=0}^{q-1}|\chi(k)|\le1`$, the bounded-coefficient bound at $`(qt)^{-1}>0`$ gives

```math
t|\theta_{j,c}(t)|=|\theta_{j,\varphi}((qt)^{-1})|\le\frac{3e^{-(qt)^{-1}}}{(qt)^{-1}}=3qt\,e^{-(qt)^{-1}}\le 3qt,
```

so $`|\theta_{j,c}(t)|\le3q\le 3qe\,e^{-t}`$ because $`1\le e^{1-t}`$ for $`t\le1`$.

For the cutoff theta function $`\mathbf1_{(r,\infty)}\theta_{j,d}`$, the integrand is measurable on $`(0,\infty)`$ and vanishes for $`t\le r`$, while $`t>r=T^{-1}`$ implies $`1/t< T`$, so $`|\mathbf1_{(r,\infty)}(t)\theta_{j,d}(t)|\le3T e^{-t}`$ for all $`t>0`$. By the exponential-decay Mellin criterion above, both $`P`$ and $`Q`$ are holomorphic on $`\mathrm{Re}z>0`$ and uniformly bounded on the closed strip $`\tfrac12\le\mathrm{Re}z\le2`$. Consequently $`H`$ is holomorphic on $`\mathrm{Re}z>0`$ (a neighbourhood of the closed strip) and uniformly bounded on the strip. Since $`\chi\ne1`$, $`\chi(-1)=(-1)^j`$, and $`\mathrm{Re}s\ge\tfrac12+9\eta>0`$, the [Mellin transform of a Dirichlet character theta series](grh_mellin_gaussian_theta_char.md) gives $`P(z)=\mathcal M g_j(z)L(\chi,z)`$ for $`\mathrm{Re}z>0`$. Thus $`P(s)=0`$ and $`|H(s)|=|\mathcal M g_j(s)|^2`$.

On the line $`\mathrm{Re}z=\tfrac12`$, the Mellin weight has modulus $`t^{-1/2}`$. Set $`X=I_{j,c}(r)`$ and $`Y=I_{j,d}(r)`$. The triangle inequality for integrals gives $`|P(z)|\le I_{j,c}(0)`$ and $`|Q(z)|\le Y`$. Since [the full weighted theta integral is at most twice its tail](grh_theta_tail_integral_zero_le_two_mul.md), using primitivity and $`q\le T^2`$, we have $`I_{j,c}(0)\le2X`$. Hence, using $`X,Y\ge0`$ and $`X+Y\le U`$,

```math
|H(z)|\le G^2+2XY\le G^2+(X+Y)^2\le (9+G^2)U^2.
```

On the line $`\mathrm{Re}z=2`$, let $`R(z)`$ be the full Mellin integral of $`\theta_{j,d}`$. Since $`|t^{z-1}|=t`$ on this line, for either $`a=c`$ or $`a=d`$ the bounded-coefficient bound on the theta series gives $`|\theta_{j,a}(t)t^{z-1}|\le3e^{-t}`$. Thus $`R(z)`$ is absolutely convergent, $`|P(z)|\le\int_0^\infty 3e^{-t}\,dt=3`$, and $`|R(z)-Q(z)|\le\int_0^r 3e^{-t}\,dt\le3r`$. Moreover, for either $`a=c`$ or $`a=d`$, the substitution $`u=nt`$ gives

```math
\sum_{n=1}^{\infty}\int_0^\infty |a(n)g_j(nt)t^{z-1}|\,dt
\le\sum_{n=1}^{\infty}\int_0^\infty g_j(nt)t\,dt
=\left(\sum_{n=1}^{\infty}n^{-2}\right)\int_0^\infty u g_j(u)\,du<\infty,
```

where the $`u`$-integral converges because $`0\le g_j(u)\le 3e^{-2u}`$. Interchanging summation and integration by Fubini–Tonelli and substituting $`u=nt`$ in each term yields

```math
\int_0^\infty\theta_{j,a}(t)t^{z-1}\,dt
=\sum_{n=1}^{\infty}a(n)\int_0^\infty g_j(nt)t^{z-1}\,dt
=\mathcal M g_j(z)\sum_{n=1}^{\infty}a(n)n^{-z},
```

so $`P(z)=\mathcal M g_j(z)\sum_{n\ge1}c(n)n^{-z}`$ and $`R(z)=\mathcal M g_j(z)\sum_{n\ge1}d(n)n^{-z}`$. Both Dirichlet series converge absolutely, and their product is $`1`$: since $`c`$ is completely multiplicative with $`c(1)=1`$, the product coefficient at $`n`$ is $`\sum_{m\mid n}c(n/m)c(m)\mu(m)=c(n)\sum_{m\mid n}\mu(m)`$, which equals $`1`$ at $`n=1`$ and $`0`$ at every $`n>1`$. Therefore $`P(z)R(z)=\bigl(\mathcal M g_j(z)\bigr)^2`$, and

```math
|H(z)|=|P(z)(R(z)-Q(z))|\le 9r\le\frac{(9+G^2)U^2}{T}.
```

Apply the Hadamard three-lines theorem to $`H`$ with positive boundary bounds $`A=CU^2`$ and $`A/T`$. For $`\sigma=\mathrm{Re}s`$, the interpolation weight of the right boundary is $`\lambda=(\sigma-\tfrac12)/(2-\tfrac12)`$. The hypotheses place $`s`$ in the strip and give $`\lambda\ge6\eta`$. Since $`T\ge1`$, interpolation yields

```math
|\mathcal M g_j(s)|^2=|H(s)|\le A^{1-\lambda}(A/T)^\lambda
=CU^2T^{-\lambda}\le CT^{4\eta-6\eta}=\frac{C}{T^{2\eta}}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean#L25-L69)

```lean
/-- Three lines: for j ≤ 1, some C gives |Γ_j(s)|² ≤ C T^(−2η) whenever χ ≠ 1 is primitive mod q
≤ T² of parity j, L(s, χ) = 0, 1/2 + 9η ≤ re s ≤ 1, and the integrals `thetaTailIntegral` from 1/T
of the theta series of χ and μχ total at most T^(2η). -/
lemma three_lines_bound_of_LFunction_eq_zero : ∃ C,
  ∀ {η T : ℝ} {q} [NeZero q] {χ : DirichletCharacter ℂ q} {s}, 0 < η → χ.IsPrimitive → χ ≠ 1 →
  χ (-1) = (-1) ^ j.1 → 0 < T → q ≤ T ^ 2 → thetaTailIntegral j (χ ·) T⁻¹ + thetaTailIntegral j
  (fun n ↦ χ n * μ n) T⁻¹ ≤ T ^ (2 * η) → χ.LFunction s = 0 → 1 / 2 + 9 * η ≤ s.re → s.re ≤ 1 →
  ‖gaussianMellin j s‖ ^ 2 ≤ C / T ^ (2 * η) := (@gaussianMellin_differentiableOn_and_bdd j).2.imp'
  (9 + · ^ 2) fun G g η T q _ χ s _ hχ h1 hp hT hq J Z _ _ ↦ by
  have T1 := (one_le_sq_iff₀ hT.le).1 (hq.trans' (by simp [succ_le_iff]))
  obtain ⟨n, X⟩ := norm_mul_moebius_le_one χ,
    one_le_pow₀ (one_le_rpow T1 (by bound : 0 ≤ 2 * η)) (n := 2)
  -- `mellin f` is the Mellin transform of `f`, the series for `χ μ` cut at `1 / T`; `B` bounds it
  let f := (Ioi T⁻¹).indicator (gaussianTheta j fun n ↦ χ n * μ n)
  obtain ⟨⟨p, _, A⟩, b, _, B⟩ := mellin_differentiableOn_and_bounded
    (norm_gaussianTheta_char_le h1 hp), mellin_differentiableOn_and_bounded (D := 3 * T) (f := f)
    fun {t} k ↦ by
    by_cases i : T⁻¹ < t <;> simp [f, i, hT.le, exp_pos]
    grw [(summable_and_norm_gaussianTheta_le n k).2, mul_right_comm, ← div_inv_eq_mul _ T, i]
  let a := (9 + G ^ 2) * (T ^ (2 * η)) ^ 2
  have e w : mellin f w = _ := @indicator_smul .. ▸ setIntegral_indicator (by simp)
  refine .trans (.trans_eq' (norm_le_interp_of_mem_verticalClosedStrip' (z := s) (a := a) (b := a /
    T) (by bound) ⟨by bound, by bound⟩ (((gaussianMellin_differentiableOn_and_bdd.1.fun_pow
    2).fun_sub (p.fun_mul b)).mono (closure_preimage_re _ ▸ by grind [closure_Ioo])).diffContOnCl
    ⟨_, forall_mem_image.2 fun z k ↦ norm_sub_le_of_le (by simp; grw [g z k]) (norm_mul_le_of_le
    (A z k) (B z k))⟩ ?_ ?_) (by simp [mellin_gaussianTheta_char, *, show 0 < s.re by bound])) ?_
  any_goals intro z (hz : _ = _)
  -- on `re z = 1/2`: bound `mellin f` and `Γ_j L` by tail integrals; then use `J`
  · have N r g (k : 0 ≤ r) : _ ≤ thetaTailIntegral j g r := (norm_integral_le_integral_norm fun t ↦
      ofReal t ^ (z - 1) • gaussianTheta j g t).trans_eq (setIntegral_congr_fun (by simp) fun t
      i ↦ by norm_num [hz, rpow_neg, k.trans_lt i, le_of_lt, sqrt_eq_rpow]; ring)
    grw [norm_sub_le, norm_mul, norm_pow, g, e, inter_eq_right.2, N, mellin, N,
      thetaTailIntegral_zero_le_two_mul h1 hp hχ
      hT, two_mul_le_add_sq, pow_add_pow_le, J] <;> norm_num [hz] <;> first | positivity | nlinarith
  -- on `re z = 2`: `Γ_j² - Γ_j L · mellin f = Γ_j L ∫_0^{1/T} θ^μ(t) t ^ z dt / t`
  · have I := (integrableOn_exp_neg_Ioi 0).const_mul 3
    have P {c} h t k : ‖ofReal t ^ (z - 1) • gaussianTheta j c t‖ ≤ 3 * rexp (-t) :=
      (norm_mul_le_of_le
      le_rfl (summable_and_norm_gaussianTheta_le h k).2).trans_eq (by norm_num [k, hz]; field)
    erw [sq, ← mul_one (_ * _), ← mul_mu_eq_one χ, mul_mul_mul_comm, ← mellin_gaussianTheta,
      ← mellin_gaussianTheta n]
    grw [← mul_sub, e, norm_mul, mellin, norm_integral_le_of_norm_le I (ae_restrict_of_forall_mem _
      (P _)), integral_const_mul, integral_exp_neg_Ioi_zero, mellin, ← setIntegral_sdiff _
      (I.mono' (by fun_prop [gaussianTheta, gaussianMonomial]) (ae_restrict_of_forall_mem _ (P n))),
      norm_setIntegral_le_of_norm_le_const _ fun t j ↦ by grw [P n t j.1, ← j.1.out]]
    all_goals simp [hT.le, field] <;> nlinarith
  simp (disch := positivity) [← log_le_log_iff, a, field]
  nlinarith [log_nonneg T1]
```
