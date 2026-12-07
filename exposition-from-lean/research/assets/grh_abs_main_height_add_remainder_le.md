---
type: lemma
title: "A crude upper bound for the main height and remainder"
status: draft
source:
  kind: note
depends_on: [grh_lambda_class_nonneg_and_abs_le, grh_le_of_has_log_bound, grh_has_log_upper_of_abs_le, grh_nominal_weight_nonneg, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_round_up_mem_icc, grh_card_infinite_place_e, grh_has_log_bound_weights, grh_w_le_two_mul_b, grh_has_log_upper_of_le_of_nonneg, grh_has_log_bound_index_types, grh_root_discr_pos]
uses_definitions: [grh_main_height, grh_remainder, grh_data_b, grh_data_x_2, grh_chowla_selberg_const, grh_data_a, grh_dir_cost, grh_has_log_upper, grh_data_prime_sum, grh_main_ask, grh_jet_size, grh_parameters_2, grh_data_2, grh_tops, grh_nominal_weight, grh_data_w, grh_parameters_c, grh_has_log_bound, grh_lambda_class, grh_g_prod, grh_big_omega, grh_formalization_conventions, grh_data_place_of_int]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.abs_mainHeight_add_remainder_le"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "74-82"
  statement_hash: "056fa91da05f"
  proof_hash: "e5d2c049537e"
---

## Statement

For every parameter record $`P`$ and every admissible datum $`D`$ for $`P`$, set $`x=\exp(\log x^{(D)})`$, $`b=\exp(\log b_D)`$, $`m=m_D\in\mathbb N`$, and $`k=\max(r_D+1-m,0)\in\mathbb N`$. Let $`\Phi`$ be the set of infinite places of $`E_D`$, let $`f=|\Phi|`$, and let $`\mathcal T=\mathrm{Tops}\subseteq\Phi`$. Write $`a=a^{\mathrm{round}}_D`$, $`w_\sigma=w^{\mathrm{nom}}(\sigma)`$, $`j_\sigma=w^{\mathrm{stage}}(0,\sigma)`$, $`S_\sigma(y)=\mathrm{prime\,sum}_D(y,\sigma)`$ for $`y\in\mathbb R`$, and $`J(j)=\mathrm{jet\,size}_D(j)`$ for $`j\in\mathbb N`$. With $`\ell=C_{\mathrm{CS}}(d_P)`$, define

```math
\begin{aligned}
U&=\sum_{\sigma\in\Phi}\bigl(J(j_\sigma)-S_\sigma(w_\sigma)\bigr),\\
A&=a\left(\log a-1-\ell-\frac{1}{f}\sum_{\tau\in\Phi}\log w_\tau\right),\\
h_{\mathrm{main}}&=mkU,\qquad R=\sum_{\tau\in\mathcal T}\bigl(S_\tau(a)-A\bigr).
\end{aligned}
```

Natural numbers in these real expressions are viewed as reals. Then

```math
|h_{\mathrm{main}}|+m|R|\le b^2x^{99}.
```

## Proof

Put $`X=\log x^{(D)}`$, $`X_1={\log x^{(D)}}_1`$, $`B=\log b_D`$, and $`c=c_{\mathrm{par}}`$. The requirement on the lift count and the tower parameter gives $`s_D=22(q+1)`$ for some $`q\in\mathbb N`$. Since $`s_D\le32X`$, we have $`X\ge11/16`$. The scale inequalities then give $`X_1\ge10^6X`$ and $`B\ge10^6X_1`$, so $`0<X\le X_1\le B`$ and $`B\ge1`$. In particular, $`b,x\ge1`$ and $`B\le b`$. Put $`L=\log B`$. The other scale inequalities give $`10^{12}c\le L`$ and $`100L\le X`$. In the expansion of $`c`$, all the terms added to $`|\ell|`$ are nonnegative. Thus $`|\ell|\le c\le L\le X/100\le B`$.

