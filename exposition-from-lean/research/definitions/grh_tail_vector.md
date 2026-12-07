---
type: definition
title: "Tail vector in Bessel lattice coordinates"
status: draft
depends_on: [grh_bessel_lattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tailVector"
  module: "New.Filling.StandardLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StandardLevel.lean"
  lines: "21-22"
  statement_hash: "a7c760aaa7b5"
  proof_hash: "2c5ffc5b4942"
---

## Statement

Let $`A`$ be a commutative ring with an involution $`a\mapsto\bar a`$, and let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. For $`\pi\in A^\times`$, $`t\in A`$, and $`x\colon\kappa\to A`$, we define the tail vector $`B^{\mathrm{lat}}(\pi)^{-1}\bigl(x-(\pi\bar\pi)^{-1}tz\bigr)\colon I\to A`$, where

```math
I=\{0,\ldots,\varrho-1\}\sqcup\bigl((\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\}\bigr).
```

The singleton $`\{*\}`$ indexes the basis vector $`z`$. Here $`\bar\pi`$ is the image of $`\pi`$ under the involution, and $`B^{\mathrm{lat}}(\pi)`$ is the [Bessel lattice basis matrix](grh_bessel_lattice_basis.md), the invertible matrix whose columns are the Bessel lattice basis vectors in standard coordinates. Its columns on the two outer blocks and at $`z`$ are the corresponding standard basis vectors. For $`i\in\kappa`$ with $`i\ne k_0`$, its column at $`i`$ is the standard basis vector $`e_i`$. Its column at $`k_0`$ is $`\bar\pi^{-1}e_{k_0}+(\pi\bar\pi)^{-1}z`$. Inverses of these units are taken in $`A^\times`$ and then viewed in $`A`$.

The defining formula is inverse matrix multiplication on the standard coordinate column with zero outer blocks, entries $`x(i)`$ on $`\kappa`$, and entry $`-(\pi\bar\pi)^{-1}t`$ at $`z`$:

```math
B^{\mathrm{lat}}(\pi)^{-1}\bigl(x-(\pi\bar\pi)^{-1}tz\bigr)=B^{\mathrm{lat}}(\pi)^{-1}\bigl(0\oplus((x\oplus[-(\pi\bar\pi)^{-1}t])\oplus 0)\bigr).
```

Thus its two outer blocks are zero, its entry at $`i\ne k_0`$ in $`\kappa`$ is $`x(i)`$, its entry at $`k_0`$ is $`\bar\pi\,x(k_0)`$, and its entry at $`z`$ is $`-\pi^{-1}x(k_0)-(\pi\bar\pi)^{-1}t`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StandardLevel.lean#L21-L22)

```lean
/-- The vector x − (ππ̄)⁻¹t z of X₀ ⊕ Az, for x in A^κ and t in A, written in the lattice basis. -/
noncomputable def tailVector {A : Type} {𝔰} [CommRing A] [StarRing A] (π : Aˣ) t x :=
  (besselLatticeBasis 𝔰 π)⁻¹.1 *ᵥ (0 ⊕ᵥ ((x ⊕ᵥ fun _ ↦ -(π * star π)⁻¹ * t) ⊕ᵥ 0))
```
