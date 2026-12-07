---
type: lemma
title: "A one-sided bound on the prime error for primes d in a unit class a mod M (all d ≡ 7 mod 8) gives a zero-free half-plane Re s > β for every Dirichlet L-function mod M"
status: draft
source:
  kind: note
depends_on: [grh_exists_entire_l_quad_twist_ne_zero, grh_entire_l_ne_zero, grh_is_polar_prime_error, grh_analytic_at_entire_l, grh_chi_k_eq_legendre_sym, grh_quad_twist_apply]
uses_definitions: [grh_prime_error, grh_entire_l, grh_log_deriv_mean, grh_lambda_class, grh_is_polar]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "entireL_ne_zero_of_primeError_le"
  module: "New.Endgame.OneSidedCriterion"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/OneSidedCriterion.lean"
  lines: "28-36"
  statement_hash: "53e7f1fb60c0"
  proof_hash: "595132816fe9"
---

## Statement

**Types and notation.** $`M\in\mathbb N`$ with $`M\neq0`$. $`a\in\mathbb Z/M\mathbb Z`$. $`\beta\in\mathbb R`$ (forced by $`\beta<\mathrm{Re}\rho`$). $`\rho\in\mathbb C`$. $`\chi`$ is a Dirichlet character $`\mathbb Z/M\mathbb Z\to\mathbb C`$. $`\varphi`$ is Euler's totient. $`\mathrm{Primes}=\{p\in\mathbb N: p \text{ prime}\}`$. For $`d\in\mathrm{Primes}`$, "$`d=a`$" means $`(d \bmod M)=a`$ in $`\mathbb Z/M\mathbb Z`$.

For a Dirichlet character $`\psi`$ of modulus $`N\neq0`$, the entire completion of its $`L`$-function is the entire function $`L^*(\cdot,\psi)`$. It equals the Dirichlet $`L`$-function $`L(s,\psi)`$ if $`\psi\neq1`$. If $`\psi=1`$ it is $`(s-1)L(s,1_N)`$, extended by $`\prod_{p\mid N}(1-1/p)`$ at $`s=1`$.

For a prime $`d`$ and $`\xi`$ mod $`M`$, $`\mathrm{quad\,twist}(\xi,d)`$ is $`\xi\chi_d`$. Concretely it is the product of $`\xi`$ (lifted to modulus $`Md`$) and the quadratic character $`\chi_d`$ modulo the prime $`d`$ (a character of modulus $`d`$, lifted to modulus $`Md`$ and viewed in $`\mathbb C`$). Thus $`\xi\chi_d`$ is a character of modulus $`Md`$. Only the stated properties of the twist are used below.

For $`s\in\mathbb C`$ let $`\Delta_{d}^{M}(s)`$ be the mean difference of logarithmic derivatives under quadratic twisting, $`\Delta_{d}^{M}(s)=\frac1{\varphi(M)}\Big(\sum_{\xi \bmod M}\big(\tfrac{(L^*)'}{L^*}(s,\xi\chi_d)-\tfrac{(L^*)'}{L^*}(s,\xi)\big)-1\Big)`$, where $`\tfrac{f'}{f}`$ denotes the derivative of $`f`$ divided by $`f`$.

For $`r\in\mathbb N`$ and $`y\in\mathbb R`$ put $`\Lambda_r(y)=\Big(\sum_{1\le k\le\lfloor y\rfloor}\frac{\lambda_{d,M}(k)}{k}\,k^{r}\Big)\big/y^{r}`$ (natural-number powers, with $`0^0=1`$). Here $`\lambda_{d,M}`$, the von Mangoldt function restricted to $`1\bmod M`$ and weighted by one minus the quadratic character modulo $`d`$, is a real-valued function on $`\mathbb N`$. Its definition is not needed below.

For real $`x`$ put

```math
{R^{\mathrm{prime}}}_d^M(x)=\Lambda_0(x)-\Lambda_1(x)-\frac{\log x}{\varphi(M)}-\mathrm{Re}\,\Delta_d^M(1).
```