The parameter constant also contains $`N_0`$, and $`N_0\ge1`$ since $`N_0\mid 2(d_P+1)`$. Thus $`c\ge N_0\ge1`$ and $`L\ge10^{12}`$. Put $`V=L/5+c`$ and $`F=11X+V`$. The tower degree $`T=3^{\lfloor\log_3 s_D\rfloor+5}2^{s_D}`$ satisfies $`e^{11X}\le T\le e^{11X+L/5}`$. Since $`N_0\le c\le e^c`$, $`V\le6L/5\le X`$ and $`12X\le B`$, we have $`N_1=N_0T\le e^F\le x^{12}\le b`$. Rounding $`xb`$ up to a multiple of $`N_1`$ gives

```math
e^{B+X}=xb\le a\le xb+N_1\le2xb<e^{B+X+1}.
```

Write $`\alpha=B+X+1`$. The scale bounds give $`m\le e^{X/2+2}`$ and $`k\le e^{5X+3}`$. By [Lemma A.368](grh_card_infinite_place_e.md), $`f=T\varphi(N_0)`$. Thus $`1\le\varphi(N_0)\le N_0`$ gives $`e^{11X}\le f\le e^F`$, and $`|\mathcal T|\le f`$.

The nominal weight is either $`a/x`$ or $`a/e^{X_1}`$. Since $`X_1\ge X`$, the bounds on $`a`$ give $`e^{B-X_1}\le w_\sigma\le e^{B+1}`$. At stage zero, rounding $`w_\sigma`$ up and adding the nonnegative half-gap gives $`j_\sigma\ge w_\sigma`$. Since $`0\le2m`$, the upper bound for stage weights gives $`j_\sigma\le2b\le e^{B+2}`$. In particular, $`w_\sigma,j_\sigma\ge1`$. Taking logarithms yields $`|\log w_\sigma|\le2B`$ and $`|\log j_\sigma|\le3B`$. The bounds for $`a`$ similarly give $`0\le\log a\le B+X+1\le3B`$.

For any real $`y`$ and any $`\sigma\in\Phi`$, the weighted prime sum sums over the natural numbers $`1\le\nu\le a`$. Each summand is $`\lambda_\nu\max(y/\nu-w_\eta,0)`$, where $`\lambda_\nu`$ is the value of the quadratic-character-weighted von Mangoldt function in a residue class ([A.697](../definitions/grh_lambda_class.md)) at $`(d_P,1,\nu)`$ and $`\eta=\sigma^{(D)}(-\nu)\,\sigma`$ in the group of infinite places. Here $`\sigma^{(D)}(-\nu)`$ is the identity place if $`\nu`$ is not coprime to $`N_1`$. By [Nonnegativity of the nominal weight at an infinite place](grh_nominal_weight_nonneg.md), the positive part is at most $`|y|/\nu`$. By [Lemma A.698](grh_lambda_class_nonneg_and_abs_le.md), $`|\lambda_\nu|\le2\nu`$. Thus each summand has absolute value at most $`2|y|`$, and the triangle inequality over the $`a`$ indices gives

```math
|S_\sigma(y)|\le2a|y|.
```

Write $`g=g_{\mathrm{lev}}(D)`$ and $`\Omega=\Omega_{\mathrm{arch},P}(s_D)`$. The prime-product bounds give $`e^{20B}\le g\le e^{22B}`$. The root discriminant of $`E_D`$ (defined in [Lemma A.14](grh_root_discr_pos.md)) satisfies $`e^{10X}\le\mathrm{rd}_{E_D}\le e^{12X}`$. In $`\Omega=e^\ell 2\pi/\mathrm{rd}_{E_D}`$, use $`|\ell|\le c`$, $`1\le2\pi\le e^4`$ and $`c+4\le X`$ to obtain $`e^{-13X}\le\Omega\le1`$. Therefore

```math
e^{-13X-22B}\le\Omega/g\le e^{-20B},\qquad |\log(\Omega/g)|\le13X+22B\le35B.
```

