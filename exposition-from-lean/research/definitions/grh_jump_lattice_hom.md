---
type: definition
title: "Equivariant linear maps between jump lattices"
status: draft
depends_on: [grh_kummer_chart_letter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.Hom"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "260-260"
  statement_hash: "e3e97bdfcbb7"
  proof_hash: "313001c13789"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and fix a Kummer chart $`k`$ for $`\Gamma`$. Fix coefficient data for $`k`$ consisting of a $`p`$-adic integer ring $`O`$ and an element $`\zeta\in O`$ satisfying $`\zeta^{\#\mathbb F_{p^f}^\times}=1`$, where $`\mathbb F_{p^f}^\times`$ is the [group of letters](grh_kummer_chart_letter.md) of the chart. Let $`L`$ and $`L'`$ be jump lattices over these same coefficient data. Write $`V`$ and $`V'`$ for their underlying finite free $`O`$-modules and $`\rho_L`$ and $`\rho_{L'}`$ for their $`O`$-linear representations of $`\Gamma`$.

We write $`\mathrm{Hom}(L,L')`$ for the set of intertwining maps from $`\rho_L`$ to $`\rho_{L'}`$. An element is an $`O`$-linear map $`\psi:V\to V'`$ such that, for every $`g\in\Gamma`$, the following equality holds as an equality of $`O`$-linear maps from $`V`$ to $`V'`$.

```math
\psi\circ\rho_L(g)=\rho_{L'}(g)\circ \psi.
```

Here $`O`$-linearity of $`\psi:V\to V'`$ means $`\psi(x+y)=\psi(x)+\psi(y)`$ for all $`x,y\in V`$ and $`\psi(ax)=a\psi(x)`$ for all $`a\in O`$ and $`x\in V`$. The intertwining condition is equivalently the law $`\psi(\rho_L(g)(x))=\rho_{L'}(g)(\psi(x))`$ for every $`g\in\Gamma`$ and every $`x\in V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L260-L260)

```lean
/-- A Γ-equivariant O-linear map L → L' between lattices with the same element ζ. -/
abbrev Hom := L.ρ.IntertwiningMap L'.ρ
```
