---
type: lemma
title: "Uniform factorial bounds for the exponentially weighted moments of a polar function"
status: draft
source:
  kind: note
  location: "Appendix A, item A.693 of the paper"
depends_on: [grh_integrable_on_laplace_of_abs_le]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "IsPolar.eventually_moment_le"
  module: "New.Endgame.OneSidedCriterion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/OneSidedCriterion.lean"
  lines: "41-67"
---

## Statement

Let $`E:\mathbb R\to\mathbb R`$ and $`r:\mathbb C\to\mathbb C`$ satisfy $`\mathrm{is\,polar}(E,r)`$. Explicitly, $`E`$ is Borel measurable, and there exist $`C\in\mathbb R`$ and $`\Phi:\mathbb C\to\mathbb C`$ such that $`\Phi`$ is meromorphic on $`\mathbb C`$,

```math
|E(v)|\le C e^v\qquad(v\ge0),
```

```math
\Phi(s)=\int_0^\infty E(v)e^{(1-s)v}\,dv\qquad(\mathrm{Re}s>2),
```

the function $`s\mapsto(s-1)\Phi(s)`$ is complex analytic at every point with $`\mathrm{Re}s\ge1`$, and, for every $`\rho\in\mathbb C`$ with $`\mathrm{Re}\rho>0`$,

```math
\lim_{\substack{z\to\rho\\z\ne\rho}}(z-\rho)\Phi(z)=r(\rho).
```

Then there exists $`\delta>0`$ such that, for every real $`R`$ with $`3<R<3+\delta`$, there exists $`T\in\mathbb R`$ such that, for every real $`t\ge T`$, both of the following hold:

```math
\forall v\in\mathbb R,\quad v\ge0\ \Longrightarrow\ |E(v)|\le t e^v,
```

and, for every $`k\in\mathbb N`$ (including $`0`$), the real-valued function $`F_k(v)=v^k e^{-3v}E(v)`$ is Lebesgue integrable on $`(0,\infty)`$ and

```math
\left|\int_0^\infty v^k e^{-3v}E(v)\,dv\right|\le\frac{k!\,t}{R^k}.
```

All integrals use Lebesgue measure. The transform integral is complex-valued.

## Proof

Choose witnesses $`C,\Phi`$ from the polar hypothesis and put $`G(s)=(s-1)\Phi(s)`$. The closed complex disk $`K=\{s:|s-4|\le3\}`$ lies in $`\{s:\mathrm{Re}s\ge1\}`$, since $`\mathrm{Re}s\ge4-|s-4|`$. Thus $`G`$ is analytic at every point of $`K`$. The set of points where $`G`$ is analytic is open, since analyticity at a point implies analyticity on an open neighborhood of that point. Because $`K`$ is compact and contained in this open set, there exists $`\delta>0`$ such that the open $`\delta`$-neighborhood of $`K`$, namely the open disk $`B(4,3+\delta)`$, is contained in this open set; thus $`G`$ is complex analytic in a neighborhood of every point of $`B(4,3+\delta)`$.

We first justify the differentiated transform identities. For every $`k\in\mathbb N`$ and every $`s`$ with $`\mathrm{Re}s>2`$, we claim that

```math
H_k(s,v)=(-v)^k E(v)e^{(1-s)v}
```

is integrable over $`v>0`$ and

```math
\Phi^{(k)}(s)=\int_0^\infty H_k(s,v)\,dv.
```

For $`k=0`$, we have $`H_0(s,v)=E(v)e^{(1-s)v}`$; integrability on $`(0,\infty)`$ follows from the [integrability of the exponentially weighted integrand (Lemma A.3)](grh_integrable_on_laplace_of_abs_le.md), and the identity is the assumed transform representation. Indeed, $`E`$ is measurable and the integrand's modulus is bounded for $`v>0`$ by $`C e^{(2-\mathrm{Re}s)v}`$, an integrable exponential since $`\mathrm{Re}s>2`$ (with $`C\ge0`$ from the growth bound at $`v=0`$).

Suppose the claim holds for $`k`$, and fix $`s`$ with $`\mathrm{Re}s>2`$. Choose $`\eta>0`$ with $`2+2\eta<\mathrm{Re}s`$. On the neighborhood $`U=\{z:\mathrm{Re}z>2+2\eta\}`$ of $`s`$, differentiation of the exponential gives $`\partial_z H_k(z,v)=H_{k+1}(z,v)`$. For $`v>0`$ and $`z\in U`$,