Call $`u`$ an upper exponent of $`z`$ if $`|z|\le e^u`$. Set $`Q=100+L`$. The logarithms of $`a,w_\sigma,j_\sigma`$ and $`\Omega/g`$ have absolute value at most $`35B\le e^Q`$. Also $`Q+V+3\le103+11L/5\le100L\le X`$. For $`j=j_\sigma\ge1`$, the inequalities $`0\le\log(j!)\le j\log j`$ and $`j\le e^{B+2}`$ give upper exponent $`B+2+Q`$ for both $`\log(j!)`$ and $`j\log(\Omega/g)`$. Their difference $`J(j)`$ has upper exponent $`B+Q+3`$, since $`2<e`$.

The bound $`|S_\sigma(y)|\le2a|y|`$ gives upper exponent $`\alpha+2+u`$ for $`S_\sigma(y)`$ whenever $`y`$ has upper exponent $`u`$. At $`y=w_\sigma`$ this gives $`2B+X+4`$, which dominates $`B+Q+3`$. Taking the difference in each summand of $`U`$ and summing over $`f\le e^F`$ places gives $`|U|\le e^{F+2B+X+5}`$.

For the average in $`A`$, the sum of the nominal logarithms has upper exponent $`F+Q`$. Division by $`f\ge e^{11X}`$ leaves exponent $`Q+V`$. Since $`\log a`$, $`1`$ and $`\ell`$ have upper exponents $`Q`$, $`0`$ and $`L`$, the three subtractions in the parenthesis give upper exponent $`Q+V+3`$. Hence $`|A|\le e^{\alpha+Q+V+3}`$. At $`y=a`$ the prime sum has upper exponent $`2\alpha+2`$, which dominates $`\alpha+Q+V+3`$ since $`Q+V+3\le X`$. The difference and the sum over $`|\mathcal T|\le e^F`$ give $`|R|\le e^{F+2\alpha+3}=e^{F+2B+2X+5}`$.

Using $`h_{\mathrm{main}}=mkU`$ and the bounds for $`m,k`$, we bound $`|h_{\mathrm{main}}|+m|R|`$ by the exponential of

```math
\begin{aligned}
&X/2+2+F+\max\{5X+3+2B+X+5,\,2B+2X+5\}+1\\
&\qquad=2B+\tfrac{35}{2}X+V+11.
\end{aligned}
```

Since $`V+11\le Q+V+3\le X`$ and $`X>0`$, this exponent is at most $`2B+\tfrac{37}{2}X<2B+99X`$. The latter is the logarithm of $`b^2x^{99}`$, so [Lemma A.343](grh_le_of_has_log_bound.md) gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L74-L82)

```lean
/-- Crude bound: |h_main| + m·|rem| ≤ b² x⁹⁹, with h_main = `Data.mainHeight` and rem =
`Data.remainder`. -/
lemma Data.abs_mainHeight_add_remainder_le : |D.mainHeight| + D.m * |D.remainder| ≤
  D.b ^ 2 * D.x ^ 99 := by
  have := D.hasLogUpper_of_abs_le (by grind [c, sum_nonneg] : |chowlaSelbergConst P.d| ≤ P.c)
  -- `|λ(ν)| ≤ 2ν` bounds the asks
  have {σ y l} [h : D.HasLogUpper (D.a * (2 * y)) l] : D.HasLogUpper (D.primeSum y σ) l :=
    ⟨h.1.trans' (by grw [primeSum, abs_sum_le_sum_abs, sum_le_card_nsmul _ _ |2 *
    y|] <;> simp [posPart, abs_of_nonneg]; grw [(lambdaClass_nonneg_and_abs_le ..).2,
    ← nominalWeight_nonneg, le_abs_self y]; simp_all [field])⟩
  simpa [mainHeight, dirCost, remainder, mainAsk, jetSize] using D.le_of_hasLogBound
```
