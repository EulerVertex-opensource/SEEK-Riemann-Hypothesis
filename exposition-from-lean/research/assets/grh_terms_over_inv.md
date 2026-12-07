---
type: lemma
title: "Inversion of Terms with Prescribed Reduction"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_terms_over, grh_filling_classes, grh_g_res, grh_rat_to_fin, grh_term_position]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termsOver.inv"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "69-69"
  statement_hash: "85290e543a20"
  proof_hash: "0edfd8365020"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape and $`S`$ a filling of shape $`\mathfrak{s}`$ over $`E`$. Write $`\mathcal T(c,s,c')`$ for the [set of terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$. For every $`c\in\mathcal C_S`$, where $`\mathcal C_S`$ is the [set of column-level double cosets](../definitions/grh_filling_classes.md) for the standard unitary space on $`\kappa`$, every $`s\in\mathsf G_S`$, the [product of the general linear groups](../definitions/grh_g_res.md) on $`I_{\mathrm{Bessel}}`$ over the residue fields at the chosen places indexed by $`i\in\{0,1\}`$, every $`c'\in\mathcal C_S`$, and every $`\gamma\in G_S(E)`$, the unitary group over $`E`$ of the standard-basis Gram matrix of $`S`$, one has

```math
\gamma\in\mathcal T(c,s,c')\quad\Longrightarrow\quad \gamma^{-1}\in\mathcal T(c',s^{-1},c).
```

## Proof

Let $`K^{\mathrm{lat}}`$ be the lattice stabilizer in the finite adelic unitary group $`G^{\mathrm{lat}}_f`$. Write $`\iota`$ for the subgroup inclusion, $`\mathrm{red}`$ for the reduction homomorphism on $`K^{\mathrm{lat}}`$, $`\gamma\mapsto\gamma_f`$ for the [homomorphism](../definitions/grh_rat_to_fin.md) to $`G^{\mathrm{lat}}_f`$, and $`h_d`$ for the image in that group of the chosen representative of a class $`d`$.

Suppose $`\gamma\in\mathcal T(c,s,c')`$. By the definitions of $`\mathcal T(c,s,c')`$ and of the [term position](../definitions/grh_term_position.md), there is $`k\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(k)=s`$ and $`\iota(k)=h_c^{-1}\gamma_fh_{c'}`$. Since $`K^{\mathrm{lat}}`$ is a subgroup, $`k^{-1}\in K^{\mathrm{lat}}`$. The homomorphism $`\mathrm{red}`$ preserves inverses, so $`\mathrm{red}(k^{-1})=s^{-1}`$. The inclusion $`\iota`$ and the homomorphism $`\gamma\mapsto\gamma_f`$ also preserve inverses. Inverting the product in reverse order gives

```math
\iota(k^{-1})=\bigl(h_c^{-1}\gamma_fh_{c'}\bigr)^{-1}
=h_{c'}^{-1}(\gamma^{-1})_fh_c.
```

Thus $`k^{-1}`$ has reduction $`s^{-1}`$ and its image is the term position of $`\gamma^{-1}`$ for the classes $`c',c`$. These are the two conditions for $`k^{-1}`$ to witness $`\gamma^{-1}\in\mathcal T(c',s^{-1},c)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L69-L69)

```lean
lemma termsOver.inv : γ ∈ S.termsOver c s c' → γ⁻¹ ∈ S.termsOver c' s⁻¹ c := .imp' (·⁻¹) (by aesop)
```
