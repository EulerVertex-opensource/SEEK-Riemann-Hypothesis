---
type: lemma
title: "Real part of the logarithmic derivative mean at modulus one"
status: draft
source:
  kind: note
depends_on: [grh_analytic_at_entire_l, grh_quad_twist_apply]
uses_definitions: [grh_log_deriv_mean, grh_chowla_selberg_const, grh_entire_l, grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "re_logDerivMean_one"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "52-54"
  statement_hash: "de06131001dd"
  proof_hash: "8d5b3f699a87"
---

## Statement

Let $`d\in\mathbb N`$ be prime. For a complex Dirichlet character $`\xi`$ modulo a positive integer, let $`E_\xi(s)`$ be $`L(s,\xi)`$ when $`\xi`$ is nonprincipal and the entire continuation of $`(s-1)L(s,\xi)`$ when $`\xi`$ is principal. Write $`D_\xi(s)=E_\xi'(s)/E_\xi(s)`$, with the quotient defined to be zero when $`E_\xi(s)=0`$. Let $`T_d\xi`$ denote the quadratic twist modulo $`Md`$ of a character $`\xi`$ modulo $`M`$, formed by lifting $`\xi`$ and the complex-valued quadratic character modulo $`d`$ to modulus $`Md`$ and multiplying them. Thus, for $`M>0`$ and $`s\in\mathbb C`$,

```math
\Delta_{d,M}(s)=\frac{\displaystyle\sum_{\xi\bmod M}\bigl(D_{T_d\xi}(s)-D_\xi(s)\bigr)-1}{\varphi(M)},
```

where the sum runs over all complex Dirichlet characters modulo $`M`$. Write $`\mathbf 1_1`$ for the principal character modulo $`1`$ and set $`\ell_d=C_{\mathrm{CS}}(d)=\gamma-\mathrm{Re}D_{T_d\mathbf 1_1}(1)`$, where $`\gamma`$ is Euler’s constant. Then

```math
\mathrm{Re}\Delta_{d,1}(1)=-1-\ell_d.
```

This includes $`d=2`$, for which $`T_d\mathbf 1_1`$ is principal and the principal-character branch of $`E`$ applies.

## Proof

Write $`\widetilde L(\cdot,\xi)=L^{\mathrm{ent}}(\xi,\cdot)`$ for the regularized function of [Definition A.76](../definitions/grh_entire_l.md). By [Analyticity of the modified Dirichlet L-function](grh_analytic_at_entire_l.md) (`analyticAt_entireL`, Section B.1 of the paper), $`\widetilde L(\cdot,\xi)`$ is entire. For nonprincipal $`\xi`$, the defining formula gives $`E_\xi=\widetilde L(\cdot,\xi)=L(\cdot,\xi)`$. For principal $`\xi`$, $`\widetilde L(\cdot,\xi)`$ agrees with $`(s-1)L(s,\xi)`$ on $`\mathrm{Re}s>1`$, so the identity theorem identifies it with the entire continuation $`E_\xi`$. Thus $`E_\xi`$ has a complex derivative everywhere.

The sole residue class modulo $`1`$ is the unit $`0=1`$. By the character definition in [Lemma A.1](grh_quad_twist_apply.md), the sole character modulo $`1`$ is $`\mathbf 1_1`$, which takes the value $`1`$ at every integer. The unit group has order $`\varphi(1)=1`$, so [Definition A.701](../definitions/grh_log_deriv_mean.md) gives

```math
\Delta_{d,1}(1)=D_{T_d\mathbf 1_1}(1)-D_{\mathbf 1_1}(1)-1.
```

The character $`\psi_d`$ in [Definition A.77](../definitions/grh_chowla_selberg_const.md) is $`T_d\mathbf 1_1`$ by the same lifting construction. Both $`\Lambda_{\psi_d}`$ and $`E_{T_d\mathbf 1_1}`$ equal the regularized $`L`$-function of that character. Their logarithmic derivatives agree at $`1`$ under the shared convention that a quotient with zero denominator is zero, so $`C_{\mathrm{CS}}(d)=\gamma-\mathrm{Re}D_{T_d\mathbf 1_1}(1)`$. For $`d=2`$, the value formula in [Lemma A.1](grh_quad_twist_apply.md) gives $`T_2\mathbf 1_1(n)=\left(\frac n2\right)`$. By [Definition A.73](../definitions/grh_chi_k_2.md), this is $`1`$ for odd $`n`$ and $`0`$ for even $`n`$. Thus the twist is the principal character modulo $`2`$, and its regularized value at $`1`$ is $`1-2^{-1}`$ by [Definition A.76](../definitions/grh_entire_l.md).

Put $`F=E_{\mathbf 1_1}`$. By Lemma 1.20 of the paper, item 5, $`L(s,\mathbf 1_1)=\zeta(s)`$ for $`\mathrm{Re}s>1`$, where $`\zeta(s)=\sum_{n\ge1}n^{-s}`$. (Note: NIST Digital Library of Mathematical Functions, [Eq. (25.2.1)](https://dlmf.nist.gov/25.2.E1).) Thus $`F(1+h)=h\zeta(1+h)`$ for real $`h>0`$.

Subtract $`\int_1^\infty t^{-1-h}\,dt=1/h`$ from the zeta series to obtain

```math
\zeta(1+h)-\frac1h=\sum_{n=1}^\infty a_n(h),
\qquad
a_n(h)=n^{-1-h}-\int_n^{n+1}t^{-1-h}\,dt.
```

Define $`a_n(0)`$ by the same formula. For $`h\ge0`$, monotonicity of $`t^{-1-h}`$ gives $`0\le a_n(h)\le n^{-1-h}-(n+1)^{-1-h}`$. The sum of the upper bounds from $`n=N`$ onward telescopes to $`N^{-1-h}\le N^{-1}`$. The tails therefore tend to zero uniformly for $`h\ge0`$, and each $`a_n(h)`$ is continuous at $`h=0`$. Hence

```math
\lim_{h\downarrow0}\left(\zeta(1+h)-\frac1h\right)
=\sum_{n=1}^\infty a_n(0)
=\lim_{N\to\infty}\left(\sum_{n=1}^N\frac1n-\log(N+1)\right)
=\gamma.
```

The last equality follows from the defining limit $`\gamma=\lim_{N\to\infty}\bigl(\sum_{n=1}^N 1/n-\log N\bigr)`$ (Note: NIST Digital Library of Mathematical Functions, [Eq. (5.2.3)](https://dlmf.nist.gov/5.2.E3).) and $`\log(N+1)-\log N\to0`$.

It follows that $`F(1+h)=1+h(\gamma+o(1))`$ as $`h\downarrow0`$. Continuity gives $`F(1)=1`$. Since the complex derivative $`F'(1)`$ exists, it equals the limit of the difference quotient along positive real increments, namely $`\gamma`$. Therefore $`D_{\mathbf 1_1}(1)=\gamma`$. Taking real parts in the formula for $`\Delta_{d,1}(1)`$ gives

```math
\mathrm{Re}\Delta_{d,1}(1)
=\mathrm{Re}D_{T_d\mathbf 1_1}(1)-\gamma-1
=-1-\ell_d.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L52-L54)

```lean
/-- For a prime d, the real part of `logDerivMean` for modulus M = 1 at s = 1 is −1 − ℓ, where ℓ =
`chowlaSelbergConst` d = γ − Re L′/L(1, (·/d)) and γ is Euler's constant. -/
lemma re_logDerivMean_one : (logDerivMean d 1 1).re = -1 - chowlaSelbergConst d := by
  simp [logDerivMean, chowlaSelbergConst, logDeriv, level_one, show @entireL 1 _ 1 = riemannZeta₁ by
    simp_all [entireL, Function.update_eq_iff, riemannZeta_eq_inv_sub_mul]]; ring
```
