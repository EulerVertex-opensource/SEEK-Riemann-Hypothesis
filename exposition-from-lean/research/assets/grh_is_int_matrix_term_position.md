---
type: lemma
title: "Entrywise integrality of the term position"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_terms_over, grh_term_position, grh_filling_classes, grh_g_res, grh_rat_to_fin, grh_filling_g_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termsOver.isIntMatrix_termPosition"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "252-253"
  statement_hash: "87f5c6904987"
  proof_hash: "6340b5d9f6e2"
---

## Statement

Let $`E`$ be a CM number field equipped with a complex embedding inducing each infinite place, let $`\mathfrak s`$ be a shape, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$. Write $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ for the Bessel index set of $`\mathfrak s`$. Let $`\gamma\in G_S(E)`$, the unitary group in the rational basis, let $`c,c'\in \mathcal C_S`$ be [double-coset classes](../definitions/grh_filling_classes.md) for the column level, and let $`r\in \mathsf G_S`$, the [residue group](../definitions/grh_g_res.md) $`\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w)`$, where $`\mathcal P_i`$ is the set of chosen places of $`S`$ over the $`i`$-th level prime and $`k_w`$ is the residue field at $`w`$. If $`\gamma\in \mathcal T(c,r,c')`$, the set of [terms over](../definitions/grh_terms_over.md) $`(c,r,c')`$, then every entry of the finite adelic matrix

```math
\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}
```

lies in $`\widehat{\mathcal O}_E`$, the subring of finite adeles integral at every finite place. Here $`\mathrm{pos}_S`$ is the [term position](../definitions/grh_term_position.md), $`h_c`$ is the image of the chosen representative of $`c`$, and $`\gamma\mapsto\gamma_f`$ writes the [finite adelic image](../definitions/grh_rat_to_fin.md) in the lattice basis. The membership hypothesis means that some $`k`$ in the lattice stabilizer $`K^{\mathrm{lat}}`$ has reduction $`r`$ and has image in $`G^{\mathrm{lat}}_f`$ equal to this term position.

## Proof

By the definition of $`\mathcal T(c,r,c')`$, choose $`k\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(k)=r`$ whose image in the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f`$ equals $`\mathrm{pos}_S(c,c',\gamma)`$. By the definition of $`K^{\mathrm{lat}}`$, the image of $`k`$ in $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb A_{E,f})`$ belongs to the integral general linear group $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$. Therefore every entry of the underlying matrix of $`k`$ belongs to $`\widehat{\mathcal O}_E`$. The equality in $`G^{\mathrm{lat}}_f`$ gives equality of the underlying matrices, so each entry of the term position belongs to $`\widehat{\mathcal O}_E`$ as well.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L252-L253)

```lean
lemma termsOver.isIntMatrix_termPosition : γ ∈ S.termsOver c r c' →
  IsIntMatrix (Ô E) (S.termPosition c c' γ).1.1 | ⟨k, _, e⟩ => e ▸ k.2.isIntMatrix
```
