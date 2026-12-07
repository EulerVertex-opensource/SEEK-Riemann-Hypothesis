---
type: definition
title: "Saturation of the Kisin module by the Frobenius iterates of the chart element"
status: draft
depends_on: [grh_kisin_ainf, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.kisinLocAinf"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "253-253"
  statement_hash: "5ab30221cf1f"
  proof_hash: "ce00c12d5802"
uses_definitions: [grh_frob_e]
---

## Statement

Let $`p\in\mathbb N`$ be prime, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for this data, a [coefficient datum](grh_kummer_chart_coeffs.md) $`O`$ for $`k`$, and a [jump lattice](grh_jump_lattice.md) $`L`$ over $`O`$. Write $`T`$ for the underlying finite free module of $`L`$ over the coefficient ring of $`O`$, with its compatible $`\mathbb Z_p`$-module structure and its linear representation $`\rho`$ of $`\Gamma`$ over that ring.

Let $`\mathcal O_C^\flat`$ be the tilt of the ring of integers of $`C_p`$ and $`C^\flat`$ its fraction field. Write $`A_{\inf}=W(\mathcal O_C^\flat)`$, where $`W`$ denotes the $`p`$-typical Witt vectors. The ambient module is

```math
V=W(C^\flat)\otimes_{\mathbb Z_p}T,
```

with $`A_{\inf}`$ acting on the first factor through its algebra map to $`W(C^\flat)`$. Let $`S\subseteq A_{\inf}`$ be the image of the power series map of the underlying chart of $`k`$. Let $`E\in S`$ be the image of $`X^e A+p`$, where $`e\in\mathbb N`$ is the underlying chart's exponent and $`A`$ is its unit series. Witt-vector Frobenius preserves $`S`$, so it restricts to an endomorphism $`\varphi_S\colon S\to S`$. For each $`a\in\mathbb N`$, let $`E_a\in A_{\inf}`$ be the image of the [Frobenius iterate](grh_frob_e.md) $`\varphi_S^{\circ a}(E)`$ under the inclusion $`S\hookrightarrow A_{\inf}`$.

Put $`N=\mathrm{span}_{A_{\inf}}\{1\otimes t:t\in T\}`$ and $`\tau=[\varepsilon^{1/p}]-1\in A_{\inf}`$, where the brackets denote the Teichmüller lift of the chosen tilt element. Let $`\mathcal F_L`$ consist of the $`A_{\inf}`$-linear maps $`\mu\colon V\to B_{\mathrm{dR}}`$ satisfying $`\mu(1\otimes\rho(g)t)=j(g)\cdot\mu(1\otimes t)`$ for every $`t\in T`$ and $`g`$ in the subgroup $`\Gamma'`$ of $`k`$. Let $`\Phi`$ act on $`V`$ by Witt-vector Frobenius on the first tensor factor and the identity on $`T`$. The [Kisin submodule](grh_kisin_ainf.md) $`\mathfrak M_{\inf}=\mathfrak M_{\inf}(L)`$ consists of the $`y\in V`$ for which some $`b\in\mathbb N`$ satisfies $`\tau^b\cdot y\in N`$ and for which $`\mu(\Phi^{n+1}y)\in B_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}`$ for every $`n\in\mathbb N`$ and every $`\mu\in\mathcal F_L`$.

We write $`\mathfrak M_{\inf}^{\mathrm{loc}}=\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ for the $`A_{\inf}`$-submodule of $`V`$ with underlying set

```math
\left\{x\in V:\exists r\in\mathbb N,\ \exists(a_1,\ldots,a_r)\in\mathbb N^r,\ \left(\prod_{i=1}^r E_{a_i}\right)\cdot x\in \mathfrak M_{\inf}\right\}.
```

The case $`r=0`$ uses the empty product $`1`$. The indices $`a_i`$ may repeat and may be zero, so the generators include $`E_0`$, the image of $`E`$ in $`A_{\inf}`$. Zero, addition and scalar multiplication are inherited from $`V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L253-L253)

```lean
/-- The module M = `Lift.KummerChart.JumpLattice.kisinAinf` with all φ^a E inverted: the x in W(C^♭)
⊗ L that some finite product of the φ^a E multiplies into M. -/
def kisinLocAinf := saturateBy (.closure (range (k.frobE · |>.1))) L.kisinAinf
```