Only large $`x>0`$ matter below, because the hypothesis is an "eventually" statement, so the conventions for $`\log`$, real powers and division by zero at $`x\le0`$ play no role.

**Theorem.** Let $`M\ne0`$, $`a\in\mathbb Z/M\mathbb Z`$, $`\beta\in\mathbb R`$. Assume

1. $`\tfrac12<\beta`$;
2. $`a`$ is a unit of $`\mathbb Z/M\mathbb Z`$;
3. for every prime $`d`$ with $`d=a`$: (i) $`d\equiv7\pmod8`$ and $`\gcd(M,d)=1`$, and (ii) there is $`X_d\in\mathbb R`$ with $`{R^{\mathrm{prime}}}_d^M(x)\le x^{\beta-1}`$ for all real $`x\ge X_d`$.

Then for every $`\rho\in\mathbb C`$ with $`\beta<\mathrm{Re}\rho`$ and every Dirichlet character $`\chi`$ mod $`M`$,

```math
L^*(\rho,\chi)\neq0 .
```

## Proof

**Step 0 (reduction).** Fix $`\rho`$ with $`\mathrm{Re}\rho>\beta`$ and a Dirichlet character $`\chi`$ modulo $`M`$. Put $`y=|\mathrm{Im}\rho|`$. If $`\mathrm{Re}\rho\ge1`$, [Lemma A.5](grh_entire_l_ne_zero.md) gives $`L^*(\rho,\chi)\ne0`$. Hence assume $`1/2<\beta<\mathrm{Re}\rho<1`$, so $`\rho\ne0,1`$.

**Step 1 (choice of $`d`$).** Since $`M\ge1`$, $`a`$ is a unit, and every prime in its residue class satisfies the congruence and coprimality conditions of hypothesis 3(i), [Lemma A.11](grh_exists_entire_l_quad_twist_ne_zero.md) with $`N=M`$ gives a prime $`d`$ in that class such that

```math
(\mathrm Z)\qquad L^*(s,\xi\chi_d)\ne0
\qquad(\xi\bmod M,\ \mathrm{Re}s\ge\beta,\ |\mathrm{Im}s|\le y).
```

The pole-removed function in that lemma has the same normalization as $`L^*`$ by [Definition A.76](../definitions/grh_entire_l.md). Fix this $`d`$. Hypothesis 3 gives $`d\equiv7\pmod8`$, $`\gcd(M,d)=1`$, and the eventual upper bound for its prime error.

Write $`n_\xi(s)`$ and $`n'_\xi(s)`$ for the vanishing orders of $`L^*(\cdot,\xi)`$ and $`L^*(\cdot,\xi\chi_d)`$ at $`s`$. For any character $`\psi`$ of positive modulus, $`L^*(\cdot,\psi)`$ is entire by [Analyticity of the modified Dirichlet L-function](grh_analytic_at_entire_l.md) and is nonzero at $`2`$ by [Lemma A.5](grh_entire_l_ne_zero.md). The identity theorem excludes an identically zero germ. Thus at each $`s`$ there is a local factorization $`L^*(z,\psi)=(z-s)^m g(z)`$ with $`m`$ a nonnegative integer, $`g`$ analytic, and $`g(s)\ne0`$. In particular,

```math
\mathrm{ord}_s L^*(\cdot,\psi)=0
\quad\Longleftrightarrow\quad L^*(s,\psi)\ne0.
```

Both $`M`$ and $`Md`$ are positive. By $`(\mathrm Z)`$, $`n'_\xi(s)=0`$ throughout the indicated region. By [Lemma A.5](grh_entire_l_ne_zero.md), both orders vanish when $`\mathrm{Re}s\ge1`$.

