---
type: definition
title: "Frobenius datum at a finite place of an embedded number field"
status: draft
depends_on: [grh_embedded_number_field]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "FrobeniusDatum"
  module: "Lib.ClassField.Chebotarev.FrobeniusFilter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Chebotarev/FrobeniusFilter.lean"
  lines: "45-47"
  statement_hash: "9c3b9336eeb2"
  proof_hash: "778b4d99ede6"
uses_definitions: [grh_closure_place, grh_fin_place, grh_is_frob_2, grh_is_place_over_2]
---

## Statement

A Frobenius datum for $`E`$ is a finite place of $`E`$ together with a valuation subring of $`\Omega`$ lying over it and an element of $`\mathrm{Gal}(\Omega/E)`$ whose inverse acts as a $`q`$-power Frobenius at that valuation subring.

**Scope and conventions.** $`E`$ is an [embedded number field](grh_embedded_number_field.md), so $`E`$ is a number field with an $`E`$-algebra structure on the fixed field $`\Omega`$. Here $`\mathcal O_E`$ is the ring of integers of $`E`$. $`\Sigma_f`$ is the set of finite places of $`E`$, the height-one primes of $`\mathcal O_E`$, that is, the nonzero prime ideals. $`\mathrm{Spv}(\Omega)`$ is the set of valuation subrings of $`\Omega`$. For $`w\in\Sigma_f`$, write $`\mathfrak p_w`$ for its prime ideal and $`q_w=\mathrm{N}(\mathfrak p_w)=|\mathcal O_E/\mathfrak p_w|`$ for its absolute norm. For a valuation subring $`A\subseteq\Omega`$, $`v_A`$ denotes its valuation.

**Definition.** We write $`\mathsf{Frob}(E)`$ for the set of Frobenius data of $`E`$. A Frobenius datum $`(w,A,s)\in\mathsf{Frob}(E)`$ consists of the following data, each allowed to depend on the previous ones, in this order:

- a finite place $`w\in\Sigma_f`$,
- a valuation subring $`A\in\mathrm{Spv}(\Omega)`$,
- an element $`s\in\mathrm{Gal}(\Omega/E)`$, its Frobenius element.

It is required that:

- $`q_w`$ is prime;
- $`A`$ lies over $`w`$, i.e.

```math
\forall x\in\mathcal O_E,\quad v_A(\iota(x))<1 \iff x\in\mathfrak p_w,
```

where $`\iota:E\to\Omega`$ is the structure map of the $`E`$-algebra $`\Omega`$;
- $`s^{-1}`$ is a $`q_w`$-Frobenius at $`A`$, i.e. with $`\sigma=s^{-1}`$,

```math
\sigma\in D_A\ \wedge\ \forall x\in\Omega,\ v_A(x)\le 1\Rightarrow v_A(\sigma x-x^{q_w})<1 .
```

Here $`D_A`$ is the decomposition group of $`A`$ in $`\mathrm{Gal}(\Omega/E)`$, the group to which $`s^{-1}`$ belongs.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Chebotarev/FrobeniusFilter.lean#L45-L47)

```lean
structure FrobeniusDatum (E : Type) [Field E] [EmbeddedNumberField E] where
  (w : FinPlace E) (valRing : ClosurePlace) (frob : Gal(Ω/E)) (prime_q : w.q.Prime) (isPlaceOver :
    IsPlaceOver valRing w) isFrob : IsFrob valRing w.q frob⁻¹
```
