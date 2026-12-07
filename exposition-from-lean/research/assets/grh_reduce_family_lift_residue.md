---
type: lemma
title: "Reduction of the chosen residue lift"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lift_residue, grh_is_conj_apart]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "reduceFamily_liftResidue"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "196-196"
  statement_hash: "bf509be619c8"
  proof_hash: "39262583aeff"
---

## Statement

Let $`E`$ be a CM number field, and let $`n`$ and $`\iota`$ be finite index sets. Let $`\mathbf w=(w_i)_{i\in\iota}`$ be a family of finite places of $`E`$, that is, a map $`\iota\to\Sigma_f`$, such that the places $`w_i`$ are [conjugate-apart](../definitions/grh_is_conj_apart.md): the places $`w_i`$ are distinct, and $`\overline{w_i}\ne w_j`$ for all $`i,j\in\iota`$. Write $`k_{w_i}`$ for the residue field of the local integer ring at $`w_i`$, and $`\mathrm{GL}_n(k_{w_i})`$ for the invertible matrices with rows and columns indexed by $`n`$.

For every family $`s\in\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i})`$, let $`\widetilde s_{\mathbf w}\in K_0(E,n)`$ be the [chosen lift](../definitions/grh_lift_residue.md), the witness supplied by the lifting of residue matrices to integral unitary adeles with prescribed support for $`s`$. Then
```math
\mathrm{red}_{\mathbf w}\bigl(\widetilde s_{\mathbf w}\bigr)=s.
```
Here the simultaneous reduction $`\mathrm{red}_{\mathbf w}(k)`$ is the family whose $`i`$th component is the reduction modulo $`w_i`$ $`\mathrm{red}_{w_i}(k)`$, so the equality is an equality of indexed families.

## Proof

By definition, $`\widetilde s_{\mathbf w}`$ is chosen from the existence of an element of $`K_0(E,n)`$ with the prescribed support whose simultaneous reduction is $`s`$, and the equality $`\mathrm{red}_{\mathbf w}(\widetilde s_{\mathbf w})=s`$ is part of that specification.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L196-L196)

```lean
@[local simp] lemma reduceFamily_liftResidue : Kf.reduceFamily w (liftResidue s) = s := by grind
```
