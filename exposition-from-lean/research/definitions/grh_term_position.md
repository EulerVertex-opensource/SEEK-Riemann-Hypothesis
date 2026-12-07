---
type: definition
title: "Finite adelic position of a rational element between two classes"
status: draft
depends_on: [grh_rat_to_fin, grh_filling_h, grh_incl_h_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termPosition"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "233-233"
  statement_hash: "d7f38bd5797d"
  proof_hash: "467c10c551e7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix filling data $`S`$ for $`E`$ and $`\mathfrak{s}`$.

Write $`H_f`$ for the unitary group of the standard Hermitian form on $`X_0`$ over the finite adeles $`\mathbb A_{E,f}`$. Let $`\Gamma_f`$ be the image in $`H_f`$ of the rational points of this standard unitary group, and let $`K_c`$ be the column level of $`S`$. The set of classes is $`\mathcal C_S=\Gamma_f\backslash H_f/K_c`$. Write $`G_S(E)`$ for the unitary group over $`E`$ of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the natural number of $`S`$, using the CM involution on $`E`$. Write $`G^{\mathrm{lat}}_f`$ for the finite adelic unitary group of the form in the lattice basis specified by $`S`$.

For a class $`d\in\mathcal C_S`$, let $`\tilde d\in H_f`$ be its chosen representative and let $`h_d\in G^{\mathrm{lat}}_f`$ be the image of $`\tilde d`$ under the [inclusion](grh_incl_h_fin.md) of $`H_f`$ into $`G^{\mathrm{lat}}_f`$ in the lattice basis. The [homomorphism](grh_rat_to_fin.md) $`\gamma\mapsto\gamma_f`$ sends a rational matrix to its diagonal adelic image, takes its finite component, and expresses the result in the lattice basis.

Given $`c\in\mathcal C_S`$, then $`c'\in\mathcal C_S`$, and then $`\gamma\in G_S(E)`$, we write $`\mathrm{pos}_S`$ for the term position, defined by

```math
\mathrm{pos}_S(c,c',\gamma)
= h_c^{-1}\,\gamma_f\,h_{c'}\in G^{\mathrm{lat}}_f.
```

The inverse and both multiplications are taken in $`G^{\mathrm{lat}}_f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L233-L233)

```lean
/-- The element h_c⁻¹ γ h_c' of the finite adelic unitary group, for classes c, c' and a
rational element γ. -/
def termPosition := (S.h c)⁻¹ * S.ratToFin γ * S.h c'
```