**Step 2 (polar transform).** Set $`E(v)={R^{\mathrm{prime}}}_d^M(e^v)`$. This is the error in [Lemma A.705](grh_is_polar_prime_error.md). Indeed, its weight is $`\lambda_{d,M}`$ by the quadratic character identification in [Lemma A.74](grh_chi_k_eq_legendre_sym.md). For $`x=e^v>0`$, the sums $`\Lambda_0(x)`$ and $`\Lambda_1(x)`$ equal its $`S_0(x)`$ and $`S_1(x)`$, respectively, since $`k^0=1`$ and $`k^1/k=1`$ for $`k\ge1`$. Its character $`\xi\psi`$ is the twist $`\xi\chi_d`$ by the evaluation formula in [Lemma A.1](grh_quad_twist_apply.md), so its mean logarithmic derivative at $`1`$ is $`\Delta_d^M(1)`$. Finally $`\log(e^v)=v`$.

The congruence and coprimality conditions allow us to apply [Lemma A.705](grh_is_polar_prime_error.md). It gives measurability of $`E`$, a constant $`C\ge0`$, and a meromorphic function $`\Phi`$ on $`\mathbb C`$ such that

```math
|E(v)|\le Ce^v\quad(v\ge0),\qquad
\Phi(s)=\int_0^\infty E(v)e^{(1-s)v}\,dv
\quad(\mathrm{Re}s>2).
```

The function $`(s-1)\Phi(s)`$ is analytic at every point with $`\mathrm{Re}s\ge1`$. Also, for $`\mathrm{Re}w>0`$,

```math
\lim_{\substack{z\to w\\z\ne w}}(z-w)\Phi(z)=r(w),\qquad
r(s)=\frac{\sum_{\xi\bmod M}\bigl(n_\xi(s)-n'_\xi(s)\bigr)}
{\varphi(M)s(1-s)}.
```

The orders are cast to $`\mathbb C`$ before subtraction, and the convention for division by zero gives $`r(1)=0`$.

At any point $`w`$, meromorphicity gives a punctured disc on which $`\Phi`$ is analytic. There it is either identically zero or has the form $`(z-w)^j h(z)`$ for an integer $`j`$ and an analytic $`h`$ with $`h(w)\ne0`$, by factoring the first nonzero Taylor term after clearing the pole. Consequently, if $`(z-w)\Phi(z)\to0`$, then $`\Phi`$ agrees on the punctured disc with an analytic function on the full disc. In the nonzero case the limit forces $`j\ge0`$.

Choose $`v_0\ge0`$ with $`e^{v_0}\ge X_d`$. The eventual bound gives

```math
E(v)\le e^{(\beta-1)v}\qquad(v\ge v_0).
```

**Step 3 (sign on the real axis).** For real $`\sigma>\beta`$, we have $`r(\sigma)\ge0`$.
- If $`\sigma>1`$, both orders vanish, so $`r(\sigma)=0`$.
- If $`\sigma=1`$, then $`r(1)=0`$ by the quotient convention.
- If $`\beta<\sigma<1`$, then $`n'_\xi(\sigma)=0`$ by $`(\mathrm Z)`$, while each $`n_\xi(\sigma)\ge0`$ and $`\varphi(M)\sigma(1-\sigma)>0`$.

**Step 4 (Laplace transform).** Let $`G(v)=e^{(\beta-1)v}-E(v)`$. On $`[v_0,\infty)`$ it is measurable and satisfies $`0\le G(v)\le(1+C)e^v`$, using $`\beta<1`$ and $`v_0\ge0`$. For real $`\sigma`$ define

```math
I(\sigma)=\int_{v_0}^\infty G(v)e^{(1-\sigma)v}\,dv,\qquad
\sigma_c=\inf\{\sigma\in\mathbb R:I(\sigma)<\infty\}.
```

The function $`I`$ is nonincreasing because $`v\ge0`$, and $`I(\sigma)<\infty`$ for $`\sigma>2`$. Thus $`\sigma_c\in[-\infty,2]`$, and $`I(\sigma)<\infty`$ for every real $`\sigma>\sigma_c`$ by the infimum property and monotonicity. For $`\mathrm{Re}s>\sigma_c`$ let

```math
H(s)=\int_{v_0}^\infty G(v)e^{(1-s)v}\,dv.
```

