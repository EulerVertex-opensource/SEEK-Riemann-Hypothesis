---
type: definition
title: "Finite adelic character value on a negative residue lift"
status: draft
depends_on: [grh_std_lattice_psi0, grh_residue_over_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.psiN"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "91-91"
  statement_hash: "0edda7b11930"
  proof_hash: "a5cc58a65094"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place, and with Weil data. Write $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ for the element and finite idele specified by the Weil data. Let $`P`$ be a finite set of finite places of $`E`$, let $`N\in\mathbb N`$, and let $`y\colon P\to\mathbb Z/N\mathbb Z`$. Let $`a\in\mathbb A_{E,f}`$ be the [finite adele with components](grh_residue_over_n.md) $`\widetilde y_w/N`$, defined as follows. For $`N>0`$ and $`w\in P`$, the component $`a_w`$ is $`\widetilde y_w/N`$ in the completion $`E_w`$, where $`\widetilde y_w\in\{0,\ldots,N-1\}`$ represents $`y(w)`$ and the division takes place in $`E_w`$. The components outside $`P`$ are zero. For $`N=0`$, the residue ring is $`\mathbb Z`$, so $`y`$ is a map $`P\to\mathbb Z`$, equivalently an element of $`\mathbb Z^P`$. Each component at $`w\in P`$ has denominator zero in $`E_w`$ and hence vanishes, so $`a=0`$ (items 12 and 2 of the [total-function conventions](grh_formalization_conventions.md)).

We write $`\psi_N(y)`$ for the complex number

```math
\psi_N(y)=\psi_0(-a)=\psi_f\!\left(-j\alpha\overline\alpha\,a\right),
```

where $`\psi_0`$ is the [additive character attached to the Weil data](grh_std_lattice_psi0.md). Here $`j`$ is embedded diagonally into the finite adeles, the bar denotes the involution induced by CM conjugation, and the circle-valued standard additive character $`\psi_f`$ is viewed in $`\mathbb C`$. For a finite adele $`x`$, its value is $`\exp(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(b))`$ for any $`b\in E`$ such that $`x-b`$ is integral at every finite place. The definition gives $`1`$ when $`N=0`$ or $`P=\varnothing`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L91-L91)

```lean
/-- The value ψ_f(−ȷαᾱ y/N) for y in (ℤ/N)^P, with y/N the finite adele `residueOverN` y supported
on P. -/
def psiN := stdLattice.psi₀ E (-residueOverN y)
```
