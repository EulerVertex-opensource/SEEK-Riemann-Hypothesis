---
type: definition
title: "Finite adelic basis matrix attached to a filling class"
status: draft
depends_on: [grh_filling_classes, grh_to_bessel_h, grh_lat_basis, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classBasis"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "57-57"
  statement_hash: "4b3ac2219f1a"
  proof_hash: "68a50029b3b2"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the finite adele ring with its CM involution $`a\mapsto a^*`$, $`N`$ for the natural-number prime of $`S`$ viewed in $`A`$, $`\bar\pi\in A^\times`$ for the idele of $`S`$, and $`K_c`$ for the column level of $`S`$.

Let $`G_f=\{g\in\mathrm{GL}_{\kappa}(A):g^\dagger g=I_\kappa\}`$, where $`g^\dagger`$ is the conjugate transpose, and let $`\Gamma_f`$ be the image in $`G_f`$ of the corresponding group over $`E`$ under the diagonal embedding into the finite adeles. For $`c\in \mathcal C_S=\Gamma_f\backslash G_f/K_c`$, the [set of classes](grh_filling_classes.md), let $`h_c\in G_f`$ be a fixed representative of $`c`$.

Index the rows and columns by $`J=\{0,\dots,\varrho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\})`$. Denote the standard coordinate vectors in the four blocks by $`e_a`$, $`x_i`$, $`z`$, and $`e_a^*`$, respectively. Let $`B^{\mathrm{lat}}\in\mathrm{GL}_J(A)`$ be the [lattice basis matrix](grh_lat_basis.md) of $`S`$: the identity matrix with its $`k_0`$-column in the $`\kappa`$-block replaced by
```math
(\bar\pi^*)^{-1}x_{k_0}+(\bar\pi\bar\pi^*)^{-1}z.
```
The inverses here are inverses of units, and $`\bar\pi\bar\pi^*=N`$ by the filling data. We write $`B_c`$ for the following product in the group of invertible $`J\times J`$ matrices over $`A`$:
```math
B_c=\mathrm{diag}(I_{\varrho},h_c,1,I_{\varrho})\,B^{\mathrm{lat}}.
```
The block diagonal factor is the underlying matrix of $`\iota_{\mathfrak s,N}(h_c)`$, the [block-diagonal embedding](grh_to_bessel_h.md) of the identity-form unitary group at the parameter $`N`$. It acts by $`h_c`$ on the $`\kappa`$-block and fixes $`z`$ and both hyperbolic blocks.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L57-L57)

```lean
/-- For a class c with representative h_c, the finite adelic matrix h_c·`Filling.latBasis`, whose
columns form a basis of the lattice h_cΛ₀ in rational coordinates. -/
def classBasis (c : S.Classes) := (toBesselH _ ↑S.N c.out).1 * S.latBasis
```
