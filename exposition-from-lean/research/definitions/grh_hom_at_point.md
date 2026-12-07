---
type: definition
title: "Adelic coordinates of a homomorphism in the chosen frames"
status: draft
depends_on: [grh_space_2, grh_a, grh_mat_to_vec, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.homAtPoint"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "20-21"
  statement_hash: "47f86bba6a9a"
  proof_hash: "354a11f36ea0"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_E=(V_E^\infty\to\mathbb C)\times\mathbb A_{E,f}`$ for the [ring of adeles with complex infinite components](grh_a.md), where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$. Let $`\iota`$ and $`\iota'`$ be finite index sets, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$. Take [Hermitian spaces with chosen adelic points](grh_space_2.md) $`V`$ for $`(E,\iota,\varepsilon)`$ and $`V'`$ for $`(E,\iota',\varepsilon')`$. The data of $`V`$ are a matrix $`J`$ over $`E`$, an invertible adelic matrix $`x`$, and the Gram identity $`x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A}`$. Here $`J_{\mathbb A}`$ is obtained by applying the diagonal adele embedding entrywise, $`*`$ denotes conjugate transpose, and the [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity at the finite places. The data of $`V'`$ are defined in the same way with $`\iota'`$ and $`\varepsilon'`$. Write $`x'`$ for its chosen adelic matrix.

We write $`\mathrm{vec}_{V,V'}`$ for the additive monoid homomorphism from $`\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$ to the functions $`\iota'\times\iota\to\mathbb A_E`$, with pointwise addition, given by

```math
\bigl(\mathrm{vec}_{V,V'}(Y)\bigr)(i',i)=\bigl((x')^{-1}Yx\bigr)_{i',i}.
```

That is, $`\mathrm{vec}_{V,V'}(Y)=\mathrm{vec}((x')^{-1}Yx)`$, where $`\mathrm{vec}`$ [↗](grh_mat_to_vec.md) reads [a matrix as a function on row and column pairs](./grh_mat_to_vec.md). This formula holds for every adelic matrix $`Y`$ in the domain and every row-column pair $`(i',i)`$. The homomorphism consists of the function given by this formula together with the preservation laws for zero and addition. Both laws follow from multiplication by the fixed matrices $`(x')^{-1}`$ and $`x`$ and from reading matrix entries pointwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L20-L21)

```lean
/-- The additive map y ↦ x'⁻¹ y x, taking an adelic matrix V → V' in rational coordinates to its
coordinates in the adelic frame of Hom(V, V'). -/
noncomputable def Space.homAtPoint (V : Space E ι ε) (V' : Space E _ ε') := show Matrix ι' ι
  (𝔸 E) →+ _ from .mk' (matToVec <| V'.x⁻¹.1 * · * V.x.1) (by simp)
```
