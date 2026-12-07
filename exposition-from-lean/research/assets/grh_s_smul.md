---
type: lemma
title: "Scalar multiplication by the chart ring on the ambient tensor product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.S_smul"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "53-53"
  statement_hash: "99764391be44"
  proof_hash: "2bf41965032e"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`k`$ and let $`L`$ be a [jump lattice](../definitions/grh_jump_lattice.md) over $`O`$ for $`k`$. Write $`T`$ for the underlying lattice of $`L`$, viewed as a $`\mathbb Z_p`$-module, and put $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, where $`C^\flat`$ is the fraction field of the tilt of the ring of integers of $`\mathbb C_p`$. Let $`S`$ be the chart ring of $`k`$, the image of the chart map $`\Lambda[[X]]\to A_{\inf}`$, where $`\Lambda=W(\mathbb F_{p^f})`$ for the chart parameter $`f`$, and write $`\iota:S\hookrightarrow A_{\inf}`$ for the inclusion. For every $`x\in M`$ and every $`s\in S`$,

```math
s\cdot x=\iota(s)\cdot x,
```

where the right-hand action is the $`A_{\inf}`$-scalar action on $`M`$.

## Proof

The $`S`$-module structure on $`M`$ is defined by restricting the $`A_{\inf}`$-action along the inclusion $`\iota`$, so the equality holds by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L53-L53)

```lean
lemma S_smul (s : k.S) : s • x = s.1 • x := rfl
```
