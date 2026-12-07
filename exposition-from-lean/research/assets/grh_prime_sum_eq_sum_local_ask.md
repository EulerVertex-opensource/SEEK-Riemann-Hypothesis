---
type: lemma
title: "Prime-sum decomposition into local asks"
status: draft
source:
  kind: note
depends_on: [grh_nominal_weight_mem_icc, grh_nat_le_of_has_log_bound, grh_has_log_bound_rules, grh_round_up_mem_icc, grh_has_log_bound_scales]
uses_definitions: [grh_data_x1, grh_data_a, grh_data_prime_sum, grh_local_ask, grh_lambda_class, grh_parameters_2, grh_data_2, grh_nominal_weight, grh_data_x_2, grh_data_b, grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.primeSum_eq_sum_localAsk"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "29-39"
  statement_hash: "77df8ad1963f"
  proof_hash: "0e8d6f85af4a"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`x_1`$ for the [scale](../definitions/grh_data_x1.md) $`x_1`$ and $`a`$ for the [natural number](../definitions/grh_data_a.md) $`a`$ of $`D`$. For every $`U\in\mathbb N`$ with $`\lceil x_1\rceil_+\le U`$, every $`y\in\mathbb R`$, and every infinite place $`\sigma\in\Phi`$ of the field $`E`$ of $`D`$, if $`y\le a`$ with $`a`$ viewed as a real number, then the [weighted prime sum](../definitions/grh_data_prime_sum.md) and the [local asks](../definitions/grh_local_ask.md) satisfy

```math
\mathrm{Ask}_\sigma(y)
=\sum_{\substack{p\in\mathbb N,\ p< U\\p\ \mathrm{prime}}}
2\,\mathrm{ask}_{D,p}(y,\sigma)\,\log p.
```

Here $`\lceil x_1\rceil_+`$ is the natural-number ceiling, which agrees with the ordinary ceiling because $`x_1>0`$.

## Proof

Put $`L=\lceil x_1\rceil_+`$. Write $`\chi(\nu)=\chi_K(\nu)=\left(\frac{\nu}{d}\right)`$ for the quadratic character modulo $`d`$, evaluated on the residue class of $`\nu`$ modulo $`d`$. Let $`w=w^{\mathrm{nom}}`$ be the [nominal weight](../definitions/grh_nominal_weight.md), and for an integer $`j`$ let $`\sigma_j`$ be the infinite place attached to $`j`$. For each positive integer $`\nu`$, set

```math
B_\nu=\max\!\left\{\frac{y}{\nu}-w\bigl(\sigma_{-\nu}\sigma\bigr),0\right\}.
```

The congruence condition in the [weighted von Mangoldt function](../definitions/grh_lambda_class.md) $`\lambda_{d,1}`$ is automatic modulo $`1`$. Thus, writing $`\Lambda`$ for the von Mangoldt function, the definition of $`\mathrm{Ask}_\sigma(y)`$ gives the sum of $`\Lambda(\nu)(1-\chi(\nu))B_\nu`$ over the natural numbers $`1\le\nu\le a`$.

Let $`x`$ and $`b`$ be the [first scale](../definitions/grh_data_x_2.md) and the [weight scale](../definitions/grh_data_b.md) of $`D`$. The tower exponent $`s`$ is a positive multiple of $`22`$, so $`s\le32\log x`$ gives $`\log x\ge22/32`$. The scale inequalities $`10^6\log x\le\log x_1`$ and $`10^6\log x_1\le\log b`$ then give $`\log x_1>1`$ and
```math
\log x_1+1<10^6\log x_1\le\log b\le\log b+\log x.
```

Since $`x_1=\exp(\log x_1)`$, the [logarithmic bound rules, parts 3, 4, 6 and 16](grh_has_log_bound_rules.md) give upper exponents $`\log x_1`$ for $`x_1`$ and $`|x_1|`$, $`0`$ for $`1`$, and $`\max\{\log x_1,0\}+1=\log x_1+1`$ for $`|x_1|+1`$. [Part 15 of the same rules](grh_has_log_bound_rules.md) gives this last upper exponent for $`L`$. Since $`x=\exp(\log x)`$ and $`b=\exp(\log b)`$, the exponential and product rules (parts 4 and 5) give $`xb=\exp(\log b+\log x)>0`$, so the [rounding interval bound](grh_round_up_mem_icc.md) applies to $`xb`$. Its lower endpoint gives $`a\ge xb`$, yielding the lower exponent $`\log b+\log x`$ for $`a`$ as in the [rounded-scale bounds, part 18](grh_has_log_bound_scales.md). The [comparison of natural numbers from logarithmic size bounds](grh_nat_le_of_has_log_bound.md) now gives $`L\le a`$.

For every positive $`\nu\ge L`$, we have $`\nu\ge x_1>0`$. Since $`a\ge0`$, the hypothesis on $`y`$ and the lower bound in the [interval bounds for the nominal weight](grh_nominal_weight_mem_icc.md) give

```math
\frac{y}{\nu}\le\frac{a}{\nu}\le\frac{a}{x_1}
\le w\bigl(\sigma_{-\nu}\sigma\bigr).
```

Hence $`B_\nu=0`$ for every such $`\nu`$. The original sum can therefore be taken over $`1\le\nu< L`$. On this range $`\Lambda`$ vanishes except at prime powers $`p^e`$ with $`e\ge1`$, where $`\Lambda(p^e)=\log p`$. Unique factorization gives a unique pair $`(p,e)`$ for each such prime power. Since $`p\le p^e< L\le U`$, regrouping the finite sum gives

```math
\mathrm{Ask}_\sigma(y)
=\sum_{\substack{p\in\mathbb N,\ p< U\\p\ \mathrm{prime}}}
(\log p)\sum_{\substack{e\ge1\\p^e< L}}
\bigl(1-\chi(p^e)\bigr)B_{p^e}.
```

For a prime $`p`$, multiplicativity gives $`\chi(p^e)=\chi(p)^e`$. Since $`p`$ and the parameter $`d`$ are prime, $`p`$ represents zero modulo $`d`$ exactly when $`p=d`$. The [quadratic character](../definitions/grh_chi_k_2.md) is zero on that class and takes values in $`\{1,-1\}`$ on the other classes. If $`p=d`$, then $`\chi(p)=0`$, so $`1-\chi(p^e)=1`$ for every $`e\ge1`$. If $`\chi(p)=1`$, the coefficient is zero for every $`e\ge1`$. If $`\chi(p)=-1`$, it is $`2`$ for odd $`e`$ and zero for even $`e`$. Thus in all cases the coefficient equals $`1-\chi(p)`$ when $`e`$ is odd or $`p=d`$, and is zero otherwise.

For each prime $`p`$, the powers $`p^e`$ eventually reach $`L`$, and every term with $`p^e\ge L`$ vanishes by the bound on $`B_{p^e}`$. The inner sum may therefore be written as

```math
(1-\chi(p))\sum_{\substack{e\ge1\\e\ \mathrm{odd}\ \mathrm{or}\ p=d}} B_{p^e}.
```

The sum has finite support and equals the corresponding infinite sum over $`e\in\mathbb N`$ in the definition of $`\mathrm{ask}_{D,p}`$, where the exponent-zero term is set to zero. The prefactor in $`\mathrm{ask}_{D,p}`$ is $`(1-\chi(p))/2`$, so the displayed expression is $`2\,\mathrm{ask}_{D,p}(y,\sigma)`$. Substitution proves the identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L29-L39)

