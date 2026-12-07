---
type: definition
title: "The Kisin submodule over Fontaine’s ring $A_{\\inf}$"
status: draft
depends_on: [lib_ainf_cyclotomic_elements, grh_ainf_lattice, grh_jump_lattice_forms, grh_hodge_fil, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.kisinAinf"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "230-231"
  statement_hash: "466d7850516c"
  proof_hash: "8af7eba9ed26"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$, with distinguished subgroup $`\Gamma'\leq\Gamma`$ of $`k`$. Let $`O`$ be a [coefficient object](grh_kummer_chart_coeffs.md) for $`k`$ and $`L`$ a [jump lattice](grh_jump_lattice.md) over $`O`$, with underlying Galois lattice $`(T,\rho)`$, where $`T`$ is a finite free $`O`$-module and $`\rho`$ is an $`O`$-linear representation of $`\Gamma`$ on $`T`$. Use the compatible $`\mathbb Z_p`$-module structure of $`T`$ to form

```math
M=W(C^\flat)\otimes_{\mathbb Z_p}T,
\qquad P=\mathrm{span}_{A_{\inf}}\{1\otimes t\mid t\in T\}\subseteq M.
```

Thus $`P=A_{\inf}\otimes_{\mathbb Z_p}T`$ is the $`A_{\inf}`$-span [of the lattice](grh_ainf_lattice.md). Here $`\mathcal O_C^\flat`$ is the tilt of the ring of integers of $`C_p`$, $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$, and $`A_{\inf}=W(\mathcal O_C^\flat)`$ acts on the first tensor factor. Put $`\tau=[\varepsilon^{1/p}]-1\in A_{\inf}`$, the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), where brackets denote the Teichmüller lift of the chosen element $`\varepsilon^{1/p}`$. Write $`\varphi`$ for the action of Witt-vector Frobenius on the first tensor factor, leaving the second factor fixed.

Let $`\mathcal F_L`$ be the set of [de Rham forms](grh_jump_lattice_forms.md) on $`L`$, the $`A_{\inf}`$-linear maps $`\mu\colon M\to B_{\mathrm{dR}}`$ satisfying, for every $`t\in T`$ and every $`g\in\Gamma'`$,

```math
\mu(1\otimes\rho(g)t)=j(g)\cdot\mu(1\otimes t).
```

The action on the right is the Galois action on $`B_{\mathrm{dR}}`$. We write $`\mathfrak M_{\inf}=\mathfrak M_{\inf}(L)`$ for the Kisin submodule over $`A_{\inf}`$, the $`A_{\inf}`$-submodule of $`M`$ with underlying set

```math
\left\{x\in M\;\middle|\;
(\exists a\in\mathbb Z_{\geq 0},\ \tau^a x\in P)
\ \land\ 
(\forall n\in\mathbb Z_{\geq 0},\ \forall\mu\in\mathcal F_L,\ \mu(\varphi^{n+1}x)\in B_{\mathrm{dR}}^+)
\right\}.
```

Here $`B_{\mathrm{dR}}^+=\mathrm{Fil}^0B_{\mathrm{dR}}`$ is viewed in its fraction field $`B_{\mathrm{dR}}`$ as the zeroth step of the [Hodge filtration](grh_hodge_fil.md). The underlying set is the intersection of the saturation of $`P`$ by the powers of $`\tau`$ with the submodule cut out by the displayed Frobenius conditions. Zero, addition, and scalar multiplication are inherited from $`M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L230-L231)

```lean
/-- The A_inf-module of the x in A_inf[1/τ] ⊗ L with μ(φ^n x) in B_dR^+ for all n ≥ 1 and all μ
in `Lift.KummerChart.JumpLattice.forms`. -/
def kisinAinf := saturateBy (.powers tau) L.ainfLattice ⊓ ⟨⟨⟨{x | ∀ n, ∀ μ ∈ L.forms, μ (φ ^ (n + 1)
  • x) ∈ hodgeFil 0}, by aesop⟩, by simp⟩, by simp_all [frobGroup_smul_smul, smul_of_tower_mem]⟩
```
