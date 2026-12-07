---
type: definition
title: "The parameter constant from the jet-conjugate generator theorem"
status: draft
depends_on: [grh_chowla_selberg_const, grh_parameters_2, grh_entire_l]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.c"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "15-17"
  statement_hash: "8c9b898cc729"
  proof_hash: "330ef900c49f"
uses_definitions: []
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For this $`P`$, fix by classical choice a natural-number witness $`C_P\in\mathbb N`$ of the outer existential quantifier in [the theorem giving uniform vacuum bounds and a generator with conjugate jets](../assets/grh_exists_is_jet_conjugate_generator.md), chosen once before the quantifier over $`s\in\mathbb N`$, and use its real cast in the formula below.

Write $`\Phi_{N_0}\in\mathbb C[X]`$ for the $`N_0`$-th cyclotomic polynomial, and let $`\chi_d`$ be the Dirichlet character given by the Legendre symbol modulo $`d`$. Write $`F_d=L^{\mathrm{ent}}(\chi_d,\cdot)`$ for its [entire](grh_entire_l.md) $`L`$-function, which equals $`L(\cdot,\chi_d)`$ for a nonprincipal character and is the entire continuation of $`(z-1)L(z,\chi_d)`$ for a principal character. With $`\gamma`$ the Euler–Mascheroni constant, the absolute value of $`\gamma-\mathrm{Re}(F_d'(1)/F_d(1))`$ in the formula below is $`|C_{\mathrm{CS}}(d)|`$, where $`C_{\mathrm{CS}}(d)`$ is the [Chowla–Selberg constant](grh_chowla_selberg_const.md). We write $`c`$ for the real-valued function on parameter records defined by

```math
c(P)=C_P+(2d+6)+\left(N_0+\left|\gamma-\mathrm{Re}\!\left(\frac{F_d'(1)}{F_d(1)}\right)\right|+\sum_{\substack{w\in\mathbb C\\\mathrm{ord}(w)=N_0}}\left|\log\left|\Phi_{N_0}'(w)\right|\right|\right).
```

The sum runs over the finite set of primitive complex $`N_0`$-th roots of unity, each counted once. The polynomial derivative is evaluated at $`w`$ before taking its complex modulus, and the outer absolute value is real. The logarithm is the real logarithm, with the convention $`\log 0=0`$. The complex quotient is defined to be zero when its denominator is zero, and the natural-number terms are viewed in $`\mathbb R`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L15-L17)

```lean
/-- The constant C + 2d + 6 + N₀ + |`chowlaSelbergConst` d| + ∑_ξ |log |P₀'(ξ)||, with C chosen from
`Parameters.exists_isJetConjugate_generator` and ξ the roots of the cyclotomic polynomial P₀ of
order N₀. -/
def Parameters.c P := (exists_isJetConjugate_generator P).choose + (2 * P.d + 6) +
  (P.N₀ + |chowlaSelbergConst P.d| + ∑ w ∈ primitiveRoots
  P.N₀ ℂ, |‖(Polynomial.cyclotomic P.N₀ ℂ).derivative.eval w‖.log|)
```
