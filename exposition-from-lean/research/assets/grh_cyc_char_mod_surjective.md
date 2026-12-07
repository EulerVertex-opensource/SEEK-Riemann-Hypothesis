---
type: lemma
title: "Surjectivity of the cyclotomic character over the rationals"
status: draft
source:
  kind: note
depends_on: [lib_cyclotomic_galois_group, lib_extension_isomorphism_algebraically_closed]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cycCharMod_surjective"
  module: "Lib.ClassField.Places.CyclotomicCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/CyclotomicCharacter.lean"
  lines: "158-159"
  statement_hash: "a1e61eb9343d"
  proof_hash: "04c649b04d24"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. For every natural number $`N\ne 0`$, the cyclotomic character modulo $`N`$

```math
\bar\chi_N\colon \mathrm{Gal}(\Omega/\mathbb Q)\longrightarrow (\mathbb Z/N\mathbb Z)^\times
```

is surjective. For $`N=1`$, the target is the trivial group.

## Proof

For $`N=1`$ the target is the trivial group, so let $`N\ge2`$ and fix a primitive $`N`$-th root of unity $`\zeta\in\Omega`$. For $`\gamma\in\mathrm{Gal}(\Omega/\mathbb Q)`$, the value $`\bar\chi_N(\gamma)`$ is the class $`a\in(\mathbb Z/N\mathbb Z)^\times`$ with $`\gamma(\zeta)=\zeta^a`$. By [Galois group of a cyclotomic field](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_galois_group.md), for every $`a\in(\mathbb Z/N\mathbb Z)^\times`$ there is an automorphism $`\sigma_a`$ of $`\mathbb Q(\zeta)`$ with $`\sigma_a(\zeta)=\zeta^a`$. The field $`\Omega`$ is an algebraic closure of $`\mathbb Q(\zeta)`$, so by [extending an isomorphism to algebraically closed fields](../library/lang_algebra/assets/lib_extension_isomorphism_algebraically_closed.md), with transcendence degree $`0`$ on both sides, $`\sigma_a`$ extends to an automorphism $`\gamma`$ of $`\Omega`$. Then $`\gamma(\zeta)=\zeta^a`$, so $`\bar\chi_N(\gamma)=a`$, and $`\bar\chi_N`$ is surjective.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/CyclotomicCharacter.lean#L158-L159)

```lean
lemma cycCharMod_surjective : Surjective (cycCharMod (Γ := Gal(_root_.Ω/ℚ)) _root_.Ω N) := by
  simp [← range_eq_top, eq_top_of_card_eq, ↓← index_ker, ← finrank_fixedFieldOf, Rat.finrank N]
```
