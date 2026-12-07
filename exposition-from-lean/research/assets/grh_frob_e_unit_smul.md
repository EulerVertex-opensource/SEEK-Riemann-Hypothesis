---
type: lemma
title: "The unit representing a Frobenius iterate of the chart element acts by scalar multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frob_e_unit]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.frobEUnit_smul"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "95-95"
  statement_hash: "0090e8f577a3"
  proof_hash: "7e4e3e3e7c16"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`O`$, with underlying module $`T`$. Put $`A_{\inf}=W(\mathcal O^\flat)`$ and $`B=W(C^\flat)`$, where $`\mathcal O^\flat`$ is the tilt of the ring of integers of $`\mathbb C_p`$, $`C^\flat`$ is its fraction field, and $`W`$ denotes the ring of $`p`$-typical Witt vectors. Write $`S`$ for the chart subalgebra of $`A_{\inf}`$, $`E\in S`$ for the chart element, and $`\varphi`$ for the chart Frobenius on $`S`$. For $`a\in\mathbb N`$, let $`u_a\in B^\times`$ be the unit $`\varphi^a(E)\in B^\times`$ [↗](../definitions/grh_frob_e_unit.md) representing the image of $`\varphi^a(E)`$ in $`B`$; we keep the letter $`u_a`$ for this unit to distinguish it from the element $`\varphi^a(E)\in S`$. Then for every $`a\in\mathbb N`$ and every $`x\in B\otimes_{\mathbb Z_p}T`$,

```math
u_a\cdot x=\varphi^a(E)\cdot x.
```

On the left the unit acts through its underlying element of $`B`$. On the right $`\varphi^a(E)`$ is viewed in $`A_{\inf}`$ and acts through the algebra map $`A_{\inf}\to B`$. Both scalar actions are on the first tensor factor. At $`a=0`$, $`\varphi^0`$ is the identity on $`S`$.

## Proof

By definition the underlying element of $`u_a`$ in $`B`$ is the image of $`\varphi^a(E)`$ under $`A_{\inf}\to B`$, and $`A_{\inf}`$ acts on the first tensor factor through this map, so both sides are the same scalar multiple of $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L95-L95)

```lean
@[simp] lemma frobEUnit_smul : k.frobEUnit a • x = (k.frobE a).1 • x := (rfl)
```
