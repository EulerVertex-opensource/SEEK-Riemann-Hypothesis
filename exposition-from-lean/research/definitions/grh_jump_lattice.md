---
type: definition
title: "Galois lattices with Hodge–Tate jump bounds indexed by Kummer letters"
status: draft
depends_on: [grh_kummer_chart_coeffs, grh_in_class, lib_fontaine_theta, grh_letter_teich, grh_jump, grh_hodge_tate_maps, grh_kummer_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "184-189"
  statement_hash: "e89bb9241368"
  proof_hash: "f2d90e113597"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, let $`j:\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ be a group homomorphism with open image, and fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$. Write $`\Gamma'\leq\Gamma`$ for its distinguished subgroup and $`f\geq1`$ for its residue degree. The letters form the group $`\mathbb F_{p^f}^\times`$, where $`\mathbb F_{p^f}`$ is the field of $`p^f`$ elements in the tilt $`\mathcal O_C^\flat`$. For a letter $`i`$, let $`[i]\in S_k\subseteq A_{\inf}`$ be its [Teichmüller lift](grh_letter_teich.md), viewed in the chart ring $`S_k`$. Let $`\theta:A_{\inf}\to\mathcal O_C`$ be [Fontaine’s map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), where $`\mathcal O_C`$ is the ring of integers of $`\mathbb C_p`$.

Fix a [coefficient datum](grh_kummer_chart_coeffs.md) $`O`$ for $`k`$. Its ring $`O`$ is a characteristic-zero discrete valuation ring with a $`\mathbb Z_p`$-algebra structure, finite and free over $`\mathbb Z_p`$, with finite quotients by nonzero ideals, and it comes with a chosen $`\zeta\in O`$ satisfying $`\zeta^{p^f-1}=1`$, where $`p^f-1`$ is the number of letters. Put $`E=\mathrm{Hom}_{\mathbb Z_p\text{-alg}}(O,\mathbb C_p)`$.

A jump lattice over $`O`$ consists of a Galois lattice, that is, a finite free $`O`$-module $`Y`$ with a compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear representation $`\rho`$ of $`\Gamma`$ on $`Y`$, together with a finite subset $`U(i)\subseteq\mathbb Z`$ for each letter $`i`$ and a finite subset $`J(\gamma)\subseteq\mathbb Z`$ for each $`\gamma\in E`$. It is required that the following conditions hold.

1. The lattice $`Y`$ [lies in the class](grh_in_class.md) $`(F,\bot,J)`$, where $`F`$ is the pushforward of the top filter on $`\Gamma'`$ along its inclusion into $`\Gamma`$, equivalently the principal filter on $`\Gamma'`$ viewed as a subset of $`\Gamma`$. This condition requires that the periods in $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}Y`$ fixed for almost every element of the filter $`j^*(\mathcal N_{G_p}(1))\vee F`$ span the whole tensor product over $`B_{\mathrm{cris}}`$. By the neighborhood-filter axiom of the [Kummer chart](grh_kummer_chart.md), $`j^*(\mathcal N_{G_p}(1))\leq F`$, so $`j^*(\mathcal N_{G_p}(1))\vee F=F`$; this makes the condition equivalent to requiring that the periods fixed by all of $`\Gamma'`$ span. The same condition requires that for every $`\gamma\in E`$ and every $`u\in\mathbb Z`$, if the [Hodge–Tate jump multiplicity](grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)`$ is nonzero, then $`u\in J(\gamma)`$. Here $`\mathrm{HT}_u(\rho,\gamma)`$ is the space of [Hodge–Tate maps](grh_hodge_tate_maps.md) of weight $`u`$, and its dimension is taken to be zero when it is infinite-dimensional. The remaining clause of the class condition is vacuous because the predicate $`\bot`$ on pairs $`(s,Q)\in\Gamma\times O[X]`$ is everywhere false.
2. For every $`\gamma\in E`$ and every letter $`i`$, if $`\gamma(\zeta)=\theta([i])`$ in $`\mathbb C_p`$, with the right-hand side included from $`\mathcal O_C`$, then $`J(\gamma)\subseteq U(i)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L184-L189)

```lean
/-- A lattice Y, crystalline over Γ', with finite sets U_i of integers containing its jumps at
every embedding γ of O with γ(ζ) = θ(ω(i)), for each letter i. -/
structure JumpLattice (O : Coeffs) extends toGalLattice : GalLattice O Γ where
  (U : _ → _) /-- one set of integers for each embedding of `O` -/ (embJumps)
  /-- the lattice is crystalline on `Γ'` and has its jumps at the embedding `g` in `embJumps g` -/
  inClass : InClass (.map Γ'.subtype ⊤) ⊥ embJumps toGalLattice
  /-- `U i` contains `embJumps g` for the embeddings `g` above the letter `i` -/
  embJumps_subset {g i} : g O.ζ = (theta (letterTeich i)).1 → embJumps g ⊆ U i
```
