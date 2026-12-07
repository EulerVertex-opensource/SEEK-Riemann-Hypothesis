---
type: lemma
title: "The Laplace transform of the non-split prime error term in the class $1 \\bmod M$ is polar, with residues given by orders of $L$-function zeros"
status: draft
source:
  kind: note
depends_on: [grh_entire_l_ne_zero, grh_abs_lambda_sum_exp_le, grh_lambda_class_nonneg_and_abs_le, grh_l_series_has_sum_mul_von_mangoldt, grh_chi_k_eq_legendre_sym, lib_dirichlet_l_log_derivative, lib_dual_group_finite_abelian_order, grh_analytic_at_entire_l, grh_tendsto_sub_mul_log_deriv_entire_l, grh_quad_twist_apply, grh_quad_twist_ne_one, grh_laplace_pow, grh_integrable_on_laplace_of_abs_le]
uses_definitions: [grh_is_polar, grh_prime_error, grh_entire_l, grh_log_deriv_mean, grh_lambda_sum, grh_lambda_class]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "isPolar_primeError"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "69-111"
  statement_hash: "b1c288a00a7a"
  proof_hash: "e6d91b448879"
---

## Statement

**Setting.** Let $`d`$ be a prime with $`d\equiv 7\pmod 8`$, and let $`M\ge 1`$ be an integer with $`\gcd(M,d)=1`$. Write $`\varphi=\varphi(M)`$ for Euler's totient and $`\Lambda`$ for the von Mangoldt function. Let $`\psi(n)=\left(\frac{n}{d}\right)\in\{-1,0,1\}`$ be the Legendre symbol, so $`\psi(n)=0`$ exactly when $`d\mid n`$.

Every sum $`\sum_\xi`$ runs over the $`\varphi`$ complex Dirichlet characters $`\xi`$ modulo $`M`$. For such $`\xi`$, write $`\xi\psi`$ for the Dirichlet character modulo $`Md`$ with $`(\xi\psi)(n)=\xi(n)\psi(n)`$. All divisions in $`\mathbb C`$ or $`\mathbb R`$ use the convention $`a/0=0`$.

1. **Weights.** For $`n\in\mathbb N`$,

   $`\displaystyle \lambda(n)=\begin{cases}\Lambda(n)\,\bigl(1-\psi(n)\bigr), & n\equiv 1\pmod M,\\ 0, & \text{otherwise.}\end{cases}`$

2. **Partial sums.** For real $`t>0`$,

   $`\displaystyle S_0(t)=\sum_{1\le k\le t}\frac{\lambda(k)}{k},\qquad S_1(t)=\frac1t\sum_{1\le k\le t}\lambda(k).`$

3. **Completed $`L`$-functions.** Let $`\chi`$ be a Dirichlet character modulo $`N\ge1`$.

   - If $`\chi`$ is nontrivial, $`\widetilde L(\chi,s)=L(s,\chi)`$, which is entire.
   - If $`\chi=\chi_0`$ is trivial, $`\widetilde L(\chi_0,\cdot)`$ is the entire function with $`\widetilde L(\chi_0,s)=(s-1)L(s,\chi_0)`$ for $`s\ne1`$. Its value at $`1`$ is the limit, namely $`\prod_{p\mid N}(1-p^{-1})`$.

   Put $`\ell_\chi(s)=\widetilde L'(\chi,s)/\widetilde L(\chi,s)`$. This is $`0`$ wherever $`\widetilde L(\chi,s)=0`$.

4. **Mean logarithmic derivative.**

   $`\displaystyle G(s)=\frac1\varphi\Big(\sum_\xi\bigl(\ell_{\xi\psi}(s)-\ell_\xi(s)\bigr)-1\Big),\qquad \kappa=\mathrm{Re}G(1)\in\mathbb R .`$

5. **Error function.** Define $`E:\mathbb R\to\mathbb R`$ by

   $`\displaystyle E(v)=S_0(e^v)-S_1(e^v)-\frac{v}{\varphi}-\kappa .`$

   This is the prime error function $`R_{d,M}`$ evaluated at $`x=e^v`$, where $`\log x=v`$.

