---
type: lemma
title: "Continuity of the shifted additive character on the finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_standard_additive_character_adeles, grh_std_lattice_psi0, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.continuous_psi₀"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "36-37"
  statement_hash: "0659f3cee75b"
  proof_hash: "1fb460ce2462"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place, and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`j\in E`$ and $`\alpha\in(\mathbb A_{E,f})^\times`$ be the corresponding components of the Weil datum. Write $`\iota:E\to\mathbb A_{E,f}`$ for the diagonal embedding, $`\bar\alpha`$ for the image of $`\alpha`$ under the involution induced by CM conjugation, and $`\jmath:S^1\hookrightarrow\mathbb C`$ for the inclusion of the unit circle. If $`\psi_{E,f}:\mathbb A_{E,f}\to S^1`$ is the [standard finite-adelic additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), then the [additive character](../definitions/grh_std_lattice_psi0.md) $`\psi_0:\mathbb A_{E,f}\to\mathbb C`$ given by

```math
\psi_0(u)=\jmath\!\left(\psi_{E,f}\!\left(\iota(j)\alpha\bar\alpha\,u\right)\right)
```

is continuous for the finite-adele topology on $`\mathbb A_{E,f}`$ and the usual topology on $`\mathbb C`$.

## Proof

The map $`\psi_0`$ is the composite of multiplication by the fixed finite adele $`\iota(j)\alpha\bar\alpha`$, the standard character $`\psi_{E,f}`$, and the inclusion $`\jmath`$. The first map is continuous because multiplication in $`\mathbb A_{E,f}`$ is continuous, and the other two are continuous, so $`\psi_0`$ is continuous as a composite of continuous maps.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L36-L37)

```lean
@[fun_prop] lemma continuous_psi₀ : Continuous (psi₀ E) :=
  continuous_ψf.subtype_val.comp (continuous_const_mul _)
```
