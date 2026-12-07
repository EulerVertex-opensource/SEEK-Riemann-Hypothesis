---
type: lemma
title: "The product of the finite idele, its conjugate, and the different generator is a unit at every finite place"
status: draft
source:
  kind: note
depends_on: [grh_valuation_map_rel_different_gen, grh_c0_in_e_mul_one_sub, grh_rel_different_gen_dvd_n1, grh_dvd_norm_c0, grh_lt_d, grh_rel_different_gen_ne_zero, grh_star_c0_in_e]
uses_definitions: [grh_parameters_alpha, grh_rel_different_gen, grh_parameters_n1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.v_alpha_mul_relDifferentGen"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "211-217"
  statement_hash: "05a2e5907ff4"
  proof_hash: "d0bdfa7cb002"
---

## Statement

Let $`P=(N_0,d)`$ consist of natural numbers with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, and put $`N_1=N_1(P,s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ at $`s=0`$. Set $`K=\mathbb Q(i\sqrt d)`$ and let $`E=E(P,s)`$ be the cyclotomic field of order $`N_1`$ over $`K`$. Write $`\zeta`$ for the chosen primitive $`N_1`$th root of unity in $`E`$, $`\delta=\delta_{E/K}=\Phi_{N_1}'(\zeta)`$ for the specified [generator of the relative different](../definitions/grh_rel_different_gen.md), and $`c_0\in\mathcal O_E`$ for the image of $`(1+i\sqrt d)/2`$ in $`\mathcal O_E`$. Let $`\alpha=\alpha(P,s)`$ be the [finite idele](../definitions/grh_parameters_alpha.md) whose component at a finite place $`u`$, corresponding to the nonzero prime ideal $`\mathfrak p_u`$ of $`\mathcal O_E`$, is $`\delta^{-1}`$ if $`c_0\in\mathfrak p_u`$ and $`1`$ otherwise, with these values taken in the completion $`E_u`$.

For every finite place $`w`$ of $`E`$, the multiplicative valuation $`v_w`$ on $`E_w`$ satisfies

```math
v_w\bigl((\alpha\overline\alpha\,\delta)_w\bigr)=1,
```

where the bar denotes the involution on finite adeles induced by complex conjugation on $`E`$, and $`\delta`$ is embedded diagonally.

## Proof

Fix $`P`$, $`s`$, and $`w`$. Write $`\bar w`$ for the conjugate place and put $`t=v_w(\delta)`$, using the same notation for an element of $`E`$ and its image in $`E_w`$. By [nonvanishing of the relative different generator](grh_rel_different_gen_ne_zero.md), $`t\ne 0`$. The definition of $`\alpha`$ uses an idempotent whose $`w`$-component is $`1`$ if $`c_0\in\mathfrak p_w`$ and $`0`$ otherwise. Thus $`v_w(\alpha_w)=t^{-1}`$ in the first case and $`1`$ in the second.

By the definition of the conjugation on finite adeles, as the map on finite adeles induced by complex conjugation, the $`w`$-component of $`\overline\alpha`$ is obtained by applying the local conjugation map $`E_{\bar w}\to E_w`$ to $`\alpha_{\bar w}`$. This map preserves the multiplicative valuation, since complex conjugation preserves the valuation on finite-place completions. By membership in a conjugate finite-place ideal and [the complex conjugate](grh_star_c0_in_e.md) of $`c_0`$, the condition $`c_0\in\mathfrak p_{\bar w}`$ is equivalent to $`1-c_0\in\mathfrak p_w`$. Moreover, finite-place valuations under complex conjugation give $`v_{\bar w}(\delta)=v_w(\overline\delta)`$, by applying that result at $`w`$ to $`\overline\delta`$ and using involutivity. Applying [the invariance of the valuations](grh_valuation_map_rel_different_gen.md) of $`\delta_{E/K}`$ under injective endomorphisms to the injective conjugation endomorphism of $`\mathcal O_E`$ gives $`v_w(\overline\delta)=t`$. Consequently $`v_w((\overline\alpha)_w)=t^{-1}`$ if $`1-c_0\in\mathfrak p_w`$ and $`1`$ otherwise. The two membership conditions cannot both hold, since $`c_0+(1-c_0)=1`$ and $`\mathfrak p_w`$ is proper.

It remains to prove that $`\delta\in\mathfrak p_w`$ forces at least one of the two membership conditions. Put $`m=\lfloor(d+1)/4\rfloor`$. The divisibility $`N_0\mid 2(d+1)`$ forces $`N_0>0`$, so $`N_1>0`$. Also $`m>0`$ because [the prime parameter exceeds](grh_lt_d.md) $`64`$. Each rational prime $`p`$ dividing $`N_1`$ divides $`m`$, since [every prime divisor](grh_dvd_norm_c0.md) of $`N_1`$ divides $`\lfloor(d+1)/4\rfloor`$. If $`p^e`$ is the exact power of $`p`$ dividing $`N_1`$, then $`e\le p^e\le N_1`$, and $`p^e`$ therefore divides $`m^{N_1}`$. Prime factorization gives $`N_1\mid m^{N_1}`$, including the case $`N_1=1`$. Passing to $`\mathcal O_E`$, transitivity with [the divisibility](grh_rel_different_gen_dvd_n1.md) $`\delta_{E/K}\mid N_1`$ gives $`\delta\mid m^{N_1}`$. Hence $`\delta\in\mathfrak p_w`$ implies $`m^{N_1}\in\mathfrak p_w`$, and primeness with $`N_1>0`$ gives $`m\in\mathfrak p_w`$. By [the product formula](grh_c0_in_e_mul_one_sub.md) for $`c_0`$ and its complement, the image of $`m`$ is $`c_0(1-c_0)`$. Applying primeness again gives $`c_0\in\mathfrak p_w`$ or $`1-c_0\in\mathfrak p_w`$.

If either membership condition holds, exactly one of the two idele factors has the prescribed valuation $`t^{-1}`$ and the other has valuation $`1`$, so multiplicativity gives $`t^{-1}t=1`$ for the product. If neither holds, the preceding implication gives $`\delta\notin\mathfrak p_w`$. An algebraic integer outside $`\mathfrak p_w`$ has order zero at $`w`$, since it is a unit in the localization at $`\mathfrak p_w`$, and thus has multiplicative valuation $`1`$ in the completion. Both idele factors also have valuation $`1`$ in this case, so the product again has valuation $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L211-L217)

```lean
/-- At every finite place w of E, the w-component of α·ᾱ·P'(ζ) is a unit, where α = `Parameters.α`
and P'(ζ) = `Parameters.relDifferentGen` generates the different of E/K. -/
lemma Parameters.v_alpha_mul_relDifferentGen w :
  Valued.v ((P.α s * star (P.α s).1 * P.relDifferentGen s) w) = 1 := by
  simp [-star_add]
  split_ifs <;> simp_all [w.1.sub_mem_iff_left, valuation_map_relDifferentGen _ star_injective _ ▸
    valuation_star w _, one_notMem, mt (w.2.2 ∘ (c₀InE_mul_one_sub ..).substr ∘ w.2.mem_of_pow_mem
    (P.N₁ s) ∘ mem_of_dvd _ (.trans relDifferentGen_dvd_N₁
    (mod_cast .natCast (by grind [(N₁ ..).dvd_pow_self_iff out, dvd_norm_c₀, lt_d]))))]
```
