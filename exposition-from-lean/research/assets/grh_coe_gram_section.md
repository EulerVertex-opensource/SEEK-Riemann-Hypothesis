---
type: lemma
title: "The underlying matrix of the Gram section on the open cell"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gram_section, grh_section_matrix, grh_shape_open_cell, grh_u_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "coe_gramSection"
  module: "New.RealPlace.GramSection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSection.lean"
  lines: "55-55"
  statement_hash: "ac64119a591f"
  proof_hash: "4027924e951c"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`Z`$ be a complex $`(\rho+1)\times(\rho+1)`$ matrix indexed by $`\{0,\ldots,\rho\}`$. Assume $`Z`$ lies in the [open cell](../definitions/grh_shape_open_cell.md) $`\mathbb D_{\mathfrak s}`$, meaning that $`\det Z\ne0`$ and $`|(Z^{-1})_{\rho,\rho}|<1`$. Then the underlying complex matrix of the [Gram section](../definitions/grh_gram_section.md) $`\gamma_Z\in G_1(\mathfrak s)`$ is the [section matrix](../definitions/grh_section_matrix.md) $`\gamma_{Z,W,s}`$, with $`W`$ and $`s`$ as below.

Here $`G_1(\mathfrak s)`$ is the unitary group of the Hermitian form with $`\rho`$ hyperbolic pairs $`(e_j,e_j^*)`$, the identity form on the summand indexed by $`\kappa`$, and Gram entry $`-1`$ at $`z`$. Both matrices in the equality are indexed by this full basis. To spell out the formula, let $`F`$ and $`F'`$ have columns $`(e_1,\ldots,e_\rho,z)`$ and $`(e_1^*,\ldots,e_\rho^*,x_{k_0})`$, respectively. Write $`D(t)=\mathrm{diag}(1,\ldots,1,t)`$, let $`W=Z^*`$ be the conjugate transpose, and let $`s`$ be the principal complex square root of $`1-(Z^{-1})_{\rho,\rho}(W^{-1})_{\rho,\rho}`$. For invertible $`(\rho+1)\times(\rho+1)`$ matrices $`A,B`$, put

```math
\Upsilon(A,B)=D(0)-I-D(0)B^{-1}\bigl(I-D(1/2)\bigr)A^{-1}D(2).
```

With $`S=(F \Upsilon(Z,W)+F'D(s))Z`$, the matrix in the conclusion is

```math
\gamma_{Z,W,s}=I+(S-F)F^*+\bigl((FW^{-1}-S \Upsilon(W,Z))D(s^{-1})-F'\bigr)(F')^*.
```

## Proof

By definition, $`\gamma_Z`$ is the [element of the unitary group with prescribed underlying matrix](../definitions/grh_u_of.md) $`M`$, where $`M`$ is selected by the case distinction in that definition. The case distinction selects $`\gamma_{Z,W,s}`$ when $`Z\in\mathbb D_{\mathfrak s}`$ and the identity matrix otherwise. Hence the underlying matrix of $`\gamma_Z`$ is $`M`$. The given membership hypothesis selects the first case, so $`M=\gamma_{Z,W,s}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSection.lean#L55-L55)

```lean
/-- For Z in the open set Ω (Z invertible, with last diagonal entry of Z⁻¹ of absolute value
less than 1), the matrix underlying the section γ_Z ∈ G₁ equals the explicit matrix
`sectionMatrix` at Z. -/
lemma coe_gramSection : (gramSection Z).1.1 = sectionMatrix Z := ite_eq_left h
```
