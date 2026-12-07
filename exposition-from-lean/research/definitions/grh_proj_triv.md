---
type: definition
title: "Equivariant projection onto the trivial quotient lattice"
status: draft
depends_on: [grh_ext_lattice, grh_triv_lattice, grh_pairing_side]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.projTriv"
  module: "New.Lift.CupProductBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CupProductBound.lean"
  lines: "36-36"
  statement_hash: "8480b3ea054d"
  proof_hash: "5cedcb79be4d"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Fix chart coefficients $`(O,\zeta)`$ and a [pairing side](grh_pairing_side.md) $`S`$ over them. Write $`Y`$ for its kernel lattice, $`\rho_Y`$ for the action on $`Y`$, $`C`$ for the underlying $`O`$-module of its lattice, and $`\alpha\colon C\to Z^1_f(Y)`$ for its $`O`$-linear map to the crystalline cocycles. The pairing-side data include $`0\in U_i`$ for every chart letter $`i`$.

We write $`\pi_S\colon L^{\mathrm{ext}}_S\to L^{\mathrm{triv}}_S`$ for the following morphism of jump lattices over the same coefficients $`(O,\zeta)`$, from the [extension jump lattice](grh_ext_lattice.md) to the [trivial-action jump lattice](grh_triv_lattice.md); a morphism means an $`O`$-linear map intertwining the $`\Gamma`$-actions. Its source has underlying module $`Y\times C`$, with action $`g\cdot(y,c)=(\rho_Y(g)y+\alpha(c)(g),c)`$ and letter-indexed jump bounds $`U_i`$ from $`S`$. Its target has underlying module $`C`$ with trivial $`\Gamma`$-action and jump bound $`\{0\}`$ at each letter.

The linear map is the second-coordinate projection, $`\pi_S(y,c)=c`$. It is equivariant: for every $`g\in\Gamma`$ and $`(y,c)\in Y\times C`$, the two expressions $`\pi_S(g\cdot(y,c))`$ and $`g\cdot\pi_S(y,c)`$ both equal $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CupProductBound.lean#L36-L36)

```lean
/-- The projection from the extension of C by Y onto the trivial lattice C, as an equivariant
map of lattice data. -/
abbrev KummerChart.PairingSide.projTriv : S.extLattice.Hom S.trivLattice := ⟨.snd .., by tauto⟩
```