6. **Order.** For an entire $`f`$ and $`s\in\mathbb C`$, $`\mathrm{ord}_s f\in\mathbb N`$ is the order of vanishing of $`f`$ at $`s`$. It is $`0`$ if $`f(s)\neq0`$. It is also set to $`0`$ if $`f\equiv0`$ near $`s`$, which never happens here.

7. **Residue function.**

   $`\displaystyle r(s)=\frac{\sum_\xi\bigl(\mathrm{ord}_s\widetilde L(\xi,\cdot)-\mathrm{ord}_s\widetilde L(\xi\psi,\cdot)\bigr)}{\varphi\; s\,(1-s)} .`$

   The integer differences are taken in $`\mathbb C`$. By the convention $`a/0=0`$, $`r(0)=r(1)=0`$.

**Theorem.** Assume $`d`$ is prime, $`d\equiv7\pmod8`$, $`M\ge1`$ and $`\gcd(M,d)=1`$. Then $`E`$ is Borel measurable. Moreover, there exist $`C\in\mathbb R`$ and $`\Phi:\mathbb C\to\mathbb C`$ such that all of the following hold:

- (i) $`\Phi`$ is meromorphic at every point of $`\mathbb C`$.
- (ii) For every real $`v\ge0`$, $`|E(v)|\le C\,e^{v}`$.
- (iii) For every $`s\in\mathbb C`$ with $`\mathrm{Re}s>2`$, with the Lebesgue (Bochner) integral,

  $`\displaystyle \Phi(s)=\int_{(0,\infty)}E(v)\,e^{(1-s)v}\,dv .`$
- (iv) The function $`s\mapsto(s-1)\Phi(s)`$ is complex-analytic at every point of $`\{s:\mathrm{Re}s\ge1\}`$.
- (v) For every $`\rho\in\mathbb C`$ with $`\mathrm{Re}\rho>0`$, $`(z-\rho)\Phi(z)\to r(\rho)`$ as $`z\to\rho`$ with $`z\ne\rho`$.

The quantifier order is: measurability of $`E`$, and $`\exists C\in\mathbb R\ \exists\Phi`$ with (i)–(v). This gives the condition $`\mathrm{is\,polar}(E,r)`$ in [Definition A.12](../definitions/grh_is_polar.md).

*Remark.* Multiplying $`\widetilde L(\chi_0,\cdot)`$ by a nonzero constant changes none of $`\ell_\chi`$, $`G`$, $`\kappa`$, $`E`$ or $`r`$. So the statement depends only on the normalisation in item 3 up to such a constant.

## Proof

Throughout, $`\varphi=\varphi(M)\ge1`$.

**Step 0 (analytic inputs and normalisation).** The piecewise function in item 3 is the regularised Dirichlet $`L`$-function of [Definition A.76](../definitions/grh_entire_l.md). It is analytic at every point by [Analyticity of the modified Dirichlet L-function](grh_analytic_at_entire_l.md), hence entire. Continuity at $`1`$ identifies the limit of $`(s-1)L(s,\chi_0)`$ as the prime product in the principal branch. Nonvanishing on $`\mathrm{Re}s\ge1`$ by [Lemma A.5](grh_entire_l_ne_zero.md) and the identity theorem exclude vanishing identically on a neighbourhood of any point. The logarithmic derivative $`\ell_\chi`$ is therefore meromorphic and is analytic near each point of $`\mathrm{Re}s\ge1`$.

With the logarithmic derivative as defined in [Lemma A.7](grh_tendsto_sub_mul_log_deriv_entire_l.md), that lemma gives, at every $`\rho\in\mathbb C`$,

```math
\lim_{\substack{z\to\rho\\ z\ne\rho}}(z-\rho)\ell_\chi(z)
=\mathrm{ord}_\rho\widetilde L(\chi,\cdot).
```

For $`\mathrm{Re}s>1`$, [Lemma A.6](grh_l_series_has_sum_mul_von_mangoldt.md) gives the convergent von Mangoldt series in the normalisation of item 3:

```math
\sum_{n\ge1}\chi(n)\Lambda(n)n^{-s}
=\frac{\mathbf 1_{\{\chi=\chi_0\}}}{s-1}-\ell_\chi(s).
```