```lean
/-- For y ≤ a, an infinite place σ and a natural number U ≥ ⌈x₁⌉, Ask(y, σ) = ∑ 2·ask_p(y,
σ)·log p over the primes p < U, with Ask = `Data.primeSum` and ask_p = `Data.localAsk` at p. -/
lemma primeSum_eq_sum_localAsk {U} (hU : ⌈D.x₁⌉₊ ≤ U) {y} σ (hy : y ≤ ↑D.a) :
    D.primeSum y σ = ∑ p ∈ range U with p.Prime, 2 * D.localAsk p y σ * .log p := by
  simp [primeSum, lambdaClass, Unique.eq_default, ← sum_subtype_eq_sum_filter]; set G := fun _ ↦ _
  have h0 : ∀ ν ∉ range ⌈D.x₁⌉₊, G ν = 0 := by simp [G]; grw [← (nominalWeight_mem_Icc ..).1]; bound
  convert tsum_eq_tsum_primes_of_support_subset_prime_powers (summable_of_ne_finset_zero h0) (by
    simp_all [G, vonMangoldt]) <;> rw [tsum_eq_sum]
  grind [(D.nat_le_of_hasLogBound : ⌈D.x₁⌉₊ ≤ D.a), vonMangoldt.map_zero]; congr with ⟨p, hp⟩
  erw [mul_right_comm, ← mul_assoc, ← tsum_mul_left, ← succ_injective.tsum_eq (by aesop)]
  obtain ⟨rfl, _⟩ | ⟨_, ⟨⟩⟩ := @chiK_cases P.d p ⟨hp⟩ _ <;> simp_all [G, neg_one_pow_eq_ite,
    vonMangoldt_apply_pow, vonMangoldt_apply_prime] <;> grind
  simp +contextual (disch := grind [le_self_pow₀, Primes]) [h0]
```
