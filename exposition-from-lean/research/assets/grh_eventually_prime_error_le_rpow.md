---
type: lemma
title: "Eventual one-sided power bound for the prime-sum remainder"
status: draft
source:
  kind: note
depends_on: [grh_exists_data_2, grh_is_polar_prime_error, grh_coprime_n1_d, grh_remainder_eq, grh_card_place_class_eq, grh_has_log_bound_pos, grh_star_inequality, grh_exists_window_sub_mul_le, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_lower_of_le, grh_le_of_has_log_bound, grh_card_infinite_place_e]
uses_definitions: [grh_parameters_2, grh_prime_error, grh_tower_deg, grh_tops, grh_log_deriv_mean, grh_entire_l, grh_is_polar, grh_data_2, grh_data_a, grh_remainder, grh_budget, grh_parameters_c, grh_has_log_bound, grh_prime_seven_mod_eight, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eventually_primeError_le_rpow"
  module: "New.Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Main.lean"
  lines: "149-167"
  statement_hash: "98b5417bb7e3"
  proof_hash: "13ca6d1421cc"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter pair with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`\varepsilon\in\mathbb R`$ satisfying $`0<\varepsilon/6`$ and $`\varepsilon<1/100`$, one has, for all sufficiently large real $`x`$,

```math
R_{N_0}(x)\le x^{8\varepsilon-1/2}.
```

Here $`R_M(y)=R^{\mathrm{prime}}(d,M,y)`$ for a nonzero natural modulus $`M`$ and a real argument $`y`$. Its defining formula is

```math
R_M(y)=\sum_{\substack{n\in\mathbb N\\1\le n\le y\\n\equiv 1\pmod M}}\Lambda(n)\left(1-\left(\frac nd\right)\right)\left(\frac1n-\frac1y\right)-\frac{\log y}{\varphi(M)}-\mathrm{Re} A_M(1),
```

where $`\Lambda`$ is the von Mangoldt function, $`(\frac nd)`$ is the Legendre symbol, $`\varphi`$ is Euler's totient, and $`A_M(s)`$, the normalized mean difference of logarithmic derivatives under quadratic twisting with the principal-character correction, is given by

```math
A_M(s)=\frac{1}{\varphi(M)}\left(\sum_{\xi\bmod M}\left[\frac{\widetilde L'(s,\xi_d)}{\widetilde L(s,\xi_d)}-\frac{\widetilde L'(s,\xi)}{\widetilde L(s,\xi)}\right]-1\right).
```

The sum runs over the complex Dirichlet characters modulo $`M`$, and $`\xi_d`$ is the product of $`\xi`$ and the Legendre character modulo $`d`$ after both are lifted to modulus $`Md`$. For a nonprincipal character $`\chi`$, $`\widetilde L(s,\chi)=L(s,\chi)`$. For a principal character, it is the entire continuation of $`(s-1)L(s,\chi)`$. In these formulas a quotient with denominator zero is zero, $`\log 0=0`$, and $`\log y=\log|y|`$ for $`y<0`$.

## Proof

Fix $`P`$ and $`\varepsilon`$ as in the statement. Since $`N_0\mid 2(d+1)`$, we have $`N_0>0`$. Also $`16\mid18480\mid N_0`$, so $`8\mid d+1`$ and $`d\equiv7\pmod 8`$. The identity $`N_1(0)=N_0\mathrm{tower\,degree}(0)`$ and Lemma 2.8 of the paper at stage $`0`$ give $`\gcd(N_0,d)=1`$. Since $`\gcd(1,d)=1`$, [Lemma A.705](grh_is_polar_prime_error.md) applies to both $`v\mapsto R_{N_0}(e^v)`$ and $`v\mapsto R_1(e^v)`$. [Theorem A.694](grh_exists_window_sub_mul_le.md) therefore gives, for all sufficiently large $`t`$ and every $`X\in[0,e^t]`$, a point $`u\in[t,t^2]`$ with

```math
R_{N_0}(e^u)-X R_1(e^u)\le e^{-t}.
```

Take $`x>1`$ sufficiently large for Theorem 2.20 of the paper and for the window theorem at $`t=10^6L`$, where $`L=\log x`$. The existence theorem supplies an admissible datum $`D`$ with first scale $`x`$. Put $`B=\log b_D`$, $`L_1=\log\bigl({x^{(D)}}_1\bigr)`$, $`T=\mathrm{tower\,degree}(s_D)`$, and $`k=\#\mathrm{Thick}`$. Then

```math
L_1=x^{\varepsilon/6},\qquad t^2\le L_1,\qquad \log B=\varepsilon L,\qquad \frac{T}{B}\le k.
```

Definition 2.11 of the paper gives $`10^6L_1\le B`$, hence $`B>0`$. Set $`q=\log B=\varepsilon L>0`$, so $`B=e^q=x^\varepsilon`$. Item 10 of the [Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md) gives $`e^{11L}\le T\le e^{11L+q/5}`$. Consequently

```math
k\ge \frac{T}{B}\ge e^{11L-q}>0,\qquad 0<\frac{T}{k}\le e^{6q/5}.
```

Since $`100q\le L`$ by admissibility, we have $`6q/5<t`$. Apply the window theorem with $`X=T/k`$.

Replace the stored second logarithmic scale $`L_1`$ by $`u`$ to form $`D'`$. The three conditions on this scale in [Definitions A.373](../definitions/grh_data_2.md) and 2.11 of the paper follow from $`t\le u\le t^2\le L_1`$ and $`t>0`$:

```math
10^6L\le u,\qquad 10^6u\le 10^6L_1\le B,\qquad 6\log u\le 6\log L_1\le q.
```

The remaining conditions involve only fields kept fixed. Thus $`D'`$ is admissible and has second scale $`e^u`$, with the same $`x,B,s_D,m,k`$ and infinite-place count $`f`$. Its rounded parameter $`a`$ ([Definition A.356](../definitions/grh_data_a.md)) is positive because it is a natural multiple of $`N_1(s_D)=N_0T>0`$ at least $`xe^B>0`$. Admissibility gives $`m\ge e^{L/2}>0`$.

The tops are the class-$`1`$ fiber modulo $`N_0`$. Since $`N_0\mid N_1(s_D)`$, [Lemma A.371](grh_card_place_class_eq.md) gives exactly $`T`$ tops. For the remainder of $`D'`$, [Lemma A.712](grh_remainder_eq.md) gives

```math
\mathrm{rem}=a\bigl[k(R_{N_0}(x)-R_{N_0}(e^u))+T R_1(e^u)\bigr].
```

This $`\mathrm{rem}`$ is the total remainder $`R`$ of Chapter 1, and the error budget is $`\mathcal B=faB^3`$ by Definition 2.17 of the paper. Proposition 1.16 of the paper therefore gives $`m\,\mathrm{rem}\le faB^5`$. Dividing by the positive quantities and using the window bound yields

```math
\begin{aligned}
R_{N_0}(x)
&=\frac{\mathrm{rem}}{ak}+R_{N_0}(e^u)-\frac{T}{k}R_1(e^u)\\
&\le \frac{fB^5}{mk}+e^{-t}.
\end{aligned}
```

Let $`c=c(P)`$ be the fixed parameter constant. Its defining formula ([The parameter constant from the jet-conjugate generator theorem](../definitions/grh_parameters_c.md)) gives $`c\ge N_0`$ and $`c\ge6`$. [Lemma A.368](grh_card_infinite_place_e.md) gives $`f=T\varphi(N_0)`$, so $`f\le e^{11L+q/5+c}`$ because $`\varphi(N_0)\le N_0\le c\le e^c`$. Item 18 of the [Logarithmic bounds for the scales, ranks, and rounded weights of an admissible datum](grh_has_log_bound_scales.md), applied to $`D'`$, gives $`e^{B+L}\le a\le e^{B+L+1}`$. Together with $`B=e^q`$, $`m\ge e^{L/2}`$, and $`k\ge e^{11L-q}`$, these bounds give

```math
\begin{aligned}
\frac{fB^5}{mk}&=\frac{B^2(faB^3)}{mak}\le e^\alpha,\\
\alpha&=5q+(11L+q/5+c)+(B+L+1)-L/2-(B+L)-(11L-q)\\
&=\frac{31}{5}q-\frac L2+c+1.
\end{aligned}
```

By the sum rule ([Arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md)), the positive majorant $`F=fB^5/(mk)+e^{-t}`$ therefore has logarithmic upper exponent $`\max\{\alpha,-t\}+1`$.

[Definition A.373](../definitions/grh_data_2.md) gives $`q\ge10^{12}c`$ and $`L\ge100q`$. Hence $`c+2<q`$ and $`\alpha+1<8q-L/2`$. Also $`L>100`$ gives $`-t+1<-L/2<8q-L/2`$. The quantity $`G=e^{8q-L/2}=x^{8\varepsilon-1/2}`$ has logarithmic lower exponent $`8q-L/2`$. Apply [Lemma A.343](grh_le_of_has_log_bound.md) to $`F`$ and $`G`$. The strict inequality between their exponents gives $`F\le G`$. Combining this with $`R_{N_0}(x)\le F`$ proves the claim for every sufficiently large $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L149-L167)

