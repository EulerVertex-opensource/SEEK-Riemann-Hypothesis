---
type: definition
title: "Finite adelic element of a filling term"
status: draft
depends_on: [grh_filling_classes, grh_filling_g_2, grh_term_position, grh_incl_h_fin, grh_rat_to_fin, grh_filling_g_fin, grh_lat_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termElem"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "357-357"
  statement_hash: "7fa26cfd109f"
  proof_hash: "5247bf687fc6"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape and $`S`$ a filling datum over $`E`$ of shape $`\mathfrak{s}`$, with prime $`N`$. Fix $`c\in\mathcal C_S`$, the [set of classes](grh_filling_classes.md) of $`S`$: the double-coset set $`\Gamma_f\backslash U(X_0)(\mathbb A_{E,f})/K_c`$ for the standard form on the index set $`\kappa`$, where $`\Gamma_f`$ is the finite adelic image of the rational unitary group and $`K_c`$ is the column-level subgroup of $`S`$.

For each pair $`p=(c',\gamma)\in\mathcal C_S\times G_S(E)`$, where $`G_S(E)`$ is the [unitary group](grh_filling_g_2.md) over $`E`$ for the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, we write $`\mathrm{pos}_S(c,c',\gamma)`$ for the finite adelic element of the term $`p`$:

```math
\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\,\gamma_f\,h_{c'}\in G^{\mathrm{lat}}_f.
```

This is the [finite adelic position](grh_term_position.md) of $`\gamma`$ between $`c`$ and $`c'`$, evaluated at the components of $`p`$. Here $`h_d`$, for each class $`d`$, is the [image](grh_incl_h_fin.md) in $`G^{\mathrm{lat}}_f`$ of a fixed representative $`\tilde d`$ of $`d`$. The [rational-to-finite homomorphism](grh_rat_to_fin.md) $`\gamma\mapsto\gamma_f`$ sends $`\gamma`$ to its finite adelic image written in the lattice basis. Inversion and multiplication take place in $`G^{\mathrm{lat}}_f`$, the [unitary group over the finite adeles](grh_filling_g_fin.md) $`\mathbb A_{E,f}`$ for the form with $`\varrho`$ hyperbolic pairs and lattice-basis [middle Gram matrix](grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,\mathbb A_f}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L357-L357)

```lean
/-- For a class c and a pair p = (c',γ), the finite adelic element h_c⁻¹γh_{c'}. -/
abbrev termElem (p : S.Classes × S.G E) := S.termPosition c p.1 p.2
```
