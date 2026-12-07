---
type: lemma
title: "The unit representing the chart scalar has the same action on the ambient tensor product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_z_tau_unit, grh_z_tau]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.zTauUnit_smul"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "93-93"
  statement_hash: "021593dbab80"
  proof_hash: "edb9f8bee74a"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Let $`O`$ be coefficient data for $`k`$ and let $`L`$ be a jump lattice over $`O`$ with underlying module $`T`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$, $`B=W(C^\flat)`$, and let $`\iota\colon A_{\inf}\to B`$ be the canonical Witt-vector algebra map. Set $`\delta=\tau z`$, the [chart element](../definitions/grh_z_tau.md), where $`z`$ is the chart coordinate in $`A_{\inf}`$ and $`\tau=[\varepsilon^{1/p}]-1`$. Let $`u\in B^\times`$ be the unit $`\tau z\in B^\times`$ [↗](../definitions/grh_z_tau_unit.md) representing $`\iota(\delta)`$; we keep the letters $`\delta`$ and $`u`$ to distinguish the two. <!-- lean-cleanup: notation clash --> Then for every $`x\in B\otimes_{\mathbb Z_p}T`$,

```math
u\cdot x=\delta\cdot x.
```

The unit acts through its underlying element of $`B`$, and $`A_{\inf}`$ acts via $`\iota`$ on the first tensor factor. Here $`T`$ carries the $`\mathbb Z_p`$-module structure of the lattice.

## Proof

By definition the underlying element of $`u`$ in $`B`$ is $`\iota(\delta)`$, and $`A_{\inf}`$ acts on the first tensor factor through $`\iota`$, so both sides are the same scalar multiple of $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L93-L93)

```lean
lemma zTauUnit_smul : k.zTauUnit • x = k.zTau • x := (rfl)
```