```lean
/-- One-sided bound: for parameters N₀, d as in `Parameters` and 0 < ε < 1/100, the remainder
R_{N₀}(x) (`primeError`) is at most x^{8ε − 1/2} for all large x. -/
lemma eventually_primeError_le_rpow (P : Parameters) {ε : ℝ} (h : 0 < ε / 6 ∧ ε < 1 / 100) :
    ∀ᶠ x in atTop, primeError P.d P.N₀ x ≤ x ^ (8 * ε + 2⁻¹ - 1) := by
  filter_upwards [h.elim (exists_data P), tendsto_log_atTop.const_mul_atTop (r := 1e6) (by bound)
    ((isPolar_primeError PrimeSevenModEight.mod_eight (P.coprime_N₁_d
    0).coprime_mul_right).exists_window_sub_mul_le (isPolar_primeError PrimeSevenModEight.mod_eight
    P.d.coprime_one_left))] with x ⟨D, _, _, l, e, H'⟩ W
  subst x; simp only [log_exp, Set.mem_preimage, ← exp_mul] at *
  obtain := D.hasLogLower_of_le H', D.scale
  -- move `log x₁` to a point `u` of the window where `R_{N₀} - (#tops / #thick) R₁ ≤ x ^ (-10⁶)`
  obtain ⟨u, ⟨a, b⟩, w⟩ := W (towerDeg D.s / #D.thick) ⟨by bound, D.le_of_hasLogBound⟩
  let D' := {D with logX₁ := u, scale := by grw [b, l] <;> grind}
  have := D'.hasLogLower_of_le H'
  calc primeError P.d P.N₀ D.x = D'.m * D'.remainder / D'.m / D'.a / #D.thick + (primeError P.d P.N₀
      D'.x₁ - towerDeg D.s / #D.thick * primeError P.d 1 D'.x₁) := by simp [remainder_eq, tops,
      card_placeClass_eq, field, HasLogBound.pos D', ne_of_gt]
    _ ≤ D'.logB ^ 2 * D'.budget / D'.m / D'.a / #D.thick + exp
      (-(1e6 * D.logX)) := by grw [star_inequality, w]
    -- the first term is `f log⁵ b / (m #thick) ≤ φ(N₀) log⁶ b / √x`, and `log b = x ^ ε`
    _ ≤ _ := D'.le_of_hasLogBound (by grind)
```
