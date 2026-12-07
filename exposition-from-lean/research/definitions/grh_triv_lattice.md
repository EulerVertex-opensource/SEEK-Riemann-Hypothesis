---
type: definition
title: "The trivial-action jump lattice of a pairing side"
status: draft
depends_on: [grh_jump_lattice, grh_pairing_side, grh_in_class, grh_is_admissible_2, grh_jump, grh_letter_teich]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.trivLattice"
  module: "New.Lift.CupProductBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CupProductBound.lean"
  lines: "31-32"
  statement_hash: "04971dc939da"
  proof_hash: "f63f905a31ac"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j:\Gamma\to G_p`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$ with chart subgroup $`\Gamma'`$ and residue degree $`f`$. Let $`(O,\zeta)`$ be a coefficient datum for $`k`$ and let $`S`$ be a [pairing side](grh_pairing_side.md) over this datum. Write $`M`$ for the carrier of the lattice $`C`$ of $`S`$. We write $`L^{\mathrm{triv}}_S`$ for the [jump lattice](grh_jump_lattice.md) over the same coefficient datum $`(O,\zeta)`$ with the following data.

- Its underlying Galois lattice has carrier $`M`$ with the additive group structure, the $`O`$- and $`\mathbb Z_p`$-module structures, their scalar-tower compatibility, and the finite freeness over $`O`$ inherited from $`C`$. Its representation is $`\rho_{\mathrm{triv}}(\gamma)x=x`$ for every $`\gamma\in\Gamma`$ and $`x\in M`$.
- Its letter bound is $`U(i)=\{0\}\subseteq\mathbb Z`$ for every chart letter $`i\in\mathbb F_{p^f}^\times`$, where $`\mathbb F_{p^f}`$ is the field with $`p^f`$ elements in the tilt. Its embedding bound is $`J(g)=\{0\}\subseteq\mathbb Z`$ for every $`\mathbb Z_p`$-algebra homomorphism $`g:O\to\mathbb C_p`$.
- Writing $`L`$ for the underlying Galois lattice and $`F=\iota_*\top`$ for the pushforward of the top filter along the inclusion $`\iota:\Gamma'\hookrightarrow\Gamma`$, it is required that $`L`$ [lies in the class](grh_in_class.md) $`(F,\bot,J)`$. This means that $`\rho_{\mathrm{triv}}`$ is [admissible](grh_is_admissible_2.md) along $`\mathcal N_\Gamma\vee F`$, with $`\mathcal N_\Gamma=j^*\mathcal N(1)`$, and that for every such $`g`$ and every $`u\in\mathbb Z`$, if the [jump multiplicity](grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_{\mathrm{triv}},g)`$ is nonzero then $`u\in J(g)`$. The polynomial condition is vacuous because $`\bot`$ is the everywhere-false predicate. The class condition holds because it holds for the $`0`$-th power of the cyclotomic character, since $`\chi(\gamma)^0=1`$ and the resulting bound is $`\{-0\}=\{0\}`$.
- It is required that for every such $`g`$ and every letter $`i`$, if $`g(\zeta)=\theta([i])`$ in $`\mathbb C_p`$, where $`[i]`$ is the [Teichmüller lift](grh_letter_teich.md) of $`i`$, then $`J(g)\subseteq U(i)`$. Both sets are $`\{0\}`$, so the inclusion holds for every $`g`$ and $`i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CupProductBound.lean#L31-L32)

```lean
/-- For a side S, the lattice datum formed by C with trivial action of Γ, with ζ and jump set
{0} at every letter. -/
abbrev KummerChart.PairingSide.trivLattice : JumpLattice O :=
  ⟨⟨S.C, 1⟩, fun _ ↦ {0}, _, .of_cyclotomic_pow 0, by simp⟩
```
