---
type: lemma
title: "Bounds for the logarithmic level target"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_jet_conjugate_generator, grh_round_up_mem_icc, grh_nominal_weight_mem_icc, grh_different_eq_span_rel_different_gen_mul, lib_norm_of_principal_ideal, grh_has_log_bound_pos, grh_le_of_has_log_bound]
uses_definitions: [grh_parameters_2, grh_data_2, grh_log_level_target, grh_nominal_weight, grh_data_b, grh_parameters_c]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.logLevelTarget_mem_Icc"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "137-141"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$, with number of theta lifts $`m\in\mathbb N`$ and stored logarithm $`\log b`$ of the [scale](../definitions/grh_data_b.md) $`b`$. Let $`\lambda_N`$ be the [logarithmic level target](../definitions/grh_log_level_target.md) of $`D`$,

```math
\lambda_N=m\left(\frac{\sum_{v\in\Phi_E}\log w^{\mathrm{nom}}(v)}{f}\right)+(m-1)\log\left(\frac{g\,\mathrm{rd}_E}{2\pi}\right)-\frac{15}{2}\log b,
```

where $`w^{\mathrm{nom}}`$ is the [nominal weight](../definitions/grh_nominal_weight.md), $`\Phi_E`$ is the set of infinite places of $`E`$, $`f=\#\Phi_E`$, $`g=g_0g_1`$ and $`\mathrm{rd}_E`$ is the root discriminant of $`E`$, all as in that definition. Then

```math
m\log b\le\lambda_N\le 29\,m\log b.
```

## Proof

Write $`X=\log x`$, $`X_1=\log x_1`$ and $`L=\log b`$ for the stored logarithms of the scales of $`D`$, $`s`$ for its exponent, $`c`$ for the [parameter constant](../definitions/grh_parameters_c.md) of $`P`$, and $`N_1=N_0T`$ with $`T=3^{a_s}2^s`$, $`a_s=\lfloor\log_3 s\rfloor+5`$, for the cyclotomic order of $`E`$. All summands in the definition of $`c`$ are nonnegative: the first one is a natural number by [the jet-conjugate generator theorem](grh_exists_is_jet_conjugate_generator.md). Hence

```math
c\ge 2d+6,\qquad c\ge N_0\ge 18480,\qquad c\ge\bigl|\log|\Phi_{N_0}'(w)|\bigr|\ \text{ for every primitive }{N_0}\text{-th root of unity } w\in\mathbb C .
```

**Size of the scales.** By the definition of an [admissible datum](../definitions/grh_data_2.md), $`s=22(k+1)`$ and $`m=2^{k+1}`$ for some $`k\in\mathbb N`$, $`s\le 32X`$, $`10^{12}c\le\log L`$, $`100\log L\le X`$, $`10^6X\le X_1`$ and $`10^6X_1\le L`$, and $`\exp(X/2)\le m\le 2\exp(X/2)`$. In particular $`X\ge 22/32>0`$, $`0< X\le X_1\le L`$, $`\log L\ge 10^{12}c`$, and

```math
X\ge 100\log L\ge 10^{14}c .
```

So $`X`$ and $`L`$ are enormous; we use freely that $`X\ge 10^{18}`$, that $`\log(32X)+30\le X/2`$, and that $`L\ge 10^{12}X`$. Also $`m\ge\exp(X/2)\ge 10`$, so $`m-1\ge 0`$, and $`b=e^L\ge 2`$.

**The nominal weights.** Write $`a=N_1\lceil xb/N_1\rceil`$ for the natural number of $`D`$. By [the rounding bound](grh_round_up_mem_icc.md) applied to $`xb=e^{X+L}`$, we have $`xb\le a\le xb+N_1`$. By [the interval bound for the nominal weight](grh_nominal_weight_mem_icc.md), $`a/x_1\le w^{\mathrm{nom}}(v)\le a/x`$ for every $`v\in\Phi_E`$. Since $`x\ge 1`$ and $`X_1\le L`$,

```math
w^{\mathrm{nom}}(v)\ge \frac{xb}{x_1}\ge \frac{b}{x_1}=e^{L-X_1}\ge 1 .
```

On the other side, $`\log N_1\le \log N_0+a_s\log 3+s\log 2\le c+\log s+6+s\le c+64X+6\le L`$, so $`N_1\le b`$ and

```math
w^{\mathrm{nom}}(v)\le \frac{xb+N_1}{x}\le b+N_1\le 2b\le b^2 .
```

Hence $`0\le\log w^{\mathrm{nom}}(v)\le 2L`$ for every $`v`$. The CM field $`E`$ has at least one infinite place, so $`f\ge 1`$, and averaging gives

