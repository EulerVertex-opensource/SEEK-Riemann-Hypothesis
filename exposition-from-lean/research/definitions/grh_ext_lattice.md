---
type: definition
title: "The extension jump lattice attached to a pairing side"
status: draft
depends_on: [grh_jump_lattice, grh_letter_teich, grh_pairing_side, grh_in_class, grh_jump]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.extLattice"
  module: "New.Lift.CupProductBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CupProductBound.lean"
  lines: "24-27"
  statement_hash: "2eaec73f5a28"
  proof_hash: "207e47e99042"
uses_definitions: []
---

## Statement

Fix a prime $`p`$, a group $`\Gamma`$ equipped with a homomorphism $`j:\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, a Kummer chart $`k`$ for this group, and a coefficient datum $`(O,\zeta)`$ for $`k`$. Here $`O`$ is a commutative $`\mathbb Z_p`$-algebra and a discrete valuation ring of characteristic zero, finite free over $`\mathbb Z_p`$ with finite quotients by nonzero ideals. Write $`L=(\mathbb F_{p^f})^\times`$ for the letters of $`k`$, using the chart's copy of $`\mathbb F_{p^f}`$ in the tilt, and write $`[i]`$ for the [Teichmüller lift](grh_letter_teich.md) of $`i\in L`$. The root satisfies $`\zeta^{|L|}=1`$.

Let $`S`$ be a [pairing side](grh_pairing_side.md) over this coefficient datum. Write $`Y`$ for its kernel lattice with representation $`\rho`$, $`U_i\subseteq\mathbb Z`$ for its finite set at each letter $`i`$, and $`J_\gamma\subseteq\mathbb Z`$ for its finite set at each $`\mathbb Z_p`$-algebra map $`\gamma:O\to\mathbb C_p`$. The side also supplies a Galois lattice $`C`$ and an $`O`$-linear map $`\alpha:C\to Z^1_f(Y)`$, and requires $`0\in U_i`$ for every $`i\in L`$. Here $`Z^1_f(Y)`$ is the $`O`$-submodule of maps $`c:\Gamma\to Y`$ for which there exists $`y\in B_{\mathrm{cris}}\otimes_{\mathbb Z_p}Y`$ satisfying $`1\otimes c(g)=g\cdot y-y`$ for every $`g\in\Gamma`$, with the tensor action induced by $`j`$ and $`\rho`$.

We write $`L^{\mathrm{ext}}_S`$ for the extension jump lattice of $`S`$. Its underlying Galois lattice is $`E=Y\times C`$ with componentwise addition and scalar actions. It is finite free over $`O`$, and its $`\mathbb Z_p`$- and $`O`$-module structures form the scalar tower $`\mathbb Z_p\to O\to E`$. Its $`\Gamma`$-representation is

```math
\rho_E(g)(y,c)=\bigl(\rho(g)y+\alpha(c)(g),\ c\bigr)
\qquad(g\in\Gamma,\ y\in Y,\ c\in C).
```

Thus $`Y`$ is the kernel and the underlying $`O`$-module of $`C`$ is the quotient with trivial $`\Gamma`$-action. The extension uses the same coefficient datum $`(O,\zeta)`$. Its letter and embedding jump sets are

```math
U_i^E=U_i,\qquad J_\gamma^E=\{0\}\cup J_\gamma.
```

Let $`F`$ be the pushforward of the top filter on the chart subgroup $`\Gamma'`$ along its inclusion into $`\Gamma`$. It is required that $`E`$ [lies in the class](grh_in_class.md) $`(F,\bot,J^E)`$. Its admissibility clause says that the elements of $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}E`$ fixed eventually along $`\mathcal N_\Gamma\vee F`$ span that tensor product over $`B_{\mathrm{cris}}`$, where $`\mathcal N_\Gamma=j^*\mathcal N(1)`$ is the filter of elements near the identity. This follows from the admissibility of $`Y`$ by [the admissibility of extensions defined by crystalline cocycles](../assets/grh_is_admissible_extension_rep.md). For every $`\gamma`$ and every $`u\in\mathbb Z`$, the jump clause requires $`u\in J_\gamma^E`$ whenever the [jump multiplicity](grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_E,\gamma)`$ is nonzero. At $`u=0`$ this holds because $`0\in J_\gamma^E`$. At $`u\ne0`$, the extension's jump multiplicity is bounded above by that of $`Y`$, so the latter is positive and the jump clause for $`Y`$ gives $`u\in J_\gamma`$. The polynomial annihilation clause is vacuous because the predicate on pairs $`(s,Q)\in\Gamma\times O[X]`$ is everywhere false.

Finally, it is required that for every $`\gamma:O\to\mathbb C_p`$ as above and every $`i\in L`$, if $`\gamma(\zeta)=\theta([i])`$ in $`\mathbb C_p`$, then $`J_\gamma^E\subseteq U_i^E`$. Under that equality the corresponding property of $`Y`$ gives $`J_\gamma\subseteq U_i`$, and $`0\in U_i`$ gives the inclusion for $`J_\gamma^E=\{0\}\cup J_\gamma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CupProductBound.lean#L24-L27)

```lean
/-- For a side S, the lattice datum formed by the extension of the trivial lattice C by Y given
by the cocycles of S, with ζ and the jump sets of S. -/
abbrev KummerChart.PairingSide.extLattice := JumpLattice.mk ⟨_,
  extensionRep S.α⟩ S.U _ ⟨isAdmissible_extensionRep _ S.inClass.1, fun _ _ n ↦ by
  simpa [or_iff_not_imp_left] using S.inClass.2.1 _ _ ∘ ne_bot_of_le_ne_bot n ∘ jump_extension_le
    _, nofun⟩ (insert_subset (S.zero_mem _) <| S.embJumps_subset ·)
```
