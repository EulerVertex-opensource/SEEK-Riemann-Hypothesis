---
type: definition
title: "De Rham forms equivariant on the lattice"
status: draft
depends_on: [grh_functional, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.forms"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "218-218"
  statement_hash: "d83b30bdc905"
  proof_hash: "4c56ba231ab0"
---

## Statement

Let $`p\in\mathbb N`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image. Fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$, with distinguished subgroup $`\Gamma'\le\Gamma`$. Let $`O`$ be a [coefficient object](grh_kummer_chart_coeffs.md) for $`k`$, and let $`L`$ be a [jump lattice](grh_jump_lattice.md) over $`O`$. Write $`T`$ for its underlying finite free module over the coefficient ring of $`O`$, and $`\rho`$ for its linear representation of $`\Gamma`$ over that ring. Regard $`T`$ as a $`\mathbb Z_p`$-module via its compatible scalar structure.

Write $`W`$ for the ring of $`p`$-typical Witt vectors, $`\mathcal O_C^\flat`$ for the tilt of the ring of integers of $`\mathbb C_p`$, and $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$. Put $`A_{\inf}=W(\mathcal O_C^\flat)`$. We write $`\mathcal F_L`$ for the set of de Rham forms on $`L`$: the [functionals](grh_functional.md) $`\mu\colon W(C^\flat)\otimes_{\mathbb Z_p}T\to B_{\mathrm{dR}}`$, that is, the $`A_{\inf}`$-linear maps, satisfying

```math
\forall t\in T,\ \forall g\in\Gamma',\qquad \mu\bigl(1\otimes\rho(g)t\bigr)=j(g)\cdot\mu(1\otimes t).
```

Here $`1`$ is the unit of $`W(C^\flat)`$, $`A_{\inf}`$ acts on the tensor product through its left factor, and $`B_{\mathrm{dR}}`$ carries its given $`A_{\inf}`$-algebra structure. In the formula, $`g`$ is viewed as an element of $`\Gamma`$ when applying $`\rho`$ and $`j`$, and the dot denotes the $`G_p`$-action [on the de Rham period field](../assets/grh_period_ring_actions.md) $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ (part 15, induced from the action on $`B_{\mathrm{dR}}^+`$ in part 9).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L218-L218)

```lean
/-- The set of A_inf-linear maps μ: W(C^♭) ⊗ L → B_dR that are Γ'-equivariant on 1 ⊗ L, that is,
μ(1 ⊗ gt) = g·μ(1 ⊗ t). -/
def forms := {μ : L.Functional | ∀ t (g : k.Γ'), μ (.mk 1 (L.ρ g t)) = toGp g.1 • μ (.mk 1 t)}
```