In the nonprincipal branch, $`\widetilde L(\chi,\cdot)=L(\cdot,\chi)`$ by definition. In the principal branch, the classical logarithmic-derivative formula for Dirichlet $`L`$-functions [Davenport, *Multiplicative Number Theory*, §14, p. 88] gives $`\sum_{n\ge1}\chi_0(n)\Lambda(n)n^{-s}=-L'(s,\chi_0)/L(s,\chi_0)`$. Comparing with the displayed identity yields

```math
\ell_{\chi_0}(s)=\frac1{s-1}+\frac{L'(s,\chi_0)}{L(s,\chi_0)}
\qquad(\mathrm{Re}s>1).
```

This equals the logarithmic derivative of $`(s-1)L(s,\chi_0)`$. Both completions are nonzero on the half-plane, so their quotient has derivative zero there. The logarithmic-derivative formula thus determines the principal completion up to a nonzero constant on $`\mathrm{Re}s>1`$, and the identity theorem gives the same equality between their entire extensions on $`\mathbb C`$. Item 3 fixes the constant by prescribing the value at $`1`$.

To verify the normalisation remark, fix a modulus $`N\ge1`$ and write $`f=\widetilde L(\chi_0,\cdot)`$ and $`f_c=cf`$ for $`c\in\mathbb C\setminus\{0\}`$. The nonprincipal branches are held fixed. The function $`f_c`$ is entire and $`f_c'=cf'`$ by linearity. The derivative identity also holds with the convention of assigning derivative zero where differentiability fails, used in [Definitions A.701](../definitions/grh_log_deriv_mean.md) and [A.703](../definitions/grh_prime_error.md), since differentiability is equivalent for $`f`$ and $`f_c=c f`$. At any $`s`$ with $`f(s)=0`$, both logarithmic derivatives are zero by the convention $`a/0=0`$. At every other point,

```math
\frac{f_c'(s)}{f_c(s)}=\frac{cf'(s)}{cf(s)}=\frac{f'(s)}{f(s)}.
```

Hence every $`\ell_\chi`$ is unchanged pointwise. The argument applies with a separate nonzero constant $`c_N`$ for each modulus. The character set and totient are fixed, so item 4 gives the same $`G(s)`$ and $`\kappa=\mathrm{Re}G(1)`$. The weighted sums in items 1 and 2 are independent of the completions, so item 5 gives the same $`E(v)`$ for every $`v\in\mathbb R`$.

The orders in the nonprincipal branches are unchanged. In the principal branch, $`f`$ and $`f_c`$ vanish identically near a point simultaneously, in which case both orders are zero by item 6. Otherwise, at any $`s`$ the Taylor coefficients of $`f_c`$ are $`c`$ times those of $`f`$, so the first nonzero coefficient has the same index and $`\mathrm{ord}_s f_c=\mathrm{ord}_s f`$. Item 7 therefore gives the same $`r(s)`$ at every $`s`$, including $`s=0,1`$ by the division convention. Since $`E`$ and $`r`$ are unchanged, the assertions of Borel measurability and $`\mathrm{is\,polar}(E,r)`$ are invariant under this rescaling.

Since $`d\equiv7\pmod8`$, we have $`d\ne2`$. The twist is a Dirichlet character modulo $`Md`$, with $`(\xi\psi)(n)=\xi(n)\psi(n)`$ on the residue class of $`n`$ by [Lemma A.1](grh_quad_twist_apply.md). This determines the character since every residue class has an integer representative. Coprimality and $`d\ne2`$ imply that $`\xi\psi`$ is nonprincipal by [Lemma A.2](grh_quad_twist_ne_one.md). The Legendre-symbol identification in [Lemma A.74](grh_chi_k_eq_legendre_sym.md) and the bounds in [Lemmas A.698](grh_lambda_class_nonneg_and_abs_le.md) and [A.700](grh_abs_lambda_sum_exp_le.md) give $`0\le\lambda(n)\le2n`$ and $`|S_j(e^v)|\le2e^v`$ for $`j=0,1`$.

