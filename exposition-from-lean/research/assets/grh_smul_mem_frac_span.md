---
type: lemma
title: "Frobenius–Galois stability of the saturated lattice span"
status: draft
source:
  kind: note
depends_on: [grh_frob_group_smul_smul, grh_smul_mem_ainf_lattice]
uses_definitions: [grh_frac_span, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice, grh_ainf_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.smul_mem_fracSpan"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "125-126"
  statement_hash: "7df36e5e7d16"
  proof_hash: "2d079d43268e"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for $`\Gamma`$, a [coefficient object](../definitions/grh_kummer_chart_coeffs.md) $`O`$ for $`k`$, and a [jump lattice](../definitions/grh_jump_lattice.md) $`L`$ over $`O`$ for this chart. Write $`T`$ for the underlying module of $`L`$ and $`\rho_L`$ for its representation of $`\Gamma`$.

Write $`W`$ for the $`p`$-typical Witt vector functor, $`\mathcal O^\flat`$ for the tilt of the ring of integers of $`\mathbb C_p`$, and $`C^\flat`$ for the fraction field of $`\mathcal O^\flat`$. Set $`A_{\inf}=W(\mathcal O^\flat)`$ and $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$. Let $`A_{\inf}\otimes_{\mathbb Z_p}T`$ be the $`A_{\inf}`$-span [↗](../definitions/grh_ainf_lattice.md) in $`V`$ of the elements $`1\otimes t`$ for $`t\in T`$, and let its [saturation](../definitions/grh_frac_span.md) be

```math
(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}=\{x\in V:\text{ there is a non-zero-divisor }r\in A_{\inf}\text{ with }r\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T\}.
```

Let $`\varphi^{\mathbb Z}\times\Gamma`$ act diagonally on $`V`$, with $`(\varphi^n,g)`$ sending $`w\otimes t`$ to $`\varphi^n(j(g)w)\otimes\rho_L(g)t`$, where $`\varphi`$ is Witt vector Frobenius. For every $`x\in V`$ and every $`m\in\varphi^{\mathbb Z}\times\Gamma`$, if $`x\in(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$, then $`m\cdot x\in(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$.

## Proof

Choose a non-zero-divisor $`r\in A_{\inf}`$ with $`r\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T`$. Since $`m`$ acts on $`A_{\inf}`$ by a ring automorphism, $`m\cdot r`$ is again a non-zero-divisor, and by semilinearity $`(m\cdot r)\cdot(m\cdot x)=m\cdot(r\cdot x)`$, which lies in $`A_{\inf}\otimes_{\mathbb Z_p}T`$ because that lattice is stable under $`\varphi^{\mathbb Z}\times\Gamma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L125-L126)

```lean
lemma smul_mem_fracSpan : x ∈ fracSpan → m • x ∈ fracSpan :=
  .imp' (m • ·) (by simp_all [smul_eq_zero_iff_eq, ← frobGroup_smul_smul, smul_mem_ainfLattice])
```
