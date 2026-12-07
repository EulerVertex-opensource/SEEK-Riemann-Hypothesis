---
type: definition
title: "Additive character induced by a finite-adele projection"
status: draft
depends_on: [grh_reads_at_2, grh_std_lattice_psi0, grh_weil_data, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ReadsAt.ψ"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "72-72"
  statement_hash: "75e49b3e0a0a"
  proof_hash: "bd893bf8529c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place inducing that place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`j\in E`$ and $`\alpha\in(\mathbb A_{E,f})^\times`$ for the corresponding Weil data used below. Let $`F`$ be a [semilocal field](grh_semilocal_field.md), with distinguished subring $`O\subseteq F`$. Let $`S`$ be a set of finite places of $`E`$, let $`\rho\colon\mathbb A_{E,f}\to F`$ be a unital ring homomorphism, and assume that $`\rho`$ [reads the components](grh_reads_at_2.md) at $`S`$. Write $`e_S`$ for the finite adele with component $`1`$ at each place in $`S`$ and $`0`$ at each other place, and write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place.

The assumption on $`\rho`$ consists of three conditions.

- $`S`$ is disjoint from $`\{v\mid\bar v\in S\}`$.
- For every $`x\in\mathbb A_{E,f}`$, one has $`\rho(x)\in O`$ if and only if $`e_Sx\in\widehat{\mathcal O}_E`$.
- The map $`\rho`$ is continuous, and there exists a continuous additive homomorphism $`\sigma\colon F\to\mathbb A_{E,f}`$ such that $`\rho(\sigma(y))=y`$ for every $`y\in F`$ and $`\sigma(\rho(x))=e_Sx`$ for every $`x\in\mathbb A_{E,f}`$.

Choose $`\sigma`$ as in the third condition. We write $`\psi_\rho`$ for the complex-valued additive character of $`F`$ induced by $`\rho`$, with $`\psi_\rho(0)=1`$ and $`\psi_\rho(y+y')=\psi_\rho(y)\psi_\rho(y')`$ for all $`y,y'\in F`$. For each $`y\in F`$ its value is

```math
\psi_\rho(y)=\psi_{E,f}\!\left(\iota_f(j)\,\alpha\,\overline{\alpha}\,\sigma(y)\right),
```

where $`\iota_f\colon E\to\mathbb A_{E,f}`$ is the diagonal map, $`\alpha`$ is viewed as a finite adele, and the bar denotes the involution induced by CM conjugation. The standard circle-valued character $`\psi_{E,f}`$ is viewed in $`\mathbb C`$ and satisfies $`\psi_{E,f}(z)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ with $`z-\iota_f(a)\in\widehat{\mathcal O}_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L72-L72)

```lean
/-- The additive character y ↦ ψ_f(ȷαᾱσ(y)) of F, σ a chosen section of π onto the adeles
supported on S. -/
noncomputable def ReadsAt.ψ (h : ReadsAt S π) := (psi₀ E).compAddMonoidHom h.3.2.choose
```