```math
0\le A:=\frac1f\sum_{v\in\Phi_E}\log w^{\mathrm{nom}}(v)\le 2L .
```

**The product of the two primes.** Each prime $`g_i`$ of $`D`$ lies in $`[b^{10},b^{11}]`$, so $`g=g_0g_1\in[b^{20},b^{22}]`$, that is, $`20L\le\log g\le 22L`$.

**Claim.** $`10X\le\log\mathrm{rd}_E\le 12X`$.

*Proof of the claim.* Let $`\zeta\in\mathcal O_E`$ be the chosen primitive $`N_1`$-th root of unity and $`\alpha=\Phi_{N_1}'(\zeta)\sqrt{-d}`$. By [the computation of the different](grh_different_eq_span_rel_different_gen_mul.md), $`\mathfrak D_{E/\mathbb Q}=(\alpha)`$. The absolute norm of the different is $`|d_E|`$, and by [the norm of a principal ideal](../library/neukirch_algebraic_number_theory/assets/lib_norm_of_principal_ideal.md) it equals $`|N_{E/\mathbb Q}(\alpha)|`$. As $`E`$ is totally complex, $`[E:\mathbb Q]=2f`$ and the $`2f`$ embeddings come in $`f`$ conjugate pairs, one pair for each $`v\in\Phi_E`$ with chosen embedding $`\tau_v`$. Therefore

```math
\mathrm{rd}_E^{\,2f}=|d_E|=\prod_{v\in\Phi_E}|\tau_v(\alpha)|^2,\qquad \log\mathrm{rd}_E=\frac1f\sum_{v\in\Phi_E}\log|\tau_v(\alpha)| .
```

Every prime factor of $`T`$ is $`2`$ or $`3`$, and both divide $`N_0`$ because $`18480\mid N_0`$. Hence $`\Phi_{N_1}(Y)=\Phi_{N_0}(Y^T)`$ in $`\mathbb Z[Y]`$, and $`\Phi_{N_1}'(Y)=TY^{T-1}\Phi_{N_0}'(Y^T)`$. For each $`v`$, $`\zeta_v=\tau_v(\zeta)`$ is a primitive $`N_1`$-th root of unity in $`\mathbb C`$ and $`w_v=\zeta_v^T`$ is a primitive $`N_0`$-th root of unity, so

```math
\log|\tau_v(\alpha)|=\log T+\log|\Phi_{N_0}'(w_v)|+\tfrac12\log d .
```

The middle term lies in $`[-c,c]`$ and $`0\le\frac12\log d\le d\le c`$. Now $`\log T=s\log 2+a_s\log 3`$. Since $`\log m=(k+1)\log 2\in[X/2,X/2+\log 2]`$, we get $`s\log 2=22(k+1)\log 2\in[11X,11X+22\log 2]`$, while $`0\le a_s\log 3\le\log s+5\log 3\le\log(32X)+6`$. Altogether

```math
11X-c\le\log\mathrm{rd}_E\le 11X+\log(32X)+22+2c ,
```

and $`c\le X/10^{14}`$ together with $`\log(32X)+30\le X/2`$ gives $`10X\le\log\mathrm{rd}_E\le 12X`$. This proves the claim.

**The second logarithm.** Put $`Q=g\mathrm{rd}_E/(2\pi)>0`$. Since $`1<2\pi< e^2`$,

```math
20L+10X-2\le\log Q\le 22L+12X .
```

As $`L\ge 10^{12}X`$ and $`X>0`$, this gives $`2L\le\log Q\le 27L`$.

**Conclusion.** By definition $`\lambda_N=mA+(m-1)\log Q-\tfrac{15}{2}L`$, with $`m\ge 10`$ and $`m-1\ge0`$. Using the lower bounds $`A\ge 0`$ and $`\log Q\ge 2L`$,

```math
\lambda_N\ge 2(m-1)L-\tfrac{15}{2}L=\Bigl(2m-\tfrac{19}{2}\Bigr)L\ge mL ,
```

because $`m\ge 19/2`$ and $`L>0`$. Using the upper bounds $`A\le 2L`$ and $`\log Q\le 27L`$,

```math
\lambda_N\le 2mL+27(m-1)L-\tfrac{15}{2}L=\Bigl(29m-\tfrac{69}{2}\Bigr)L\le 29mL .
```

Hence $`m\log b\le\lambda_N\le 29\,m\log b`$.

## Formalization

```lean
/-- The number λ = `Data.logLevelTarget` satisfies m log b ≤ λ ≤ 29 m log b. -/
lemma logLevelTarget_mem_Icc : D.logLevelTarget ∈ Set.Icc (D.m * D.logB) (29 * D.m * D.logB)
```
