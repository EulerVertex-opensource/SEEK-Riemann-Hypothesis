---
type: definition
title: "Fock bilinear form on multivariate polynomials"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_fischer_pairing]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "fockPairing"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "48-49"
---

## Statement

Let $`\sigma`$ be a variable index type, let $`R`$ be a commutative ring, and write $`\sigma \to_0 \mathbb{N}`$ for the set of finitely supported functions $`\sigma \to \mathbb{N}`$. The *Fock pairing* $`\mathrm{fockPairing}`$ on $`R[\sigma]`$ is the $`R`$-bilinear form
```math
\langle P, Q \rangle = \sum_{d \in \sigma \to_0 \mathbb{N}} \left(\prod_{s \in \mathrm{supp}(d)} d(s)!\right) [x^d]P \cdot [x^d]Q,
```
where $`[x^d]P`$ denotes the coefficient of $`x^d`$ in $`P`$. The sum is finite because $`P`$ has finite support. For a polynomial $`P`$ and a multivariate formal power series $`F`$, [the Fischer pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) $`\mathrm{jet}`$ is given by
```math
\mathrm{jet}(P,F) = \sum_{d \in \sigma \to_0 \mathbb{N}} \left(\prod_{s \in \mathrm{supp}(d)} d(s)!\right) [x^d]P \cdot [x^d]F,
```
where $`[x^d]F`$ denotes the coefficient of $`x^d`$ in $`F`$. Applying $`\mathrm{jet}`$ to $`P`$ and the image of $`Q`$ under the canonical inclusion into multivariate formal power series yields the Fock pairing $`\langle P, Q \rangle`$. On monomials, $`\langle x^d, x^e \rangle = \delta_{d,e} \prod_{s \in \mathrm{supp}(d)} d(s)!`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L48-L49)

```lean
@[local simp] def fockPairing : LinearMap.BilinForm R (MvPolynomial σ R) :=
  (jet R).compl₂ (coeToMvPowerSeries.algHom R).toLinearMap
```
