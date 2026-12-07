---
type: lemma
title: "The adelic unitary action is matrix–vector multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_mat, grh_to_unitary]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "smul_eq_mat_mulVec"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "148-148"
  statement_hash: "d2179d018aa5"
  proof_hash: "e8c37ff2eab5"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times`$ be a family of signs. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the adele ring, with one complex factor for each infinite place of $`E`$. Let $`G(E,s)`$ be the product of the unitary groups of $`\mathrm{diag}(s)`$ at the infinite places and the finite adelic unitary group of the identity form. For every $`g\in G(E,s)`$ and every $`x\in\mathbb A_E^n`$, the action defined via the [identification](../definitions/grh_to_unitary.md) $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$ is given by the [adelic matrix](../definitions/grh_g_mat.md) of $`g`$, again written $`g`$:

```math
g\cdot x=g\,x,
```

where the right side is matrix–vector multiplication.

## Proof

By definition, $`G(E,s)`$ acts on $`\mathbb A_E^n`$ through its image in $`U(J_{s,\mathbb A})\subseteq\mathrm{GL}_n(\mathbb A_E)`$, which acts by matrix-vector multiplication. The underlying matrix of the image of $`g`$ is the adelic matrix of $`g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L148-L148)

```lean
@[simp] lemma smul_eq_mat_mulVec x : g • x = g.mat *ᵥ x := rfl
```
