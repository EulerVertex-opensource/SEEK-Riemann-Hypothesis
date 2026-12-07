---
type: lemma
title: "The set of primes dividing π is a split level at N"
status: draft
source:
  kind: note
depends_on: [grh_mem_pi_places, grh_v_n_eq_exp_neg_one, grh_n_mod_eq_one, grh_pi_mul_star, grh_q_eq_of_mod_eq_one, grh_star_mem_iff]
uses_definitions: [grh_is_split_level, grh_pi_places, grh_data_n_2, grh_cyclo_conductor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isSplitLevel_piPlaces"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "30-32"
  statement_hash: "ed6e604b3312"
  proof_hash: "43985702a73a"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data over $`P`$. Let $`E`$ be the CM field of $`D`$ with its CM type, let $`N`$ be the [chosen level](../definitions/grh_data_n_2.md), a prime with $`N\equiv 1\pmod{N_1d}`$, and let $`\pi\in\mathcal O_E`$ be the chosen algebraic integer with $`\pi\overline\pi=N`$. Let $`\mathcal P_\pi`$ be the [finite set of finite places](../definitions/grh_pi_places.md) (nonzero primes) $`w`$ of $`E`$ with $`\pi\in w`$. Then $`\mathcal P_\pi`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$. That is:

1. for every $`w\in\mathcal P_\pi`$, the conjugate place $`\bar w`$ is not in $`\mathcal P_\pi`$;
2. every $`w\in\mathcal P_\pi`$ has absolute norm $`N`$;
3. for every $`w\in\mathcal P_\pi`$, the valuation of $`N`$ in $`E_w`$ is $`v_w(N)=\exp(-1)`$, so $`N`$ is a uniformiser;
4. for every finite place $`w`$, $`N\in w`$ if and only if $`w\in\mathcal P_\pi`$ or $`\bar w\in\mathcal P_\pi`$.

## Proof

Setup. $`N`$ is prime, since it is chosen as a prime in a logarithmic window. Write $`p=N`$. The [congruence of the chosen level modulo the cyclotomic conductor](grh_n_mod_eq_one.md) gives $`N\equiv 1\pmod{N_1d}`$, where the [cyclotomic conductor](../definitions/grh_cyclo_conductor.md) is $`N_1\cdot d`$. Together with $`\pi\overline\pi=N`$ ([the chosen algebraic integer times its conjugate equals the level](grh_pi_mul_star.md)), these are the hypotheses of the [residue field size at primes congruent to one modulo](grh_q_eq_of_mod_eq_one.md) $`N_1d`$ and of the fact that [a finite place above](grh_star_mem_iff.md) $`p`$ contains exactly one of an algebraic integer and its conjugate. By [membership](grh_mem_pi_places.md) in $`\mathcal P_\pi`$, $`w\in\mathcal P_\pi`$ if and only if $`\pi\in w`$. By membership in a conjugate finite-place ideal applied to $`x=\pi`$, $`\pi\in\bar w`$ if and only if $`\overline\pi\in w`$. So

```math
\bar w\in\mathcal P_\pi\iff\overline\pi\in w.\qquad(\ast)
```

(4) We have $`N=\pi\overline\pi`$ in $`\mathcal O_E`$, and $`w`$ is a prime ideal. So $`N\in w`$ if and only if $`\pi\in w`$ or $`\overline\pi\in w`$. By membership in $`\mathcal P_\pi`$ and $`(\ast)`$ this is $`w\in\mathcal P_\pi`$ or $`\bar w\in\mathcal P_\pi`$.

(2) Let $`w\in\mathcal P_\pi`$. Then $`\pi\in w`$, so $`N=\pi\overline\pi\in w`$, because $`w`$ is an ideal. Apply the residue field size result with the prime $`N\equiv 1\pmod{N_1d}`$ and $`N\in w`$. This gives $`q_w=N`$.

(3) For $`w\in\mathcal P_\pi`$ we have $`N\in w`$ as above. Then the [valuation of the chosen level at a finite place above it](grh_v_n_eq_exp_neg_one.md) gives $`v_w(N)=\exp(-1)`$.

(1) Suppose $`w\in\mathcal P_\pi`$ and $`\bar w\in\mathcal P_\pi`$. Then $`\pi\in w`$, and by $`(\ast)`$ $`\overline\pi\in w`$. Apply the exactly-one-of result with $`a=\pi`$ and $`c=1`$. The hypothesis is $`\pi\overline\pi=N\cdot 1`$ with $`\gcd(N,1)=1`$, which holds. It yields $`\overline\pi\in w`$ if and only if $`\pi\notin w`$. Since $`\pi\in w`$, this gives $`\overline\pi\notin w`$, which contradicts $`\overline\pi\in w`$. So $`\bar w\notin\mathcal P_\pi`$.

The four conditions are therefore established, using exactly these facts together with $`N=\pi\overline\pi\in w`$ whenever $`\pi\in w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L30-L32)

```lean
protected lemma isSplitLevel_piPlaces : IsSplitLevel D.piPlaces D.N := by grind [IsSplitLevel,
  mem_piPlaces, mem_star_place, v_N_eq_exp_neg_one, π, mul_comm, P.q_eq_of_modEq_one D.N_modEq_one,
  mul_mem_left, P.star_mem_iff D.N_modEq_one _ ⟨1, by simpa using D.π_mul_star⟩]
```