**Step 1 (measurability).** The map $`t\mapsto\lfloor t\rfloor_+=\max(\lfloor t\rfloor,0)`$ is monotone and Borel measurable, and every function on the discrete space $`\mathbb N`$ is Borel measurable. Hence the finite sums with upper bound $`\lfloor t\rfloor_+`$ are Borel measurable. Composition with $`\exp`$, multiplication by $`e^{-jv}`$ and subtraction of the continuous terms show that $`S_j(e^v)`$ and $`E(v)`$ are Borel measurable.

**Step 2 (growth).** Since $`\varphi\ge1`$, for $`v\ge0`$ we have $`0\le v/\varphi\le v\le e^v-1`$. Thus

```math
|E(v)|\le 4e^v+(e^v-1)+|\kappa|e^v\le (|\kappa|+5)e^v.
```

Take $`C=|\kappa|+5`$.

**Step 3 (meromorphic witness).** Set $`g(s)=G(s)/s-\kappa`$ using the stated division convention. Away from $`0,1`$ and the zeros of the finitely many completed $`L`$-functions in $`G`$, put

```math
\Phi(s)=\frac{g(s)}{s-1}.
```

The excluded points are isolated, since each completed function is entire and nonzero at $`1`$. Near each excluded point the expression is a finite sum of quotients of holomorphic functions whose denominators are nonzero on a punctured neighbourhood. Local factorisation gives at most poles. Fill each removable point with its analytic value and assign $`0`$ at each pole, where meromorphicity is determined on the punctured neighbourhood. This gives (i).

**Step 4 (Dirichlet series of $`\lambda`$).** Put $`U=(\mathbb Z/M\mathbb Z)^\times`$. By the decomposition of a finite abelian group into cyclic factors, a complex character of $`U`$ is determined by a choice of an $`m`$-th root of unity for a generator of each factor of order $`m`$. Thus there are $`|U|=\varphi`$ characters, including when $`U`$ is trivial [Serre, *A Course in Arithmetic*, Ch. VI, §1, no. 1.1, Def. 1 and Prop. 2, pp. 61–62]. If $`u\ne1`$ in $`U`$, some cyclic component is nonidentity. Sending its generator to a primitive root of unity and the other generators to $`1`$ gives a character $`\eta`$ with $`\eta(u)\ne1`$. Multiplication by $`\eta`$ permutes the characters, hence $`\sum_\xi\xi(u)=\eta(u)\sum_\xi\xi(u)`$ and the sum is zero. At $`u=1`$ it equals $`\varphi`$. On nonunits all Dirichlet characters vanish. Therefore

```math
\lambda(n)=\frac1\varphi\sum_\xi\bigl(\xi(n)-(\xi\psi)(n)\bigr)\Lambda(n).
```

For $`\mathrm{Re}s>1`$, apply the von Mangoldt series identity to this finite sum. Exactly one $`\xi`$ is principal and all $`\xi\psi`$ are nonprincipal, so

```math
\begin{aligned}
D(s):=\sum_{n\ge1}\lambda(n)n^{-s}
&=\frac1\varphi\left(\frac1{s-1}+\sum_\xi\bigl(\ell_{\xi\psi}(s)-\ell_\xi(s)\bigr)\right)\\
&=G(s)+\frac{s}{\varphi(s-1)}.
\end{aligned}
```

**Step 5 (transforms of $`S_0`$ and $`S_1`$).** Fix $`\sigma=\mathrm{Re}s>2`$. For $`j=0,1`$ and $`v>0`$,

```math
S_j(e^v)e^{(1-s)v}
=\sum_{n\ge1}\mathbf 1_{\{v\ge\log n\}}\lambda(n)n^{j-1}e^{-(s+j-1)v}.
```

The sum of the integrals of the absolute values of these terms is

```math
\frac1{\sigma+j-1}\sum_{n\ge1}\lambda(n)n^{-\sigma}
\le\frac{2}{\sigma+j-1}\sum_{n\ge1}n^{1-\sigma}<\infty.
```

Consequently the sum can be integrated term by term. Integrating the exponential from $`\log n`$ to infinity gives $`n^{-(s+j-1)}/(s+j-1)`$. Hence

```math
I_j:=\int_0^\infty S_j(e^v)e^{(1-s)v}\,dv
=\frac{D(s)}{s+j-1}.
```

