---
type: lemma
title: "Infinitely many split finite places outside the auxiliary places and their conjugates"
status: draft
source:
  kind: note
depends_on: [grh_eventually_not_mem_star_not_mem, grh_is_split_of_q_prime, lib_degree_one_primes_density_one]
uses_definitions: [grh_aux_pair_2, grh_data_e, grh_data_w, grh_data_2, grh_fin_place, grh_level_places, grh_parameters_2, grh_parameters_e, grh_parameters_k, grh_parameters_n1]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "frequently_isSplit_notMem_places"
  module: "New.Selmer.AptTuples"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTuples.lean"
  lines: "79-81"
  statement_hash: "f12dac9a904e"
  proof_hash: "653d9e9f4092"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) over $`P`$, and let $`E=E_D`$ be the [CM field attached](../definitions/grh_data_e.md) to $`D`$. Let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ with index sets $`r`$ and $`n`$. Write $`S`$ for the set of finite places in the images of the [chosen-place and twist-place maps](../definitions/grh_level_places.md) of $`O`$. There are infinitely many finite places $`w`$ of $`E`$ such that $`\bar w\ne w`$ and $`w\notin S\cup\{\bar v:v\in S\}`$, where $`\bar w`$ denotes the complex conjugate of $`w`$. Here a [finite place](../definitions/grh_fin_place.md) is a nonzero prime ideal of $`\mathcal O_E`$, and $`\bar w\ne w`$ is the condition that $`w`$ splits over the maximal real subfield of $`E`$.

## Proof

Let $`K_P`$ be the [imaginary quadratic field attached](../definitions/grh_parameters_k.md) to $`P`$, let $`N_0`$ be the base cyclotomic order of $`P`$, and let $`s_D`$ be the exponent of $`D`$. The [field](../definitions/grh_parameters_e.md) $`E`$ is obtained from $`K_P`$ by adjoining a primitive root of unity $`\zeta`$ of [order](../definitions/grh_parameters_n1.md) $`N=N_1(P,s_D)`$. Since $`18480`$ divides $`N_0`$ and $`N_0`$ divides $`N`$, we have $`12\mid N`$. Thus $`a=\zeta^{N/4}`$ has order $`4`$ and $`b=\zeta^{N/3}`$ has order $`3`$. Both are algebraic integers since they satisfy the monic equations $`a^4=1`$ and $`b^3=1`$. Complex conjugation inverts roots of unity, so $`\bar a=-a`$, using $`a^2=-1`$, and $`\bar b=b^{-1}`$. Also $`b^2+b+1=0`$, since $`b^3=1`$ and $`b\ne1`$.

Let $`w`$ be a finite place for which $`q(w)=|\mathcal O_E/w|`$ is a rational prime $`p`$. If $`\bar w=w`$, complex conjugation preserves the ideal $`w`$ and induces an automorphism of the residue field $`\mathcal O_E/w`$. This field has $`p`$ elements and equals its prime subfield, so the induced automorphism is the identity. Write $`a_w,b_w`$ for the reductions of $`a,b`$. The equality $`\bar a=-a`$ then gives $`a_w=-a_w`$. Since $`a_w^4=1`$, we can cancel $`a_w`$ from $`2a_w=0`$ and obtain $`2=0`$ in the residue field. Likewise $`\bar b=b^{-1}`$ gives $`b_w^2=1`$. Together with $`b_w^3=1`$, this gives $`b_w=1`$, so reducing $`b^2+b+1=0`$ gives $`3=0`$. No field has both $`2=0`$ and $`3=0`$. Hence for $`E`$, [prime absolute norm implies splitting](grh_is_split_of_q_prime.md), that is, $`\bar w\ne w`$.

For the number field $`E`$, the constant families $`1`$ and $`0`$ on its finite places have prime densities $`1`$ and $`0`$, respectively, computed on the places of prime absolute norm. If there were only finitely many such places, the inequality $`1\le 0`$ would hold at every prime-norm place outside that finite set, vacuously. Comparison of the real parts of the two densities would then give $`1\le 0`$, a contradiction. Thus $`E`$ has [infinitely many places of prime absolute norm](../library/neukirch_algebraic_number_theory/assets/lib_degree_one_primes_density_one.md).

The two families defining $`S`$ have finite index sets, so $`S`$ is finite. Applying [cofinite avoidance](grh_eventually_not_mem_star_not_mem.md) to $`E`$, $`S`$, and the nonzero integer $`1`$, we have $`w\notin S`$ and $`\bar w\notin S`$ for all but finitely many $`w`$. Infinitely many prime-norm places therefore satisfy both exclusions. Each is split by the preceding argument and lies outside $`S\cup\{\bar v:v\in S\}`$ because conjugation is an involution.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTuples.lean#L79-L81)

```lean
lemma _root_.frequently_isSplit_notMem_places (O : AuxPair D.E r n) : ∃ᶠ w in .cofinite, w.IsSplit ∧
  w ∉ O.places.conjClosure := frequently_prime_q.mp
  ((eventually_notMem_star_notMem 1 O.places.toFinset).mono (by grind [isSplit_of_q_prime]))
```
