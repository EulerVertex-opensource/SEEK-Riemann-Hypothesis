---
type: lemma
title: "Form adjoint of a matrix multiplied by a unitary element in rational coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_coord_matrix, grh_to_adele_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.formAdjoint_ratCoordMatrix_mul"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "72-73"
  statement_hash: "91619aeb2bbf"
  proof_hash: "806b96a15cbf"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_E`$ for its adele ring and $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) using these choices at infinity. For a matrix $`B`$ over $`E`$, write $`\iota(B)`$ for its entrywise image under $`\iota`$. Write $`H`$ as a superscript for conjugate transpose with respect to the adelic involution.

Let $`I`$ and $`I'`$ be finite index sets, let $`\varepsilon:I\to\mathbb Z^\times`$ and $`\varepsilon':I'\to\mathbb Z^\times`$ be sign functions, and let $`V_1`$ and $`V''`$ be [spaces](../definitions/grh_space_2.md) over $`E`$ with index sets $`I`$ and $`I'`$ and signs $`\varepsilon`$ and $`\varepsilon'`$, respectively. Each space consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ with $`x^H \iota(J) x`$ equal to the standard form, which is the diagonal sign matrix at every infinite place and the identity over the finite adeles. Write $`J_1`$ and $`J''`$ for the two matrices over $`E`$.

Let $`G(E,\varepsilon)`$ be the product of the groups $`U(\mathrm{diag}\varepsilon)`$ at the infinite places and $`U(I_I)`$ over the finite adeles, where $`U(B)`$ consists of the invertible matrices $`h`$ satisfying $`h^H B h=B`$ and $`I_I`$ is the identity matrix on $`I`$. Write $`M_{V_1}(g)`$ for the [adelic matrix](../definitions/grh_rat_coord_matrix.md) of $`g`$ in the rational coordinates of $`V_1`$. For $`z\in\mathrm{Mat}_{I\times I'}(\mathbb A_E)`$, let $`z^{\#}=\iota(J''^{-1}) z^H\iota(J_1)`$ be its form adjoint with respect to $`V''`$ and $`V_1`$, where the inverse is the matrix inverse over $`E`$, with the convention that a singular matrix has inverse zero. Then for every $`g\in G(E,\varepsilon)`$ and every $`y\in\mathrm{Mat}_{I\times I'}(\mathbb A_E)`$,

```math
(M_{V_1}(g)y)^{\#}=y^{\#} M_{V_1}(g^{-1}).
```

## Proof

The matrix $`M_{V_1}(g)`$ preserves $`\iota(J_1)`$ and $`M_{V_1}(g^{-1})=M_{V_1}(g)^{-1}`$, so $`M_{V_1}(g)^H\iota(J_1)=\iota(J_1)M_{V_1}(g^{-1})`$. Substituting this into $`(M_{V_1}(g)y)^{\#}=\iota(J''^{-1})\,y^H M_{V_1}(g)^H\iota(J_1)`$ gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L72-L73)

```lean
lemma Space.formAdjoint_ratCoordMatrix_mul g y : V''.formAdjoint V₁ (V₁.ratCoordMatrix g * y) =
  V''.formAdjoint V₁ y * V₁.ratCoordMatrix g⁻¹ := by simp [ratCoordMatrix, ← U.form_mul_inv_eq]
```
