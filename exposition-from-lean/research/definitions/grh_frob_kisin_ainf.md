---
type: definition
title: "Frobenius translate of the Kisin submodule over $A_{\\inf}$"
status: draft
depends_on: [grh_kisin_ainf, grh_semilinear_act, lib_ainf_cyclotomic_elements, grh_ainf_lattice, grh_jump_lattice_forms, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.frobKisinAinf"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "249-249"
  statement_hash: "0daf8fd9059c"
  proof_hash: "de29aba584c1"
uses_definitions: []
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$, with subgroup $`\Gamma'\le\Gamma`$. Let $`(O,\zeta)`$ be a [coefficient datum](grh_kummer_chart_coeffs.md) for $`k`$, with coefficient ring $`O`$, and let $`L`$ be a [jump lattice](grh_jump_lattice.md) over $`(O,\zeta)`$. Write $`T`$ for the underlying finite free $`O`$-module of $`L`$, with its compatible $`\mathbb Z_p`$-module structure and its $`O`$-linear representation $`\rho`$ of $`\Gamma`$. Put $`A_{\inf}=W(\mathcal O_C^\flat)`$ and $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$, where $`\mathcal O_C^\flat`$ is the tilt of the ring of integers of $`C_p`$ and $`W`$ denotes the $`p`$-typical Witt vectors.

The ambient module is $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$, with $`A_{\inf}`$ acting through the first tensor factor. Write $`\varphi`$ for the action of $`(1,1_\Gamma)\in\mathbb Z\times\Gamma`$ on $`V`$ under the [Frobenius–Galois semilinear action](grh_semilinear_act.md). It acts by Witt vector Frobenius on the first factor and by the identity on $`T`$. Let $`\mathfrak M_{\inf}=\mathfrak M_{\inf}(L)`$ be the [Kisin submodule](grh_kisin_ainf.md) over $`A_{\inf}`$. For each $`l\in\mathbb N`$, we write $`\varphi^l(\mathfrak M_{\inf})`$ for the $`A_{\inf}`$-submodule

```math
\varphi^l(\mathfrak M_{\inf})=\{x\in V\mid \varphi^{-l}x\in \mathfrak M_{\inf}\},
```

which is the image of $`\mathfrak M_{\inf}`$ under $`\varphi^l`$. The defining preimage is taken along the additive map $`\varphi^{-l}`$, which is semilinear over inverse $`l`$-fold Frobenius on $`A_{\inf}`$. At $`l=0`$ this map is the identity, so the submodule is $`\mathfrak M_{\inf}`$.

Explicitly, let $`N=A_{\inf}\otimes_{\mathbb Z_p}T`$ be the $`A_{\inf}`$-span [↗](grh_ainf_lattice.md) in $`V`$ of $`\{1\otimes t:t\in T\}`$ and let $`\tau=[\varepsilon^{1/p}]-1`$ be the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), with brackets denoting the Teichmüller lift. Let $`\mathcal F_L`$ be the set of [de Rham forms](grh_jump_lattice_forms.md), the $`A_{\inf}`$-linear maps $`\mu\colon V\to B_{\mathrm{dR}}`$ satisfying $`\mu(1\otimes\rho(g)t)=j(g)\cdot\mu(1\otimes t)`$ for every $`t\in T`$ and every $`g\in \Gamma'`$. Then the membership condition for $`\mathfrak M_{\inf}`$ is

```math
y\in \mathfrak M_{\inf}\iff
\bigl(\exists a\in\mathbb N,\ \tau^a y\in N\bigr)
\ \land\
\bigl(\forall n\in\mathbb N,\ \forall\mu\in\mathcal F_L,\ \mu(\varphi^{n+1}y)\in B_{\mathrm{dR}}^+\bigr),\qquad y\in V,
```

where $`B_{\mathrm{dR}}^+=\mathrm{Fil}^0B_{\mathrm{dR}}`$ is viewed inside $`B_{\mathrm{dR}}`$ as the zeroth step of the Hodge filtration.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L249-L249)

```lean
/-- The A_inf-submodule φ^l(M) of W(C^♭) ⊗ L: the x with φ^{−l}x in M =
`Lift.KummerChart.JumpLattice.kisinAinf`. -/
def frobKisinAinf := L.kisinAinf.comap (semilinearAct (φ ^ l)⁻¹)
```
