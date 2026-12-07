---
type: definition
title: "Divided lattice of an auxiliary pair"
status: draft
depends_on: [grh_cm_type_2, grh_aux_pair_2, grh_divided_splitting, grh_modulus_generator]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "DividedLattice"
  module: "New.Rows.GluedFormTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/GluedFormTheta.lean"
  lines: "147-151"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a [CM type](grh_cm_type_2.md), $`r,n`$ finite index sets and $`O`$ an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. Let $`S_O`$ be the set of chosen places of $`O`$, $`M`$ the product of their primes, and $`\varpi_O`$ the [chosen idelic generator](grh_modulus_generator.md) of $`M`$ (as in the [divided splitting](grh_divided_splitting.md) node: integral, and $`1`$ at the finite places not dividing $`M`$). Write $`G_f(n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$ and $`\widehat{\mathcal O}_E`$ for the integral finite adeles.

A divided lattice $`L`$ for $`O`$ is a point $`\gamma_L\in G_f(n)`$ such that

1. $`\gamma_L`$ is supported on $`S_O\cup\overline{S_O}`$: its component at every finite place $`w`$ with $`w\notin S_O`$ and $`\bar w\notin S_O`$ is the identity;
2. $`\varpi_O\,(\gamma_L^{-1})_{xy}\in\widehat{\mathcal O}_E`$ for all $`x,y\in n`$.

*Reduced inverse.* For such $`L`$, let $`\widetilde G_L\in\mathrm{Mat}_{n\times n}(\mathcal O_E/M^2)`$ be the entrywise reduction, by the reduction map of the chosen modulus squared $`\mathfrak m_O(2,\mathrm{false})`$, of the integral matrix $`\varpi_O\gamma_L^{-1}`$.

## Formalization

```lean
structure DividedLattice {E r n} [Field E] [CMType E] [Fintype r] [Fintype n] (O :
  AuxPair E r n) where
  γ : Gf E n
  mem_supportedOn : γ ∈ Gf.supportedOn n (Set.range O.chosenPlace)
  integral a b : O.genIdele * γ⁻¹.1.1 a b ∈ Ô E

noncomputable def DividedLattice.reducedInverse := of fun a b ↦
  O.chosenModulusSq.reduction ⟨_, L.integral a b⟩
```