```math
|H_{k+1}(z,v)|
\le v^{k+1}|E(v)|e^{(-1-2\eta)v}
\le \eta^{-1}v^k|E(v)|e^{(-1-\eta)v}.
```

The last inequality uses $`\eta v<1+\eta v\le e^{\eta v}`$ for $`v>0`$. The final expression is $`\eta^{-1}|H_k(2+\eta,v)|`$, which is independent of $`z\in U`$ and integrable over $`v\in(0,\infty)`$ by the induction hypothesis applied at $`2+\eta`$. All these integrands are measurable because $`E`$ is measurable, and $`v\mapsto H_k(z,v)`$ is integrable on $`(0,\infty)`$ for every $`z\in U`$ by the induction hypothesis. By dominated differentiation under the integral sign on the open neighborhood $`U`$ of $`s`$, the function $`v\mapsto H_{k+1}(s,v)`$ is integrable on $`(0,\infty)`$ and the map $`z\mapsto\int_0^\infty H_k(z,v)\,dv`$ has complex derivative $`\int_0^\infty H_{k+1}(s,v)\,dv`$ at $`s`$. Since $`\Phi^{(k)}(z)=\int_0^\infty H_k(z,v)\,dv`$ throughout $`U`$, differentiating at $`s`$ gives $`\Phi^{(k+1)}(s)=(\Phi^{(k)})'(s)=\int_0^\infty H_{k+1}(s,v)\,dv`$, proving the claim for $`k+1`$.

Fix now $`R`$ with $`3<R<3+\delta`$, and choose a real number $`R'`$ with $`R<R'<3+\delta`$ (for instance, $`R'=(R+3+\delta)/2`$). Because $`w\mapsto(w-1)\Phi(w)=G(w)`$ is complex analytic in a neighborhood of every point of $`B(4,3+\delta)`$, $`4\ne1`$, $`|1-4|=3<3+\delta`$, and $`|(4+R')-4|=R'<3+\delta`$, Taylor series summability under a removable singularity hypothesis (for $`\Phi`$ at removable singularity $`1`$, center $`4`$, radius $`3+\delta`$, and evaluation point $`4+R'`$) implies that the series

```math
\sum_{k=0}^{\infty}\frac{(R')^k}{k!}\Phi^{(k)}(4)
```

converges in $`\mathbb C`$.

Explicitly, this removable-singularity step applies to the actual pointwise function $`G`$: because $`\Phi(1)\in\mathbb C`$, we have $`G(1)=0\cdot\Phi(1)=0`$, so the extended divided difference $`s\mapsto(G(s)-G(1))/(s-1)`$ (with value $`G'(1)`$ at $`s=1`$) extends $`G(s)/(s-1)`$ holomorphically across $`1`$ onto all of $`B(4,3+\delta)`$. Away from $`1`$ this quotient equals $`\Phi(s)`$, so on the open neighborhood $`\mathbb C\setminus\{1\}`$ of $`4`$ the two functions coincide, and their derivatives of all orders at $`4`$ agree. Its Taylor series centered at $`4`$ therefore converges at $`4+R'\in B(4,3+\delta)`$, giving the stated convergence without assuming that $`\Phi(1)`$ equals the removable limit at $`1`$.

Because the series $`\sum_{k=0}^{\infty}\frac{(R')^k}{k!}\Phi^{(k)}(4)`$ converges in $`\mathbb C`$, its terms tend to $`0`$ and are therefore bounded in modulus: there exists $`M\ge0`$ such that

```math
\frac{(R')^k}{k!}|\Phi^{(k)}(4)|\le M\qquad(k\in\mathbb N).
```

Since $`0<R<R'`$, we have $`0<R/R'<1`$, and for every $`k\in\mathbb N`$,

```math
\frac{R^k}{k!}|\Phi^{(k)}(4)|
=\left(\frac{R}{R'}\right)^k\frac{(R')^k}{k!}|\Phi^{(k)}(4)|
\le M\left(\frac{R}{R'}\right)^k.
```

By comparison with the convergent geometric series $`\sum_{k=0}^{\infty}M(R/R')^k`$, the series of nonnegative terms

```math
S_R=\sum_{k=0}^{\infty}\frac{R^k}{k!}|\Phi^{(k)}(4)|
```

converges to a finite nonnegative real number $`S_R`$. Since every summand is nonnegative, each individual term is bounded by the total sum:

