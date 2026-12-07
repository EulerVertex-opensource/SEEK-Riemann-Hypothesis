---
type: definition
title: "Chosen power embedding of the cyclic group into the group of units"
status: draft
depends_on: [grh_discrete_units]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "rootPowHom"
  module: "Lib.ClassField.Places.CyclotomicCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/CyclotomicCharacter.lean"
  lines: "137-140"
  statement_hash: "8042923ab161"
  proof_hash: "1808fdc7394f"
---

## Statement

Let $`\Omega`$ be an algebraically closed field of characteristic zero, and let $`N`$ be a positive natural number, so that $`\Omega`$ contains a primitive $`N`$-th root of unity. Write the unit group $`\Omega^\times`$ additively, with the discrete topology, as in [the unit group in additive notation](grh_discrete_units.md). In this notation, zero denotes the multiplicative identity, and $`N\cdot y`$ denotes the $`N`$-th power of the underlying unit.

We write $`k\mapsto\zeta_N^{k}`$ for the chosen additive homomorphism $`f\colon\mathbb Z/N\mathbb Z\to\Omega^\times`$ defined below. It is injective, and for every $`y\in\Omega^\times`$,

```math
y\in\mathrm{range}(f)\quad\Longleftrightarrow\quad N\cdot y=0.
```

Let $`\zeta_N`$ be a fixed choice of primitive $`N`$-th root of unity in $`\Omega`$, viewed as a unit. The map is obtained by descending the integer power homomorphism $`k\mapsto\zeta_N^k`$ along reduction modulo $`N`$. For every $`k\in\mathbb Z`$, the underlying unit of $`f([k])`$ is $`\zeta_N^k`$, with negative exponents interpreted using the inverse in $`\Omega^\times`$. The identity $`\zeta_N^N=1`$ makes this formula independent of the representative $`k`$. Injectivity holds because $`\zeta_N`$ is primitive, so $`k\mapsto\zeta_N^k`$ identifies $`\mathbb Z/N\mathbb Z`$ with the subgroup of integer powers of $`\zeta_N`$. The range statement holds because that subgroup consists exactly of the units whose $`N`$-th power is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/CyclotomicCharacter.lean#L137-L140)

```lean
/-- A chosen injective homomorphism ℤ/N → Ω^× (written additively) with image the N-th roots of
unity, together with the proof of these properties. -/
noncomputable def rootPowHom : {f : ZMod N →+ DiscreteUnits Ω // Injective f ∧ ∀ y, y ∈ f.range ↔ N
  • y = 0} := have h := prim.choose_spec.isUnit_unit out; ⟨lift N ⟨zmultiplesHom _ (IsUnit.unit _),
  h.zpow_eq_one⟩, Subtype.val_injective.comp h.zmodEquivZPowers.injective,
  by simpa [intCast_surjective.exists, SetLike.ext_iff] using! h.zpowers_eq⟩
```
