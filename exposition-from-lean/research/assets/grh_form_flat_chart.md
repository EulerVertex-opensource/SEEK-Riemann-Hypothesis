---
type: lemma
title: "Hermitian form value on the flat chart"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_flat_chart, grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.form_flatChart"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "170-172"
  statement_hash: "a51ac84a0824"
  proof_hash: "0b843c45a310"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Write $`\delta\in A^\times`$ for its distinguished skew-adjoint unit and $`\tau\in A`$ for its distinguished element satisfying $`\tau+\bar\tau=1`$. Let $`\iota`$ be a finite index set, $`T\in A^{\iota\times\iota}`$, and $`b\in A`$ with $`\bar b=-b`$. Assume $`T^{\mathrm H}=T`$, where $`T^{\mathrm H}`$ denotes conjugate transpose. Write $`A^-=\{a\in A:\bar a=-a\}`$. For every $`p=((t,w),a)\in(A\times A^\iota)\times A^-`$ such that $`t`$ is a unit, let $`v=\varphi_{T,b}(p)`$ in $`A^{\{0,1\}\sqcup\iota}`$ be the value of the [flat chart](../definitions/grh_flat_chart.md), which is

```math
v=\bigl((\bar t^{-1}\tau(\delta^{-1}b-\bar w\cdot(Tw))+ta,\ t),\ w\bigr).
```

Here bars on vectors act componentwise, and $`\cdot`$ is the ordinary finite dot product. Let $`G=\mathsf H\oplus T`$ be the block diagonal matrix with blocks $`\begin{pmatrix}0&1\\1&0\end{pmatrix}`$ and $`T`$. Then

```math
\bar v\cdot(Gv)=\delta^{-1}b.
```

## Proof

Put $`D=\delta^{-1}b-\bar w\cdot(Tw)`$. Then $`\bar D=D`$, because $`\delta^{-1}`$ and $`b`$ are skew-adjoint and $`T`$ is Hermitian. Let $`x`$ be the first coordinate of $`v`$. Since $`G`$ swaps the first two coordinates and acts by $`T`$ on $`w`$, we get $`\bar v\cdot(Gv)=\bar xt+\bar tx+\bar w\cdot(Tw)`$. Using $`\bar a=-a`$, the two terms $`\pm\bar tta`$ cancel, leaving $`\bar xt+\bar tx=(\bar\tau+\tau)D=D`$, so the total is $`\delta^{-1}b`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L170-L172)

```lean
lemma form_flatChart (hT : Tᴴ = T) {p} (h : IsUnit p.1.1) :
  star (flatChart T b p) ⬝ᵥ planeSumGram T *ᵥ flatChart T b p =
  skewUnit⁻¹.1 * b := by simp [flatChart, fromBlocks_mulVec, star_sumElim, inverse_star]; grind
```
