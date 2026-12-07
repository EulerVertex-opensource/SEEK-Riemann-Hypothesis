---
type: definition
title: "Level modulus attached to a system of chosen and twist places"
status: draft
depends_on: [grh_level_places, grh_modulus_2, grh_is_conj_apart]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "LevelPlaces.levelModulus"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "139-142"
  statement_hash: "0082fc53e632"
  proof_hash: "8266294ba934"
uses_definitions: []
---

## Statement

Plain description: for a level-place datum $`S`$, an exponent $`c`$ and a flag $`b\in\{\text{true},\text{false}\}`$, $`\mathfrak m_S(c,b)`$ is the modulus whose ideal is the $`c`$-th power of the product of the chosen primes, multiplied by the product of the twist primes if $`b`$ is true and by $`1`$ otherwise. We write $`\mathfrak m_S(c)=\mathfrak m_S(c,\text{true})`$ for the default value of the flag.

Scope and conventions: $`E`$ is a CM number field. Let $`S`$ be a [datum of chosen and twist places](grh_level_places.md) of $`E`$. It consists of finite index sets $`A`$ (chosen) and $`B`$ (twist), with maps $`\mathfrak p : A \to \Sigma_f(E)`$ and $`\mathfrak q : B \to \Sigma_f(E)`$, where $`\Sigma_f(E)`$ is the set of finite places of $`E`$. It also requires that the combined family $`A \sqcup B \to \Sigma_f(E)`$ be [injective with no place conjugate to another](grh_is_conj_apart.md). A finite place is identified with its underlying prime ideal of $`\mathcal O_E`$. The exponent $`c`$ is a natural number, and the flag $`b`$ has default value true.

Definition (see [moduli](grh_modulus_2.md)):

```math
\mathfrak m_S(c,b) := \text{the modulus with ideal } I,
```

where

```math
I \;=\; \Big(\prod_{i\in A} \mathfrak p_i\Big)^{c}\cdot\begin{cases}\prod_{j\in B} \mathfrak q_j & b=\text{true}\\ (1) & b=\text{false}\end{cases}\ \subseteq \mathcal O_E .
```

The two properties required of a modulus hold for $`I`$:

- $`I\neq 0`$;
- for every finite place $`w`$, $`I\subseteq w`$ implies $`I\nsubseteq \bar w`$. Here $`\bar w`$ is the conjugate place.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L139-L142)

```lean
noncomputable def LevelPlaces.levelModulus (S : LevelPlaces E) c (b : _ := true) := Modulus.mk
    ((∏ i, (S.chosenPlace i).1) ^ c * ite b (∏ i, (S.twistPlace i).1) 1)
  (by simp [← absNorm_eq_zero_iff, prod_eq_zero_iff, ite_eq_iff]) (by rcases S.apart, c, b with ⟨⟨⟩,
  ⟨⟩, ⟨⟩⟩ <;> simp_all [IsPrime.mul_le, pow_le_iff, _root_.prod_places_le_iff, ne_top] <;> grind)
```
