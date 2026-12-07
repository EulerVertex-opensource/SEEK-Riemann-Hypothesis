---
type: lemma
title: "Logarithmic lower bound for two to the number of hyperbolic planes"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_bound_good_idempotent]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_b, grh_data_u3f1, grh_data_x_2, grh_parameters_c]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "Data.instLbHPowRealNatOfNatϱHMulLb"
  module: "New.Filling.FillingData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FillingData.lean"
  lines: "122-123"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Let $`b`$ be the [weight scale](../definitions/grh_data_b.md) of $`D`$, let $`m`$ be its number of lifts, and let $`\varrho=\lfloor m/2\rfloor-1`$ (natural subtraction) be its [number of hyperbolic planes](../definitions/grh_data_u3f1.md).

1. The real power $`2^\varrho`$ with natural exponent $`\varrho`$ has logarithmic lower exponent $`10\log b`$, that is, $`e^{10\log b}\le2^\varrho`$.

## Proof

1. Since $`2^\varrho>0`$, taking logarithms shows that $`e^{10\log b}\le2^\varrho`$ is equivalent to $`10\log b\le\varrho\log2`$. Put $`q=0.6931471803=6931471803/10^{10}`$. We first prove $`q<\log2`$. For $`t\in[0,1/3]`$, we have $`1-t^2\ge8/9>0`$ and $`\frac{d}{dt}\log\bigl(\frac{1+t}{1-t}\bigr)=\frac{2}{1-t^2}`$, so the fundamental theorem of calculus gives

```math
\log2=\left[\log\left(\frac{1+t}{1-t}\right)\right]_0^{1/3}=2\int_0^{1/3}\frac{dt}{1-t^2}.
```

By the finite geometric identity $`(1-t^2)^{-1}=\sum_{j=0}^9 t^{2j}+t^{20}/(1-t^2)`$ and strict positivity of the continuous remainder $`t^{20}/(1-t^2)`$ on $`(0,1/3]`$, integrating termwise yields the strict lower bound

```math
\log2>2\int_0^{1/3}\sum_{j=0}^9 t^{2j}\,dt=2\sum_{j=0}^9\frac{1}{(2j+1)3^{2j+1}}=\frac{1302374561632216}{1878929321474205}.
```

Cross-multiplication gives

```math
1302374561632216\cdot10^{10}=13023745616322160000000000>13023745611628374349341615=6931471803\cdot1878929321474205,
```

so $`q<\log2`$. Since $`\varrho\in\mathbb N`$ is nonnegative, $`\varrho q\le\varrho\log2`$, and it suffices to prove $`10\log b\le\varrho q`$.

Put $`\xi=\log x`$ for the [first scale](../definitions/grh_data_x_2.md) and $`\beta=\log b`$. By part 1 of the [scale bounds](grh_has_log_bound_scales.md) and parts 2 and 5 of the [arithmetic rules](grh_has_log_bound_rules.md), $`\beta`$ has upper exponent $`\log\beta`$ and $`10`$ has upper exponent $`10`$, so $`10\beta`$ has upper exponent $`10+\log\beta`$. For $`q=6931471803/10^{10}`$, part 2 of the [arithmetic rules](grh_has_log_bound_rules.md) gives the numerator $`6931471803`$ lower exponent zero, and gives the denominator, viewed as the numeral $`10000000000`$, upper exponent $`10^{10}`$ and lower exponent zero. Part 8 (the lower reciprocal rule) then gives $`(10^{10})^{-1}`$ lower exponent $`-10^{10}`$, and part 9 (the quotient rule) gives $`q`$ lower exponent $`-10^{10}`$. Combining this with the [lower exponent for the number of planes](grh_has_log_bound_good_idempotent.md) via part 5 (the product rule) gives lower exponent $`\xi/2-4-10^{10}`$ for $`\varrho q`$.

By definition, the [parameter constant](../definitions/grh_parameters_c.md) $`c`$ is a sum of nonnegative terms including $`N_0`$. Since $`d`$ is prime, $`2(d+1)>0`$, so $`N_0\mid2(d+1)`$ implies $`N_0>0`$; together with $`18480\mid N_0`$, this gives $`c\ge N_0\ge18480>64`$. The scale inequalities of admissibility therefore give $`100\log\beta\le\xi`$ and $`\log\beta\ge10^{12}c\ge64\cdot10^{12}`$, whence

```math
\left(\frac{\xi}{2}-4-10^{10}\right)-(10+\log\beta)\ge49\log\beta-14-10^{10}\ge49\cdot64\cdot10^{12}-14-10^{10}>0,
```

so $`10+\log\beta<\xi/2-4-10^{10}`$. Applying the [comparison lemma](grh_le_of_has_log_bound.md) yields $`10\beta\le\varrho q\le\varrho\log2`$, and exponentiating gives $`e^{10\log b}\le2^\varrho`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingData.lean#L122-L123)

```lean
instance Data.instLbHPowRealNatOfNatϱHMulLb : D.HasLogLower (ofNat(2) ^ D.ϱ) (10 * D.logB) := ⟨by
  simp [← Real.le_log_iff_exp_le]; grw [← Real.log_two_gt_d9]; norm_num; use D.le_of_hasLogBound⟩
```
