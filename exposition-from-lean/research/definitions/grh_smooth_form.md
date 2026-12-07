---
type: definition
title: "Smooth equivariant forms"
status: draft
depends_on: [lib_algebraic_modular_forms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SmoothForm"
  module: "Lib.Adelic.CuspForms.DeltaForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/DeltaForms.lean"
  lines: "26-26"
  statement_hash: "8a0ab44c5628"
  proof_hash: "22501d65ad93"
---

## Statement

Let $`G`$ be a topological group, $`\Gamma`$ a group, and $`W`$ a complex vector space. Given a group homomorphism $`e\colon\Gamma\to G`$ and a complex-linear representation $`\rho`$ of $`\Gamma`$ on $`W`$, we write $`C^\infty(\Gamma\backslash G;\rho)`$ for the complex subspace of the space of all functions $`G\to W`$ consisting of the functions $`f`$ satisfying both of the following conditions.

- For every $`\gamma\in\Gamma`$ and every $`g\in G`$, $`f(e(\gamma)g)=\rho(\gamma)(f(g))`$.
- The right stabilizer $`\{k\in G\mid f(gk)=f(g)\text{ for every }g\in G\}`$ is open in $`G`$. Here right translation by $`k`$ sends $`f`$ to the function $`g\mapsto f(gk)`$.

The homomorphism $`e`$ is left implicit in the notation. The zero element is the constant zero function, and addition and complex scalar multiplication are pointwise.


## Relation to the standard definition

This generalizes the [algebraic modular forms](../library/gross_algebraic_modular_forms/definitions/lib_algebraic_modular_forms.md) of [Algebraic modular forms](../library/gross_algebraic_modular_forms/definitions/lib_algebraic_modular_forms.md). If $`G`$ is the group of finite adelic points of a connected reductive group over $`\mathbb Q`$ with compact group of real points, $`\Gamma`$ is its group of rational points with $`e`$ the inclusion, and $`\rho`$ is the restriction to $`\Gamma`$ of a finite-dimensional complex representation $`W`$ of that group, then $`C^\infty(\Gamma\backslash G;\rho)`$ is the space $`M(W)`$ of [algebraic modular forms](../library/gross_algebraic_modular_forms/definitions/lib_algebraic_modular_forms.md) of weight $`W`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/DeltaForms.lean#L26-L26)

```lean
/-- Smooth forms: functions φ : G → W with φ(e(γ)g) = ρ(γ)φ(g) whose stabiliser under right
translation is open. -/
def SmoothForm (e : Γ →* G) (ρ : Representation ℂ Γ W) := (smoothFunctions ℂ).1 ⊓ ρ.coindV e
```
