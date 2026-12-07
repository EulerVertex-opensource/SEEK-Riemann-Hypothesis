---
type: definition
title: "One Side of a Pairing in a Kummer Chart"
status: draft
depends_on: [grh_kummer_chart_coeffs, grh_jump_lattice, grh_crys_cocycles, lib_amax_bmax, grh_in_class, grh_is_admissible_2, grh_jump, grh_letter_teich, grh_kummer_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide"
  module: "New.Lift.CupProductBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CupProductBound.lean"
  lines: "17-18"
  statement_hash: "44fbc0e58dd3"
  proof_hash: "d1793a9b3bc1"
uses_definitions: []
---

## Statement

Fix a prime $`p\in\mathbb N`$, a group $`\Gamma`$ with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image, and a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$, and let $`\Gamma'\le\Gamma`$ be the distinguished subgroup specified by $`k`$. Fix [coefficient data](grh_kummer_chart_coeffs.md) $`(O,\zeta)`$ for $`k`$. Here $`O`$ is a commutative $`\mathbb Z_p`$-algebra that is a discrete valuation ring of characteristic zero, finite free over $`\mathbb Z_p`$, with finite quotients by nonzero ideals. The element $`\zeta\in O`$ satisfies $`\zeta^{q}=1`$, where $`q`$ is the number of letters of $`k`$.

A pairing side $`S=(Y,C,\alpha)`$ consists of the following data and conditions.

1. A [jump lattice](grh_jump_lattice.md) $`Y`$ over $`O`$, the kernel lattice of $`S`$. Its underlying Galois lattice is a finite free $`O`$-module with a compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear representation $`\rho_Y`$ of $`\Gamma`$. It comes with a finite set $`U_i\subseteq\mathbb Z`$ for each chart letter $`i`$ and a finite set $`E_\gamma\subseteq\mathbb Z`$ for each $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$. It is required that $`Y`$ [lies in its class](grh_in_class.md): $`\rho_Y`$ is [admissible](grh_is_admissible_2.md) along $`\mathcal N_\Gamma\vee F_{\Gamma'}`$, where $`\mathcal N_\Gamma=j^*\mathcal N(1)`$ is the pullback of the neighborhood filter at $`1`$ in $`G_p`$ and $`F_{\Gamma'}`$ is the principal filter on the underlying subset $`\Gamma'\subseteq\Gamma`$. It is also required that for every such $`\gamma`$ and every $`u\in\mathbb Z`$, if the [jump multiplicity](grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_Y,\gamma)`$ is nonzero, then $`u\in E_\gamma`$. The polynomial condition of the class is vacuous because its polynomial predicate is everywhere false. Finally, it is required that for every $`\gamma`$ and every letter $`i`$, if $`\gamma(\zeta)=\theta([i])`$ in $`\mathbb C_p`$, then $`E_\gamma\subseteq U_i`$. Here $`[i]`$ is the chart's [Teichmüller lift](grh_letter_teich.md) of $`i`$, and Fontaine's map $`\theta`$ takes values in the ring of integers of $`\mathbb C_p`$, viewed inside $`\mathbb C_p`$ in this equality.
2. A Galois lattice $`C`$ over $`O`$ for $`\Gamma`$. It is a finite free $`O`$-module with a compatible $`\mathbb Z_p`$-module structure and its own $`O`$-linear representation of $`\Gamma`$.
3. An $`O`$-linear map $`\alpha\colon C\to Z^1_f(Y)`$. The target $`Z^1_f(Y)`$ is the $`O`$-submodule of [crystalline cocycles](grh_crys_cocycles.md), all functions $`c\colon\Gamma\to Y`$ such that

   $`\displaystyle \exists y\in B\otimes_{\mathbb Z_p}Y\quad\forall g\in\Gamma,\qquad 1\otimes c(g)=(j(g)\otimes\rho_Y(g))y-y.`$

   Here $`B=B_{\mathrm{cris}}=B^+[1/\mu]`$ is [Colmez's period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$. The tensor action sends $`b\otimes x`$ to $`(j(g)\cdot b)\otimes\rho_Y(g)x`$.
4. It is required that $`0\in U_i`$ for every chart letter $`i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CupProductBound.lean#L17-L18)

```lean
/-- One side of a pairing: a lattice datum Y (`Lift.KummerChart.JumpLattice`) with 0 in every jump
set U_i, a lattice C, and an O-linear map α: C → Z_f(Y), the crystalline cocycles. -/
structure KummerChart.PairingSide (O : Coeffs) extends kerLattice :
  JumpLattice O where (C : GalLattice O Γ) (α : C →ₗ[O] crysCocycles ρ) zero_mem i : 0 ∈ U i
```