**Step 6 (transform of $`E`$).** The two remaining terms are absolutely integrable after multiplication by $`e^{(1-s)v}`$ because $`\mathrm{Re}(s-1)>0`$. The Laplace integrals with powers $`0`$ and $`1`$ in [Lemma A.4](grh_laplace_pow.md) give

```math
\begin{aligned}
\int_0^\infty E(v)e^{(1-s)v}\,dv
&=I_0-I_1-\frac1{\varphi(s-1)^2}-\frac{\kappa}{s-1}\\
&=\frac{D(s)}{s(s-1)}-\frac1{\varphi(s-1)^2}-\frac{\kappa}{s-1}\\
&=\frac{G(s)/s-\kappa}{s-1}
=\Phi(s).
\end{aligned}
```

The third equality uses Step 4. This is (iii).

**Steps 7–9 (analyticity of the product).** The logarithmic derivatives in $`G`$ are analytic at every $`s`$ with $`\mathrm{Re}s\ge1`$, and division by $`s`$ preserves analyticity there. Thus $`g`$ is analytic at all such points. By analyticity at $`1`$ and at each real $`x>1`$, the restriction $`x\mapsto\mathrm{Im}g(x)`$ is real analytic on an open real interval containing $`[1,\infty)`$. For real $`x>2`$, Step 6 gives

```math
g(x)=(x-1)\int_0^\infty E(v)e^{(1-x)v}\,dv\in\mathbb R.
```

The real-analytic identity theorem gives $`\mathrm{Im}g(1)=0`$. Also $`\mathrm{Re}g(1)=\mathrm{Re}G(1)-\kappa=0`$. Thus $`g(1)=0`$, so the singularity of $`g(s)/(s-1)`$ at $`1`$ is removable, with $`\Phi(1)=g'(1)`$. The pointwise equality $`(s-1)\Phi(s)=g(s)`$ holds on a neighbourhood of every point of $`\mathrm{Re}s\ge1`$, including at $`1`$, where both sides vanish. This proves (iv).

**Step 10 (residues).** Let $`\mathrm{Re}\rho>0`$. At $`\rho=1`$, the product just established tends to $`g(1)=0=r(1)`$. If $`\rho\ne1`$, a sufficiently small punctured neighbourhood of $`\rho`$ avoids $`0,1`$ and every zero of the completed functions except possibly $`\rho`$ itself. There $`(z-\rho)\Phi(z)`$ equals

```math
\frac{\sum_\xi\bigl((z-\rho)\ell_{\xi\psi}(z)-(z-\rho)\ell_\xi(z)\bigr)-(z-\rho)}
{\varphi z(z-1)}
-\frac{(z-\rho)\kappa}{z-1}.
```

By the vanishing-order limits, this tends to

```math
\frac{\sum_\xi\bigl(\mathrm{ord}_\rho\widetilde L(\xi\psi,\cdot)-\mathrm{ord}_\rho\widetilde L(\xi,\cdot)\bigr)}
{\varphi\rho(\rho-1)}
=r(\rho).
```

This proves (v) and completes the proof of the polar condition. $`\blacksquare`$

*Results from the literature on which this result depends:* Logarithmic derivative of a Dirichlet L-function [Davenport, *Multiplicative Number Theory*, §14, p. 88]; Order of the dual of a finite abelian group [Serre, *A Course in Arithmetic*, Ch. VI, §1, no. 1.1, Def. 1 and Prop. 2, pp. 61–62].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L69-L111)

