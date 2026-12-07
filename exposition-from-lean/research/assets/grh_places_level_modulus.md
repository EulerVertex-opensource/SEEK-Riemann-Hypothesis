---
type: lemma
title: "Finite places of the level modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_level_places, grh_level_modulus]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "places_levelModulus"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "144-146"
  statement_hash: "64e5c859768d"
  proof_hash: "ebb366cd6224"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$, and identify its finite places with the nonzero prime ideals of $`\mathcal O_E`$. Let $`S`$ be a [datum of chosen and twist places](../definitions/grh_level_places.md) consisting of two finite index sets $`I`$ and $`J`$ and two families of finite places $`u\colon I\to\Sigma_f`$ and $`v\colon J\to\Sigma_f`$, where $`\Sigma_f`$ is the set of finite places of $`E`$. The combined map $`u\sqcup v`$ on the disjoint union $`I\sqcup J`$ is injective, and the complex conjugate of any place in either family is different from every place in both families, including itself.

Let $`c\in\mathbb N`$ satisfy $`c\ne 0`$. With the default value of its flag, the [level modulus](../definitions/grh_level_modulus.md) $`\mathfrak m_S(c)`$ has underlying ideal
```math
\mathfrak m=\left(\prod_{i\in I}u(i)\right)^c\prod_{j\in J}v(j),
```
where an empty product is the unit ideal. Its set of finite places $`\mathrm{places}(\mathfrak m_S(c))`$ is exactly the range of $`u\sqcup v`$. In other words,
```math
\{\mathfrak p\in\Sigma_f:\mathfrak m\subseteq\mathfrak p\}
=\{u(i):i\in I\}\cup\{v(j):j\in J\}.
```

## Proof

Since $`c\ge1`$, a prime ideal contains $`\mathfrak m`$ if and only if it contains one of the prime factors $`u(i)`$ or $`v(j)`$. Nonzero primes of the Dedekind domain $`\mathcal O_E`$ are maximal, so such a containment holds only when the prime equals that factor.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L144-L146)

```lean
lemma places_levelModulus [IsCMField E] {S : LevelPlaces E} {c : ℕ} [NeZero c] :
  (S.levelModulus c).places = range (S.chosenPlace ⊕ᵥ S.twistPlace) :=
  Set.ext (·.2.mul_le.trans (by simp [pow_le_iff NeZero.out, _root_.prod_places_le_iff]))
```
