---
type: definition
title: "Twist of a Dirichlet character by the quadratic character of level d, at level Nd"
status: draft
source:
  kind: note
  location: "Appendix A, item A.75 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "quadTwist"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "26-27"
---

## Statement

$`\chi\chi_K`$ is the complex Dirichlet character of level $`Nd`$ obtained by multiplying $`\chi`$ and the integer-valued character $`\chi_K`$, each lifted to level $`Nd`$.

**Scope and conventions.** Fix $`N\in\mathbb N`$ with $`N\neq 0`$. Fix $`\chi\in\mathrm{Char}_{\mathrm{Dir}}\ \mathbb C\ N`$, a multiplicative character of $`\mathbb Z/N\mathbb Z`$ with values in $`\mathbb C`$ (zero on non-units). Fix $`d\in\mathbb N`$, where $`d`$ is prime and $`d=2`$ is allowed. Let $`\chi_K:=\eta_{\mathbb Z/d\mathbb Z}\in\mathrm{Char}_{\mathrm{Dir}}\ \mathbb Z\ d`$, the quadratic character of the field $`\mathbb Z/d\mathbb Z`$. This review does not identify it with the Legendre symbol and makes no claim about its conductor. For $`m\mid n`$, the map inducing characters at level $`n`$ is the monoid homomorphism $`\mathrm{Char}_{\mathrm{Dir}}\ R\ m\to\mathrm{Char}_{\mathrm{Dir}}\ R\ n`$, $`\psi\mapsto`$ the character extending $`(\mathrm{res}^{\times}(\psi)\circ r^\times)`$, where $`\mathrm{res}^{\times}(\psi)`$ is the restriction of $`\psi`$ to the units and $`r^\times`$ is the reduction $`(\mathbb Z/n)^\times\to(\mathbb Z/m)^\times`$. So it is $`\psi`$ composed with reduction on units, and $`0`$ on non-units.

**Definition.** The target level is $`Nd`$. The first factor uses the divisibility $`N\mid Nd`$ with quotient $`d`$. The second factor uses $`d\mid Nd`$. Let $`\iota:\mathbb Z\to\mathbb C`$ be the structure map. Then

```math
\mathrm{quad\,twist}(\chi,d):={\mathrm{infl}^{\mathrm{Dir}}}_{N\mid Nd}(\chi)\cdot{\mathrm{infl}^{\mathrm{Dir}}}_{d\mid Nd}\big(\iota\circ\chi_K\big)\in\mathrm{Char}_{\mathrm{Dir}}\ \mathbb C\ (Nd).
```

Here $`\iota\circ\chi_K`$ is the character obtained by composing with the structure map, and the product is the product in the monoid of characters, which is pointwise. On units $`a`$ of $`\mathbb Z/Nd\mathbb Z`$ this gives

```math
\mathrm{quad\,twist}(\chi,d)(a)=\chi(a\bmod N)\cdot\iota\big(\chi_K(a\bmod d)\big),
```

and the value is $`0`$ on non-units of $`\mathbb Z/Nd\mathbb Z`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L26-L27)

```lean
def quadTwist :=
  χ.changeLevel ⟨d, rfl⟩ * .changeLevel (by simp) ((chiK d).ringHomComp (algebraMap ..))
```
