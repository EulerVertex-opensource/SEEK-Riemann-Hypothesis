---
type: definition
title: "Rational unitary elements over a residue-level element between two classes"
status: draft
depends_on: [grh_term_position, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_filling_classes, grh_g_res, grh_bessel_index, grh_filling_g_fin, grh_rat_to_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termsOver"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "237-237"
  statement_hash: "3688e77f4827"
  proof_hash: "9cc37213a43a"
uses_definitions: [grh_filling_reduction]
---

## Statement

**Description.** For a filling $`S`$, double coset classes $`c, c'`$ and a residue-level element $`s`$, the set $`\mathcal T(c,s,c')`$ consists of the rational unitary group elements $`\gamma`$ for which $`h_c^{-1}\gamma_f\, h_{c'}`$ lies in the lattice stabiliser and has reduction $`s`$.

**Definition.** Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md) and $`\mathfrak{s}`$ a [shape](grh_shape_2.md). Let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Take $`c, c'`$ in the [class set](grh_filling_classes.md) $`\mathcal C_S`$ and $`s`$ in the [finite residue group](grh_g_res.md) $`\mathsf G_S`$. Here $`\mathsf G_S=\prod_i\prod_{w\in \mathcal P_i} \mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w)`$, where $`\mathcal P_i`$ is the set of chosen places of $`S`$ over the $`i`$-th level prime, $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](grh_bessel_index.md) of $`\mathfrak s`$, and $`k_w`$ is the residue field at $`w`$. Write $`G_S(E)`$ for the rational unitary group, with $`E`$ carrying its CM involution. Write $`G^{\mathrm{lat}}_f`$ for the [finite adelic unitary group in the lattice basis](grh_filling_g_fin.md). Let $`K^{\mathrm{lat}}\le G^{\mathrm{lat}}_f`$ be the lattice stabilizer, the subgroup of elements whose matrices lie in $`\mathrm{GL}(\widehat{\mathcal O}_E)`$. Let $`\mathrm{red}:K^{\mathrm{lat}}\to \mathsf G_S`$ be the reduction homomorphism, which reduces entries modulo each chosen place.

The [term position](grh_term_position.md) of $`\gamma\in G_S(E)`$ is the following element of $`G^{\mathrm{lat}}_f`$, where $`h_c`$ is the element of $`G^{\mathrm{lat}}_f`$ attached by $`S`$ to $`c`$ and $`\gamma_f`$ is the [finite adelic image](grh_rat_to_fin.md) of $`\gamma`$ in the lattice basis.

```math
\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\cdot \gamma_f\cdot h_{c'}.
```

Then we write

```math
\mathcal T(c,s,c')=\{\gamma\in G_S(E)\mid \exists\, k\in K^{\mathrm{lat}},\ \mathrm{red}(k)=s\ \wedge\ k=\mathrm{pos}_S(c,c',\gamma)\},
```

where the last equality is taken in $`G^{\mathrm{lat}}_f`$, that is, for the underlying element of $`k`$. This is a subset of $`G_S(E)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L237-L237)

```lean
def termsOver := {γ | ∃ k, S.reduction k = s ∧ k = S.termPosition c c' γ}
```
