---
type: definition
title: "Labelled near term of a given level"
status: draft
depends_on: [grh_reduced_image, grh_filling_classes, grh_filling_g_2, grh_is_near_rep, grh_filling_has_level, grh_terms_over, grh_g_res, grh_class_unip0, grh_class_unip, grh_boxed_points, grh_rat_to_inf, grh_has_common_flag_vector, grh_rat_to_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.IsLabelledTerm"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "393-395"
  statement_hash: "0f0fcd75ea02"
  proof_hash: "0855583142eb"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$ of $`E`$, with a chosen complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing $`w`$. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, a finite index set $`\kappa`$ for the summand $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Fix a filling datum $`S`$ of shape $`\mathfrak s`$ over $`E`$, with prime parameter $`N`$. Write $`\mathcal C_S`$ for the [class set](grh_filling_classes.md), the double coset space of the finite adelic unitary group of the standard form on $`X_0`$, with the rational unitary group on the left and the column level $`K_c`$ of $`S`$ on the right. Write $`G_S(E)`$ for the [rational unitary group](grh_filling_g_2.md) of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$.

Let $`\mathsf G_S`$ be the [finite residue group](grh_g_res.md), the product over $`i\in\{0,1\}`$ and $`w\in\mathcal P_i`$ of the general linear groups over the residue fields at $`w`$, indexed by the full Bessel index set; here $`\mathcal P_i`$ is the set of chosen places of $`S`$ over the $`i`$-th level prime. Let $`K^{\mathrm{lat}}`$ be the lattice stabilizer, the subgroup of the finite adelic unitary group consisting of integral invertible matrices in the lattice basis, and let $`\mathrm{red}\colon K^{\mathrm{lat}}\to\mathsf G_S`$ be reduction at the chosen places. Put $`\overline{\mathsf S}=\mathrm{red}(K^{\mathrm{lat}}\cap \mathsf S)`$, the [reduced image](grh_reduced_image.md), where $`\mathsf S`$ is the finite adelic Bessel subgroup of elements acting unitriangularly on the frame $`(e_1,\ldots,e_\varrho,z)`$. Write $`\Psi\colon\mathsf G_S\to(\mathsf G_S/\overline{\mathsf S})\times\overline{\mathsf S}`$ for the fixed bijection given by a chosen representative of each left coset, where $`\mathsf G_S/\overline{\mathsf S}`$ is the coset set.

For $`j\in\{0,\ldots,\varrho+1\}`$, $`c\in\mathcal C_S`$, $`t\in\overline{\mathsf S}`$, and $`p=(c',\gamma)\in\mathcal C_S\times G_S(E)`$, we say that $`p`$ is a labelled term of level $`j`$ over $`c`$ with label $`t`$ exactly when all three conditions hold.

1. The element $`\gamma`$ is a [near representative](grh_is_near_rep.md) for $`(c,c')`$: it is near and is the chosen representative of the double coset $`\mathsf U_c^0\gamma\mathsf U_{c'}^0`$, where $`\mathsf U_d^0`$ is the [subgroup](grh_class_unip0.md) of the [class unipotent group](grh_class_unip.md) fixing every frame vector. Nearness means that there is a point $`y\in G_\infty^{\mathrm{box}}`$ of the [boxed archimedean points](grh_boxed_points.md) such that $`\gamma_\infty^{-1}y\in G_\infty^{\mathrm{box}}`$, where $`\gamma_\infty`$ is the [rescaled archimedean image](grh_rat_to_inf.md) of $`\gamma`$.
2. The element $`\gamma`$ [has level](grh_filling_has_level.md) $`j`$. This means that there exists $`u\in E`$ with $`u\overline u=1`$ such that $`\gamma`$ [has a common flag vector](grh_has_common_flag_vector.md) at $`a`$ with coefficients $`(u,1)`$ for every frame index $`a\ge j`$, that the leading principal minor $`D_j`$ of $`Z(\gamma)=(h(f_a,\gamma f_b))_{a,b}`$ is nonzero, and that $`\varrho< j`$ if and only if $`D_{\varrho+1}\overline{D_{\varrho+1}}-N^2D_\varrho\overline{D_\varrho}\ne0`$. Here $`f_0,\ldots,f_\varrho`$ are the frame vectors in order, $`h`$ is the hermitian form, $`D_j`$ is the determinant of the upper-left $`j\times j`$ submatrix, $`D_0=1`$ by the empty determinant convention, and $`N`$ is viewed in $`E`$.
3. There exists $`s\in\mathsf G_S`$ such that $`\gamma\in\mathcal T(c,s,c')`$, the set of [terms over](grh_terms_over.md) $`(c,s,c')`$, and the second coordinate of $`\Psi(s)`$ equals $`t`$. This membership means that $`\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$ belongs to $`K^{\mathrm{lat}}`$ and reduces to $`s`$, where $`\gamma_f`$ is the [finite adelic image](grh_rat_to_fin.md) of $`\gamma`$ and $`h_d`$ is the image of the chosen representative of $`d`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L393-L395)

```lean
/-- For p = (c', γ): `Filling.IsNearRep` holds, γ has level j, and γ lies over (c, s, c') for some s
with S̄-component t in a fixed decomposition 𝖦 ≃ 𝖦/S̄ × S̄. -/
def IsLabelledTerm (t : S.reducedImage besselS) (p : S.Classes × S.G E) :=
  (S.IsNearRep c p.1 p.2 ∧ S.HasLevel j p.2) ∧ ∃ s, p.2 ∈ S.termsOver c
  s p.1 ∧ (Subgroup.groupEquivQuotientProdSubgroup s).2 = t
```