The absolute integral is $`I(\mathrm{Re}s)`$. Let $`Q`$ be any nonempty compact subset of this half-plane, put $`m=\min_{s\in Q}\mathrm{Re}s`$, and choose a real $`\tau`$ with $`\sigma_c<\tau<m`$, including when $`\sigma_c=-\infty`$. For every integer $`k\ge0`$ and $`s\in Q`$,

```math
\bigl|G(v)(-v)^k e^{(1-s)v}\bigr|
\le \left(\sup_{u\ge v_0}u^k e^{-(m-\tau)u}\right)G(v)e^{(1-\tau)v}
\qquad(v\ge v_0).
```

The supremum is finite since $`m-\tau>0`$, and the integral of the last factor is $`I(\tau)<\infty`$. Take $`Q`$ to be a closed disc about any point of the half-plane. The bound for order $`k+1`$ also bounds difference quotients of the order-$`k`$ integrands along line segments in the disc. Dominated convergence therefore gives complex differentiability under the integral at each order. Hence $`H`$ is analytic there and

```math
H^{(k)}(s)=\int_{v_0}^\infty G(v)(-v)^k e^{(1-s)v}\,dv.
```

Define

```math
P(s)=\int_0^{v_0} E(v)e^{(1-s)v}\,dv,\qquad
K(s)=\frac{e^{(\beta-s)v_0}}{s-\beta}+P(s)-\Phi(s).
```

The finite interval and the bound $`|E(v)|\le Ce^{v_0}`$ give integrable local bounds for every derivative of the integrand of $`P`$, so $`P`$ is entire and $`K`$ is meromorphic. For $`\mathrm{Re}s>2`$, splitting the integral for $`\Phi`$ at $`v_0`$ and integrating $`e^{(\beta-s)v}`$ on the tail gives $`K(s)=H(s)`$. The meromorphic identity theorem on the connected set $`U=\{s:\mathrm{Re}s>\max(\sigma_c,\beta)\}`$ then gives equality on a punctured neighbourhood of every point of $`U`$ and at all points there where $`K`$ is analytic.

