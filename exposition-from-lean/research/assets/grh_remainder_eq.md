---
type: lemma
title: "Prime-error formula for the remainder"
status: draft
source:
  kind: note
depends_on: [grh_place_class_of_thick, grh_re_log_deriv_mean_one, grh_prime_error_eq_sum, grh_le_of_has_log_bound, grh_has_log_bound_pos, grh_card_infinite_place_e, grh_card_place_class_eq, grh_place_class_place_of_int, grh_pow_d_ne_neg_one, grh_has_log_bound_rules, grh_has_log_bound_scales]
uses_definitions: [grh_remainder, grh_data_a, grh_prime_error, grh_data_x_2, grh_data_x1, grh_tops, grh_lambda_class, grh_chowla_selberg_const, grh_data_place_of_int, grh_data_prime_sum, grh_data_phi, grh_nominal_weight, grh_main_ask, grh_parameters_2, grh_data_2, grh_parameters_place_class, grh_log_deriv_mean, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.remainder_eq"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "86-112"
  statement_hash: "ce8fe76550bb"
  proof_hash: "95796b2bcc74"
---

## Statement

For every [parameter package](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$, let $`d`$ and $`N_0`$ be the natural numbers of $`P`$. The package consists of natural numbers $`N_0,d`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Write $`\mathrm{Thick}`$ and $`\mathrm{Tops}`$ for the finite sets of thick places and [top places](../definitions/grh_tops.md) of the field $`E`$ of $`D`$. Put $`a\in\mathbb N`$ for the rounded weight scale, $`x=e^{\log x}`$, and $`x_1=e^{\log x_1}`$. For each positive integer $`M`$, write $`R_{d,M}(z)`$ for the real [prime error function](../definitions/grh_prime_error.md). Then

```math
\mathrm{rem}
=a\left[|\mathrm{Thick}|\bigl(R_{d,N_0}(x)-R_{d,N_0}(x_1)\bigr)+|\mathrm{Tops}|R_{d,1}(x_1)\right].
```

Here the [remainder](../definitions/grh_remainder.md) $`\mathrm{rem}`$ is the sum over $`\tau\in \mathrm{Tops}`$ of $`\mathrm{Ask}_\tau(a)-\mathrm{Ask}_{\mathrm{main}}`$, with $`\mathrm{Ask}_\tau`$ the [weighted prime sum](../definitions/grh_data_prime_sum.md) and $`\mathrm{Ask}_{\mathrm{main}}`$ the [main ask](../definitions/grh_main_ask.md). The factor $`a`$ and the cardinalities in the identity are taken as real numbers.

## Proof

Write $`L=\log x`$, $`L_1=\log x_1`$, and $`B=\log b`$. The requirement on $`D`$ relating $`m`$ and $`s`$ gives $`s=22(j_0+1)`$ for some $`j_0\in\mathbb N`$, and the upper bound $`s\le 32\log x`$ gives $`s\le 32L`$, so $`L>0`$. The scale conditions give $`L_1\ge 10^6L`$ and $`B\ge 10^6L_1`$. Thus $`B+L>L_1`$ and $`B+L>L`$. By the [exponential rule, part 4](grh_has_log_bound_rules.md), $`x=e^L`$ and $`x_1=e^{L_1}`$ have upper exponents $`L`$ and $`L_1`$, respectively. By the [rounded scale bound, part 18](grh_has_log_bound_scales.md), $`a`$ has lower exponent $`B+L`$. Both upper exponents are strictly smaller, so the [weak comparison](grh_le_of_has_log_bound.md) gives $`x\le a`$ and $`x_1\le a`$. The two exponentials are positive, and the [lower bound gives](grh_has_log_bound_pos.md) $`a>0`$. Thus both arguments lie in $`(0,a]`$, as required to apply [the exact finite-sum formula for the prime error](grh_prime_error_eq_sum.md).

Let $`\Phi`$ be the group of infinite places of $`E`$ and let $`\mathrm{cyc}_{N_0}\colon\Phi\to(\mathbb Z/N_0\mathbb Z)^\times`$ be the [reduction homomorphism](../definitions/grh_parameters_place_class.md) for $`N_0\mid N_1(P,s)`$. By definition $`\mathrm{Tops}=\mathrm{cyc}_{N_0}^{-1}(1)`$, and [every thick place has class](grh_place_class_of_thick.md) $`-1`$ modulo $`N_0`$, that is, $`\mathrm{cyc}_{N_0}(\sigma)=-1`$ for every $`\sigma\in \mathrm{Thick}`$. For a natural number $`\nu`$, let $`\sigma_{-\nu}`$ be the [infinite place attached to the integer](../definitions/grh_data_place_of_int.md) $`-\nu`$ and let $`n_\nu`$ count the places $`\tau\in \mathrm{Tops}`$ with $`\sigma_{-\nu}\tau\in \mathrm{Thick}`$. Multiplication by $`\sigma_{-\nu}`$ is a bijection of $`\Phi`$. For each $`\sigma\in \mathrm{Thick}`$, the unique preimage $`\sigma_{-\nu}^{-1}\sigma`$ has class $`\mathrm{cyc}_{N_0}(\sigma_{-\nu})^{-1}(-1)`$, which equals $`1`$ exactly when $`\mathrm{cyc}_{N_0}(\sigma_{-\nu})=-1`$. Put $`u=-\nu`$. If $`u`$ is a unit modulo $`N_1`$, the class of its attached place modulo $`N_0`$ is the reduction of $`u`$, since $`N_0\mid N_1`$. Otherwise its attached place is the identity, of class $`1`$. For the given parameter pair, [the exclusion](grh_pow_d_ne_neg_one.md) of $`-1`$ for powers of $`d`$ at exponent zero gives $`1=d^0\ne-1`$ modulo $`N_0`$. Thus an attached place of class $`-1`$ must come from $`u\equiv-1\pmod{N_0}`$. Conversely, this congruence gives $`\gcd(u,N_0)=1`$. Since $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ and $`2,3\mid 18480\mid N_0`$, the two moduli have the same prime divisors, so $`u`$ is a unit modulo $`N_1`$. Applying [reduction of the place associated with a coprime integer](grh_place_class_place_of_int.md) with $`m=N_0\mid N_1`$ gives class $`u\equiv-1\pmod{N_0}`$. For $`u=-\nu`$ this congruence is equivalent to $`\nu\equiv1\pmod{N_0}`$. Hence the count is $`|\mathrm{Thick}|`$ in that congruence class and zero otherwise.

Let $`\lambda_{d,M}(\nu)=\Lambda(\nu)(1-\chi_K(\nu))\mathbf 1_{\nu\equiv1\pmod M}`$ be the [residue-class von Mangoldt weight](../definitions/grh_lambda_class.md), with $`\chi_K`$ the Legendre symbol modulo $`d`$. The count just obtained gives $`n_\nu\lambda_{d,1}(\nu)=|\mathrm{Thick}|\lambda_{d,N_0}(\nu)`$. Put $`S_\nu(z)=\max\{a/\nu-a/z,0\}`$ for $`1\le\nu\le a`$ and $`z>0`$. The [nominal weight](../definitions/grh_nominal_weight.md) $`w^{\mathrm{nom}}(\sigma)`$ is $`a/x`$ on $`\mathrm{Thick}`$ and $`a/x_1`$ elsewhere. Interchanging the two finite sums and grouping the places according to whether $`\sigma_{-\nu}\tau\in \mathrm{Thick}`$ gives

```math
\begin{aligned}
\sum_{\tau\in \mathrm{Tops}}\mathrm{Ask}_\tau(a)
&=\sum_{\nu=1}^{a}\lambda_{d,1}(\nu)
  \left[|\mathrm{Tops}|S_\nu(x_1)+n_\nu\bigl(S_\nu(x)-S_\nu(x_1)\bigr)\right]\\
&=a\left[|\mathrm{Thick}|\bigl(F_{N_0}(x)-F_{N_0}(x_1)\bigr)+|\mathrm{Tops}|F_1(x_1)\right],
\end{aligned}
```

where $`F_M(z)=a^{-1}\sum_{\nu=1}^{a}\lambda_{d,M}(\nu)S_\nu(z)`$. By the exact finite-sum formula, for $`0< z\le a`$,

```math
F_M(z)=R_{d,M}(z)+\frac{\log z}{\varphi(M)}+C_M,
\qquad C_M=\mathrm{Re}\Delta_{d,M}(1),
```

with $`\Delta_{d,M}`$ the [mean difference of logarithmic derivatives](../definitions/grh_log_deriv_mean.md). The constant $`C_{N_0}`$ cancels in the difference at $`x`$ and $`x_1`$. By [the real part of the logarithmic derivative mean at modulus one](grh_re_log_deriv_mean_one.md), $`C_1=-1-C_{\mathrm{CS}}(d)`$, where $`C_{\mathrm{CS}}(d)`$ is the [Chowla–Selberg constant](../definitions/grh_chowla_selberg_const.md). Using $`\varphi(1)=1`$, $`\log x=L`$, and $`\log x_1=L_1`$, the terms in the sum of $`\mathrm{Ask}_\tau(a)`$ apart from the prime errors are therefore

```math
a\left[|\mathrm{Thick}|\frac{L-L_1}{\varphi(N_0)}+|\mathrm{Tops}|(L_1-1-C_{\mathrm{CS}}(d))\right].
```

Let $`f=|\Phi|`$. The [number of infinite places in the cyclotomic tower](grh_card_infinite_place_e.md) and the [number of infinite places with trivial class modulo](grh_card_place_class_eq.md) $`N_0`$ give $`f=3^{\lfloor\log_3s\rfloor+5}2^s\,\varphi(N_0)`$ and $`|\mathrm{Tops}|=3^{\lfloor\log_3s\rfloor+5}2^s`$, the [tower degree](../definitions/grh_tower_deg.md). Thus $`f=|\mathrm{Tops}|\varphi(N_0)`$, with $`|\mathrm{Tops}|>0`$ since $`\mathrm{Tops}`$ contains the identity and $`\varphi(N_0)>0`$ since $`N_0`$ is nonzero. Because $`a,x,x_1`$ are positive, $`\log w^{\mathrm{nom}}(\sigma)`$ is $`\log a-L`$ on $`\mathrm{Thick}`$ and $`\log a-L_1`$ on its complement. Its average over $`\Phi`$ is

```math
\frac1f\sum_{\sigma\in\Phi}\log w^{\mathrm{nom}}(\sigma)
=\log a-L_1-\frac{|\mathrm{Thick}|}{f}(L-L_1).
```

Substituting in the definition of $`\mathrm{Ask}_{\mathrm{main}}`$ and using $`f=|\mathrm{Tops}|\varphi(N_0)`$ yields

```math
|\mathrm{Tops}|\mathrm{Ask}_{\mathrm{main}}
=a\left[|\mathrm{Tops}|(L_1-1-C_{\mathrm{CS}}(d))+|\mathrm{Thick}|\frac{L-L_1}{\varphi(N_0)}\right].
```

Finally, $`\mathrm{rem}=\sum_{\tau\in \mathrm{Tops}}\mathrm{Ask}_\tau(a)-|\mathrm{Tops}|\mathrm{Ask}_{\mathrm{main}}`$ by definition. Subtraction cancels precisely the displayed terms apart from the prime errors, leaving the claimed identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L86-L112)

```lean
/-- The remainder in terms of prime sums: rem = a·(#thick·(R_{N₀}(x) − R_{N₀}(x₁)) +
#tops·R₁(x₁)), where R_M = `primeError` and #thick, #tops count the thick places and the tops. -/
lemma Data.remainder_eq : D.remainder = D.a * (#D.thick *
  (primeError P.d P.N₀ D.x - primeError P.d P.N₀ D.x₁) + #D.tops * primeError P.d 1 D.x₁) := by
  -- as `τ` runs over the tops, `-ν τ` meets every thick place if `ν ≡ 1 mod N₀`, and none otherwise
  have A (ν : ℕ) b : #{τ ∈ D.tops | D.placeOfInt (-ν) * τ ∈ D.thick} * (lambdaClass P.d 1 ν * b) =
      #D.thick * (lambdaClass P.d P.N₀ ν * b) := by
    rw [card_filter, tops, sum_filter, ← (Equiv.divRight (D.placeOfInt (-ν))).sum_comp]
    simp +contextual [← sum_filter, lambdaClass, filter_inter, Unique.eq_default,
      placeClass_of_thick, @eq_comm _ˣ (-1), apply_ite card, div_eq_one, Set.indicator]
  -- the prime sums are remainders plus main terms (`primeError_eq_sum`; the constant for modulus
  -- `1` is `-1 - chowlaSelbergConst` by `re_logDerivMean_one`, the one for `N₀` drops out of the
  -- difference)
  have asks : ∑ τ ∈ D.tops, D.primeSum D.a τ = D.a * (#D.thick * (primeError P.d P.N₀ D.x -
    primeError P.d P.N₀ D.x₁) + #D.tops * primeError P.d 1 D.x₁ + (#D.thick *
    ((D.logX - D.logX₁) / P.N₀.totient) + #D.tops * (D.logX₁ - 1 - chowlaSelbergConst P.d))) := by
    simp [A, @sum_ite D.Φ, filter_not, cast_card_sdiff, sub_mul, re_logDerivMean_one, ← mul_sum,
      primeSum, nominalWeight, D.tops.sum_comm, primeError_eq_sum D.a D.logX₁.exp_pos
      D.le_of_hasLogBound, primeError_eq_sum D.a D.logX.exp_pos D.le_of_hasLogBound, div_ite,
      sub_ite, apply_ite posPart, ← sum_div]
    field [(HasLogBound.pos D).ne']
  -- `mainAsk` is the mean of the same main terms, as `f = #tops φ(N₀)`
  have main : #D.tops * D.mainAsk = D.a * (#D.thick * ((D.logX - D.logX₁) / P.N₀.totient) +
      #D.tops * (D.logX₁ - 1 - chowlaSelbergConst P.d)) := by
    simp [mainAsk, nominalWeight, apply_ite, log_div, (HasLogBound.pos D).ne', sum_ite, filter_not,
      cast_card_sdiff, card_infinitePlace_E, show #D.tops = _ by apply card_placeClass_eq]
    field [(HasLogBound.pos D).ne']
  simp [*, remainder]
  ring
```