```lean
lemma isPolar_primeError (hd : d % 8 = 7) (h : M.Coprime d) : IsPolar (primeError d M ·.exp) fun s ↦
    (∑ ξ, (analyticOrderNatAt (@entireL M _ ξ) s - analyticOrderNatAt (entireL (quadTwist ξ d))
  s : ℂ)) / φ M / (s * (1 - s)) := by
  let κ := (logDerivMean d M 1).re
  have A : AnalyticOnNhd ℂ (fun s ↦ logDerivMean d M s / s - κ) {s | 1 ≤ s.re} := fun _ _ ↦ by
    fun_prop (disch := grind [entireL_ne_zero, zero_re]) [logDerivMean, logDeriv]
  refine ⟨by fun_prop [primeError, lambdaSum], |κ| + 5, fun s ↦ (logDerivMean d M s / s - κ) /
    (s - 1), fun _ ↦ by fun_prop [logDerivMean], fun v a ↦ (abs_sub ..).trans ?_, ?q,
  -- real on `(2, ∞)`, hence at `1`
  have := @ext _ 0 (by simp [κ]) ((A.mono (by aesop)
    ).im_ofReal.eqOn_zero_of_preconnected_of_eventuallyEq_zero isPreconnected_Ici (by simp) (.mono
    (lt_mem_nhds (lt_add_one _)) fun x u ↦ congr(im $((div_eq_iff (by aesop)).1 (?q x u))).trans
    (by norm_cast)) (le_refl (1 : ℝ)))
  ⟨?B, fun ρ _ ↦ have I := (@continuousWithinAt_id _ _ {ρ}ᶜ ρ).sub_const
    if e : 1 = ρ then e ▸ .trans_eq (tendsto_inf_left (?B 1 (by simp)).continuousAt) (by simp) else
    by convert ((((((tendsto_finsetSum ⊤ fun ξ _ ↦ (tendsto_sub_mul_logDeriv_entireL (@quadTwist M ξ
      d _)).2.sub (tendsto_sub_mul_logDeriv_entireL ξ).2).sub (I ρ)).div_const (φ M)).div
      (I 0) ?_).sub ((I ρ).mul_const ↑κ)).div
      (I 1) ?_) using 2 <;> simp [logDerivMean, ← mul_sum] <;> grind [zero_re]⟩⟩
  grw [abs_sub, v.log_exp, ← @NeZero.one_le (φ _), add_mul,
    ← le_mul_of_one_le_right] <;> grind [add_one_le_exp, abs_lambdaSum_exp_le]
  intro s u
  have L := @laplace_pow (s - 1) (by simp [u.trans'])
  have e r : (s + r - 1) * ∫ v in _, lambdaSum d M r (rexp v) * (v - s * v).exp = _ := .trans (by
    congr 1; convert integral_comp_exp_Ioi _ 0 <;> simp [lambdaSum, field, cpow_add, cpow_neg,
      le_of_lt,
    Complex.exp_sub, cpow_def _ s, Complex.log_exp, mul_comm s, pi_pos]) ((@LSeries_eq_mul_integral'
    _ (1 + r) (by bound) _ (by simp; bound) (.of_bound 2 (.mono (Ioi_mem_atTop 0) fun n _ ↦ by
    simpa [lambdaSum, *, div_le_iff₀, abs_div, rpow_add, field, lambdaClass_nonneg_and_abs_le,
      Real.exp_log, abs_of_nonneg] using abs_lambdaSum_exp_le d M r (.log n)))).symm.trans
    (((LSeriesHasSum.sum (S := ⊤) fun ξ _ ↦ (@LSeriesHasSum_mul_vonMangoldt M ξ _ s (by bound)).sub
    (LSeriesHasSum_mul_vonMangoldt (quadTwist ξ d) (by bound))).div_const (φ M)).congr_fun
    fun n ↦ by by_cases n = 0 <;> simp [*, cpow_sub, field, cpow_add, lambdaClass,
    chiK_eq_legendreSym, residueClass_apply, mod_cast (quadTwist_apply · d n), ← sum_mul]).tsum_eq)
  obtain := L 0, L 1, Integrable.of_integral_ne_zero ((L 0).trans_ne (by aesop)),
    Integrable.of_integral_ne_zero ((L 1).trans_ne (by aesop)),
    fun r ↦ integrableOn_laplace_of_abs_le
    (by fun_prop [lambdaSum]) (fun v _ ↦ abs_lambdaSum_exp_le d M r _) u
  simp [primeError, κ, IntegrableOn, sub_mul, div_eq_inv_mul, logDerivMean, mul_assoc,
    quadTwist_ne_one _ d (by lia) h] at *
  simp (disch := fun_prop) [integral_sub, *]
  linear_combination (norm := field (disch := grind [zero_re, one_re])) e 1 / s - e 0 / (s - 1)
  grind [ofReal_one]
```