**Step 4b (Landau's argument).** Suppose $`\sigma_c`$ is finite. If an analytic function on $`D(\sigma_c,\delta)`$ agreed with $`H`$ on its intersection with $`\{\mathrm{Re}s>\sigma_c\}`$, they would glue to an analytic function $`\widetilde H`$ on the union. Put $`\sigma_1=\sigma_c+\delta/2`$. The disc $`D(\sigma_1,3\delta/4)`$ is contained in this union. Indeed, if $`z=\sigma_c-a+ib`$ is in the disc with $`a\ge0`$, then $`(a+\delta/2)^2+b^2<(3\delta/4)^2`$, which implies $`a^2+b^2<\delta^2`$. Choose a real $`s_*`$ with $`\delta/2<\sigma_1-s_*<3\delta/4`$. Then $`s_*<\sigma_c`$, and the Taylor series at $`\sigma_1`$ gives

```math
\widetilde H(s_*)=
\sum_{k=0}^\infty \frac{(\sigma_1-s_*)^k}{k!}
\int_{v_0}^\infty G(v)v^k e^{(1-\sigma_1)v}\,dv.
```

The terms under the integrals are nonnegative. By monotone convergence and the exponential series, the right-hand side is $`I(s_*)`$. The Taylor series has a finite value, which contradicts $`s_*<\sigma_c`$. Thus there is no such analytic extension across a finite $`\sigma_c`$.

**Step 5 (vanishing of $`r`$).** Suppose $`\sigma_c>\beta`$. Then $`\sigma_c`$ is finite and positive. If $`r(\sigma_c)=0`$, the punctured-disc argument from Step 2 extends the germ of $`\Phi`$ analytically across $`\sigma_c`$. Taking a disc that excludes $`\beta`$, the formula for $`K`$ gives an analytic function on that disc agreeing with $`H`$ on its intersection with $`\{\mathrm{Re}s>\sigma_c\}`$. This contradicts Step 4b. Thus $`r(\sigma_c)>0`$ by Step 3. As real $`\sigma\downarrow\sigma_c`$ from the right,

```math
(\sigma-\sigma_c)\mathrm{Re}\Phi(\sigma)\longrightarrow r(\sigma_c)>0.
```

Therefore $`\mathrm{Re}\Phi(\sigma)\to+\infty`$. The other two terms of $`K`$ stay bounded near $`\sigma_c`$, so $`\mathrm{Re}K(\sigma)\to-\infty`$. But for real $`\sigma>\sigma_c`$ sufficiently close to $`\sigma_c`$, $`K`$ is analytic there and $`K(\sigma)=H(\sigma)=I(\sigma)\ge0`$. This contradiction proves $`\sigma_c\le\beta`$.

For any $`w`$ with $`\mathrm{Re}w>\beta`$, the identity in Step 4 expresses $`\Phi(z)`$ on a punctured neighbourhood of $`w`$ as $`e^{(\beta-z)v_0}/(z-\beta)+P(z)-H(z)`$, which is analytic at $`w`$. Hence $`(z-w)\Phi(z)\to0`$. Since $`\mathrm{Re}w>0`$, the polar limit in Step 2 yields $`r(w)=0`$.

**Step 6 (conclusion).** Apply Step 5 at $`w=\rho`$. The denominator $`\varphi(M)\rho(1-\rho)`$ is nonzero, so the sum of differences of orders at $`\rho`$ is zero. By $`(\mathrm Z)`$, each $`n'_\xi(\rho)=0`$. Thus $`\sum_{\xi\bmod M}n_\xi(\rho)=0`$. Every term is a nonnegative integer, so $`n_\chi(\rho)=0`$. The order-zero equivalence in Step 1 gives $`L^*(\rho,\chi)\ne0`$. $`\blacksquare`$

**Summary of the steps.** The case split on the hypothesis $`\mathrm{Re}\rho\ge1`$ of [Lemma A.5](grh_entire_l_ne_zero.md) for $`\chi`$ is Step 0. [Lemma A.11](grh_exists_entire_l_quad_twist_ne_zero.md) applied with $`|\mathrm{Im}\rho|`$ is Step 1. [Lemma A.705](grh_is_polar_prime_error.md) is Step 2. The split $`\sigma\le1`$ or $`1\le\sigma`$ is Step 3. The limit $`e^v\to\infty`$ as $`v\to+\infty`$, with the identity $`(e^v)^{\beta-1}=e^{(\beta-1)v}`$, gives the bound on $`E`$. Landau's lemma for functions satisfying the polar condition is the packaged form of Steps 4 and 5. Those steps follow directly from the definition of $`\mathrm{is\,polar}(E,r)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/OneSidedCriterion.lean#L28-L36)

```lean
lemma entireL_ne_zero_of_primeError_le {M} [NeZero M] {a : ZMod M} {β} (hβ : 1 / 2 < β)
  (ha : IsUnit a) (h : ∀ d : Primes, d = a → (d.1 % 8 = 7 ∧ M.Coprime d) ∧ ∀ᶠ x in atTop, primeError
  d M x ≤ x ^ (β - 1)) ρ (hρ : β < ρ.re) (χ : DirichletCharacter ℂ M) : entireL χ ρ ≠ 0 := by
  let ⟨d, e, hZ⟩ := exists_entireL_quadTwist_ne_zero |ρ.im| hβ ha (by grind)
  use by_cases (entireL_ne_zero χ) (flip ?_ (((h d e).1.elim isPolar_primeError).landau (by bound)
    (le_total · 1 |>.rec ?_ ?_) (.mono (tendsto_exp_atTop (h d e).2) (by simp [exp_mul, mul_comm]))
    hρ)) <;> simp +contextual (maxDischargeDepth := 3) [le_of_lt, div_re,
    (tendsto_sub_mul_logDeriv_entireL _).1.2, *, normSq, entireL_ne_zero, (hβ.trans hρ).trans',
    ← cast_sum, tendsto_sub_mul_logDeriv_entireL, ne_of_apply_ne re, ne_of_gt]; bound
```
