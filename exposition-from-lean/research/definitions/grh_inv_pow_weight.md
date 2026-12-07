---
type: definition
title: "Inverse-power weight of a finite adelic term"
status: draft
depends_on: [grh_term_elem, grh_shape_k, grh_filling_classes, grh_filling_g_2, grh_filling_g_fin, grh_rat_to_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.invPowWeight"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "375-375"
  statement_hash: "9962b66492af"
  proof_hash: "c7caed22a554"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape with $`\rho`$ hyperbolic pairs, a finite middle index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Set $`k=|\kappa|`$, the [number of indices](grh_shape_k.md). Fix a filling datum $`S`$ for $`(E,\mathfrak{s})`$ and $`c\in\mathcal C_S`$, the [class set](grh_filling_classes.md): the double-coset set for the standard unitary space on $`\kappa`$ at the column level of $`S`$.

Take any function $`n:G^{\mathrm{lat}}_f\to\mathbb N`$ and any pair $`p=(c',\gamma)\in\mathcal C_S\times G_S(E)`$. Here $`G_S(E)`$ is the [unitary group](grh_filling_g_2.md) over $`E`$ in the rational basis, and $`G^{\mathrm{lat}}_f`$ is the [unitary group over the finite adeles](grh_filling_g_fin.md) of $`E`$ in the lattice basis. The [term element](grh_term_elem.md) is

```math
 \mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\,\gamma_f\,h_{c'}\in G^{\mathrm{lat}}_f,
```

where $`\gamma_f`$ is the [finite adelic image](grh_rat_to_fin.md) of $`\gamma`$ in the lattice basis and, for each class $`d`$, $`h_d\in G^{\mathrm{lat}}_f`$ is the image of the chosen representative of $`d`$. The inverse-power weight is the element of $`[0,\infty]`$, denoted $`n(\mathrm{pos}_S(c,c',\gamma))^{-k}`$, defined by

```math
 n(\mathrm{pos}_S(c,c',\gamma))^{-k}
 =\left(n(\mathrm{pos}_S(c,c',\gamma))^k\right)^{-1}.
```

The natural number $`n(\mathrm{pos}_S(c,c',\gamma))`$ is viewed as a real number, inversion takes place in $`\mathbb R`$ with $`0^{-1}=0`$, and the nonnegative result is then regarded in $`[0,\infty]`$. Since $`k_0\in\kappa`$, we have $`k\ge 1`$. Thus the weight is $`0`$ when $`n(\mathrm{pos}_S(c,c',\gamma))=0`$ and the finite reciprocal $`1/n(\mathrm{pos}_S(c,c',\gamma))^k`$ otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L375-L375)

```lean
/-- For p = (c', γ) and a function n with natural values, the weight n(h_c⁻¹γh_c')^(−k), k =
|κ|, in [0, ∞], with the inverse of 0 read as 0. -/
def invPowWeight (n : _ → ℕ) p := ENNReal.ofReal (n (S.termElem c p) ^ 𝔰.k)⁻¹
```
