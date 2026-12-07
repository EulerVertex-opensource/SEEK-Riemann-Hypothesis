---
type: lemma
title: "Letter projections commute with the chart’s Galois submonoid"
status: draft
source:
  kind: note
depends_on: [grh_smul_letter_proj]
uses_definitions: [grh_letter_proj, grh_gal_monoid]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.gal_smul_letterProj"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "62-63"
  statement_hash: "c8f9c0cce6d3"
  proof_hash: "eb1d8f1d61a8"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image, and let $`k`$ be a Kummer chart for $`\Gamma`$, with positive integer parameter $`f`$ and subgroup $`\Gamma'`$. Let $`O`$ be a coefficient object for $`k`$ and let $`L`$ be a jump lattice over $`O`$. Write $`T_L`$ for the underlying lattice with representation $`\rho_L`$, and put $`M_L=W(C^\flat)\otimes_{\mathbb Z_p}T_L`$. The group $`\varphi^{\mathbb Z}\times\Gamma`$ acts diagonally on $`M_L`$ by $`(\varphi^n,\gamma)\cdot(w\otimes t)=\varphi^n(j(\gamma)\cdot w)\otimes\rho_L(\gamma)t`$.

For each letter $`i\in\mathbb F_{p^{f}}^\times`$, let $`\mathrm{pr}_i`$ be the [letter projection](../definitions/grh_letter_proj.md). Explicitly, with $`q=p^{f}-1`$ and $`[\,\cdot\,]`$ the chart’s Teichmüller map, $`\mathrm{pr}_i=q^{-1}\sum_{r=0}^{q-1}([i^{-1}](1\otimes\zeta))^r`$. Here $`\zeta`$ acts on $`T_L`$ by multiplication by the distinguished root $`\zeta`$ of the coefficient object, $`[i^{-1}]`$ acts through the left tensor factor, and $`q^{-1}`$ is taken in $`\mathbb Z_p`$. For every $`g`$ in the [submonoid](../definitions/grh_gal_monoid.md) $`\Gamma'=\{(\varphi^0,\gamma):\gamma\in\Gamma'\}`$ of $`\varphi^{\mathbb Z}\times\Gamma`$ and every $`x\in M_L`$,

```math
g\cdot\mathrm{pr}_i(x)=\mathrm{pr}_i(g\cdot x).
```

## Proof

Write $`g=(\varphi^0,\gamma)`$ with $`\gamma\in\Gamma'`$. The action of $`g`$ on $`M_L`$ is additive, fixes the scalar $`q^{-1}\in\mathbb Z_p`$, and is semilinear along $`j(\gamma)`$, which fixes the Teichmüller lift $`[i^{-1}]`$ because $`\Gamma'`$ fixes the image of $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$; it also commutes with $`1\otimes\zeta`$ because $`\rho_L(\gamma)`$ commutes with multiplication by $`\zeta`$. Hence $`g`$ commutes with $`[i^{-1}](1\otimes\zeta)`$, with its powers, and with $`\mathrm{pr}_i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L62-L63)

```lean
lemma gal_smul_letterProj : ∀ x, g.1 • L.letterProj i x = L.letterProj i (g.1 • x) :=
  smul_letterProj (g.2.choose_spec ▸ (fixes _).1 _)
```