```math
\frac{R^k}{k!}|\Phi^{(k)}(4)|\le S_R\qquad(k\in\mathbb N).
```

Multiplying by $`k!/R^k`$ (valid since $`R>3>0`$ and $`k!>0`$) gives

```math
|\Phi^{(k)}(4)|\le\frac{k!\,S_R}{R^k}\qquad(k\in\mathbb N).
```

At $`s=4`$, the differentiated transform identity becomes

```math
\Phi^{(k)}(4)=(-1)^k\int_0^\infty v^k e^{-3v}E(v)\,dv.
```

Its integrability assertion also implies real integrability of $`F_k`$: multiply the complex integrand by the nonzero constant $`(-1)^k`$ and take real parts. Since $`|(-1)^k|=1`$, the displayed identity identifies the integral's absolute value with $`|\Phi^{(k)}(4)|`$.

Finally, take $`T=\max\{C,S_R\}`$. For every $`t\ge T`$, the original growth bound gives $`|E(v)|\le t e^v`$ for all $`v\ge0`$, and the preceding estimate gives the required moment bound simultaneously for every $`k`$. The choice of $`T`$ may depend on $`R`$, as required by the order of the eventual quantifiers.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/OneSidedCriterion.lean#L41-L67)

```lean
lemma IsPolar.eventually_moment_le {E r} (h : IsPolar E r) : ∀ᶠ R in 𝓝[>] 3, ∀ᶠ t in atTop,
    (∀ v ≥ 0, |E v| ≤ t * v.exp) ∧ ∀ k, let F v := v ^ k * (-3 * v).exp * E v
  IntegrableOn F (Ioi 0) ∧ |∫ v in Ioi 0, F v| ≤ k ! * t / R ^ k := h.elim fun m ⟨C, Φ, _, hC, e,
      A, _⟩ ↦ ((isCompact_closedBall (1 + 3) 3).exists_thickening_subset_open (isOpen_analyticAt ..)
      (A · <| by simpa using (re_le_norm _).trans ·)).elim fun ε ⟨o, D⟩ ↦ by
  filter_upwards [Ioo_mem_nhdsGT (by bound : 3 < ε + 3)] with R ⟨a, b⟩
  simp [o] at D
  -- differentiation under the integral sign
  have J k : ∀ s, 2 < re s → let F v := (-v) ^ k * E v * ((1 - s) * v).exp
    IntegrableOn F (Ioi 0) ∧ iteratedDeriv k Φ s = ∫ v in Ioi 0, F v := by
    induction' k with k ih <;> intro s hs; simp [integrableOn_laplace_of_abs_le m hC, *]
    obtain ⟨⟨ε, o, q⟩, n⟩ := exists_pos_mul_lt (sub_pos.2 hs) 2, (isOpen_re_gt _).mem_nhds hs
    have := hasDerivAt_integral_of_dominated_loc_of_deriv_le ((isOpen_re_gt _).mem_nhds
      (lt_tsub_iff_right.1 q)) (.mono n (ih · · |>.1.1)) (ih s hs).1 (by fun_prop) (.mono
      (self_mem_ae_restrict (by simp)) fun v u z j ↦ ?_) ((ih (ε + 2) (by simpa)).1.norm.div_const
      ε) (.of_forall fun v z _ ↦ ((hasDerivAt_mul_const _).cexp.const_mul _).comp_const_sub ..)
    · simpa [iteratedDeriv_succ, pow_succ, ← mul_assoc, mul_right_comm] using! this.imp id
        (·.congr_of_eventuallyEq (.mono n (ih · · |>.2)) |>.deriv)
    simp [abs_of_pos, le_div_iff₀, mul_assoc, *]
    grw [← j.out, lt_add_one (v * ε), add_one_le_exp, ← Real.exp_add]; bound
  filter_upwards [mem_atTop C, mem_atTop (tsum _)] with t c d
  use (by grw [hC · ·, c]), fun k ↦ (J k 4 (by norm_num)).rec fun i j ↦ (?_ : _ ∧ _)
  grw [← d,
    ← (summable_taylor_of_removable (1 + 3 + R) D (by simp; grind)).norm.le_tsum k (by bound)]
  norm_num [j, neg_pow (ofReal _), mul_assoc, integrable_const_mul_iff, IntegrableOn,
    mul_comm (ofReal _)] at i ⊢
  use mod_cast i.re, mod_cast by simp [field]; bound
```
