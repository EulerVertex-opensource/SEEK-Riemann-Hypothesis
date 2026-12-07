---
type: definition
title: "De Rham-valued linear functionals on the ambient module of a jump lattice"
status: draft
depends_on: [grh_ambient, lib_ainf, lib_bdr]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.Functional"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "214-214"
  statement_hash: "9a03785cf484"
  proof_hash: "a651b1363e2f"
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and fix a Kummer chart $`k`$ for this data. Let $`O`$ be a coefficient object for $`k`$, let $`L`$ be a jump lattice over $`O`$, and write $`T`$ for its underlying lattice with its given $`\mathbb Z_p`$-module structure. The functionals on $`L`$ form the set

```math
\mathrm{Hom}_{A_{\inf}}\!\left(W(C^\flat)\otimes_{\mathbb Z_p}T,\,B_{\mathrm{dR}}\right),
```

and we denote it by this symbol. Here $`W`$ denotes the $`p`$-typical Witt vectors, $`\mathcal O_C^\flat`$ is the tilt of the ring of integers of $`C_p`$, $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$, $`A_{\inf}=W(\mathcal O_C^\flat)`$ is the [period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), and $`W(C^\flat)\otimes_{\mathbb Z_p}T`$ is the [ambient module](grh_ambient.md) of $`L`$. The $`A_{\inf}`$-action on the tensor product is through $`A_{\inf}\to W(C^\flat)`$ on the first factor. The [de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md) $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ carries the $`A_{\inf}`$-action through the period-ring algebra maps. A functional is any additive map from this tensor product to $`B_{\mathrm{dR}}`$ satisfying $`f(ax)=af(x)`$ for every $`a\in A_{\inf}`$ and every $`x`$ in the tensor product.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L214-L214)

```lean
/-- The type of A_inf-linear maps from W(C^♭) ⊗ L to B_dR. -/
abbrev Functional := L.Ambient →ₗ[Ainf] BdR
```
