---
type: definition
title: "Continuous real-linear extraction of selected matrix entries"
status: draft
depends_on: [grh_bessel_index, grh_e_star]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "freeEntries"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "68-72"
  statement_hash: "573d70dccba3"
  proof_hash: "bb44af5e9556"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`A=\{0,\ldots,\varrho-1\}`$, with $`A=\varnothing`$ when $`\varrho=0`$. The [Bessel index set](grh_bessel_index.md) is $`I_{\mathrm{Bessel}}=A\sqcup((\kappa\sqcup\{\ast\})\sqcup A)`$. For $`a\in A`$, write $`e_a`$ and $`e_a^*`$ for its images in the first and last summands, respectively.

For any predicate $`p`$ on $`A\times I_{\mathrm{Bessel}}`$, let $`P=\{(a,i)\in A\times I_{\mathrm{Bessel}}:p(a,i)\}`$. We write $`\mathrm{ent}_p\colon\mathbb C^{I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}}\to\mathbb C^P\times\mathbb R^A`$ for the continuous $`\mathbb R`$-linear map

```math
\mathrm{ent}_p(M)=\bigl((M(e_a,i))_{(a,i)\in P},\ (\mathrm{Im}M(e_a,e_a^*))_{a\in A}\bigr).
```

Here $`M(r,c)`$ denotes the entry in row $`r`$ and column $`c`$, and each target factor is a space of functions on its indicated index set. An empty index set gives the unique empty function. The map is additive and commutes with real scalar multiplication coordinatewise because entry evaluation and the imaginary-part map are real-linear. The same coordinate maps are continuous, so the displayed map is continuous in the product topologies.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L68-L72)

```lean
/-- The continuous ℝ-linear map sending a matrix M to its entries M(e_a, i) at the positions (a,
i) satisfying p, together with the imaginary parts of the entries M(e_a, e*_a). -/
@[simps apply_fst apply_snd] def freeEntries (p : Fin 𝔰.ϱ × 𝔰.BesselIndex → _) :
    Matrix 𝔰.BesselIndex 𝔰.BesselIndex ℂ →L[ℝ] (Subtype p → ℂ) × (Fin 𝔰.ϱ → ℝ) where
  toFun M := (fun x ↦ M (.inl x.1.1) x.1.2, fun a ↦ (M (.inl a) (eStar a)).im)
  map_add' := by simp [funext_iff]
  map_smul' := by simp [funext_iff]
```
