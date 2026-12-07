---
type: lemma
title: "The Frobenius-twisted functional at index zero"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_jump_lattice_value_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.valueAt_zero"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "99-99"
  statement_hash: "6fefbff34a4e"
  proof_hash: "315329bddb19"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Let $`O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`O`$. Write $`T`$ for the underlying module of $`L`$ and set $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, with $`A_{\inf}=W(\mathcal O^\flat)`$ acting through the first factor. For every $`A_{\inf}`$-linear map $`\mu\colon M\to B_{\mathrm{dR}}`$ and every $`x\in M`$, the [inverse Frobenius twist](../definitions/grh_jump_lattice_value_at.md) $`\mu\circ\varphi^{-a}`$ at index $`a=0`$ satisfies
```math
(\mu\circ\varphi^{-0})(x)=\mu(x).
```

## Proof

By the definition of the inverse Frobenius twist and of the action, for every $`a\in\mathbb N`$ the value at $`x`$ is $`\mu((\varphi^a)^{-1}\cdot x)`$, where $`\varphi=(1,1_\Gamma)`$ in the Frobenius group $`\mathbb Z\times\Gamma`$. In this group $`\varphi^0`$ is the identity $`(0,1_\Gamma)`$, and its inverse is again the identity. The identity acts on $`M`$ as the identity map. Thus $`\mu((\varphi^0)^{-1}\cdot x)=\mu(x)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L99-L99)

```lean
@[simp] lemma valueAt_zero : L.valueAt 0 μ x = μ x := by simp [valueAt]
```
