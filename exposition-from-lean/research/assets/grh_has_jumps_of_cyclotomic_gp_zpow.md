---
type: lemma
title: "Hodge–Tate jumps of a scalar cyclotomic power"
status: draft
source:
  kind: note
depends_on: [grh_has_jumps_of_rows]
uses_definitions: [grh_has_jumps, grh_crystalline_chi, grh_the_prime, grh_over_gp, grh_cyc_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "hasJumps_of_cyclotomicGp_zpow"
  module: "Lib.PadicHodge.Crystalline.Jumps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Jumps.lean"
  lines: "132-135"
---

## Statement

Let $`p`$ be a [prime](../definitions/grh_the_prime.md), let $`R`$ be a commutative $`\mathbb{Z}_p`$-algebra algebraic over $`\mathbb{Z}_p`$, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ [with open image](../definitions/grh_over_gp.md). Let $`T`$ be a finite free $`R`$-module whose $`\mathbb{Z}_p`$-scalar action is induced by its $`R`$-action. Let $`\gamma\colon R\to\mathbb{C}_p`$ be a $`\mathbb{Z}_p`$-algebra homomorphism and let $`\rho`$ be a representation of $`\Gamma`$ on $`T`$ by $`R`$-linear automorphisms.

Write $`\chi=\chi_{G_p}\circ j\colon\Gamma\to\mathbb{Z}_p^\times`$ for the [cyclotomic character](../definitions/grh_crystalline_chi.md) on $`\Gamma`$, where $`\chi_{G_p}`$ is the $`p`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) of $`G_p`$. Fix an integer $`c`$ and suppose that for every $`g\in\Gamma`$ and $`x\in T`$,
```math
\rho(g)(x)=\chi(g)^c\cdot x,
```
where the underlying $`\mathbb{Z}_p`$-scalar of the unit $`\chi(g)^c`$ acts on $`T`$. Then $`\rho`$ [has Hodge–Tate jumps](../definitions/grh_has_jumps.md) at $`\gamma`$ given by $`-c`$ with multiplicity $`\mathrm{finrank}_R(T)`$ (the rank of the finite free $`R`$-module $`T`$) and zero multiplicity at every other integer.

## Proof

The homomorphism $`\gamma`$ ensures that $`R`$ is nontrivial. Choose a finite $`R`$-basis of $`T`$. After applying $`\gamma`$ entrywise, the matrix of $`\rho(g)`$ is $`\chi(g)^c I`$ over $`\mathbb{C}_p`$ because $`\gamma`$ preserves $`\mathbb{Z}_p`$-scalars. Apply [the Hodge–Tate row criterion](../assets/grh_has_jumps_of_rows.md) with the identity matrix $`I`$ and weight $`k_i=-c`$ for every row $`i`$. The Galois action fixes the entries of $`I`$, and the factor $`\chi(g)^{-k_i}=\chi(g)^c`$ gives the required row identity for every $`g`$, hence also near the identity. The criterion gives one copy of $`-c`$ per basis vector.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Jumps.lean#L132-L135)

```lean
lemma hasJumps_of_cyclotomicGp_zpow c (h : ∀ g x, ρ g x = (χ g ^ c).1 • x) :
  HasJumps ρ γ (.replicate (finrank R T) (-c))
  := have := γ.domain_nontrivial; by simpa using (hasJumps_of_rows (finBasis ..) 1 (-c) (by
    simp_all [LinearMapClass.map_smul_of_tower (S := R), eq_comm, one_apply, apply_ite])).1
```
