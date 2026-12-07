---
type: definition
title: "Gauge of a rational unitary element relative to two double cosets"
status: draft
depends_on: [grh_term_disc_norm, grh_minor_norm, grh_x_rows_index, grh_term_position, grh_filling_classes, grh_term_disc, grh_incl_h_fin, grh_rat_to_fin, grh_lat_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classGauge"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "366-367"
  statement_hash: "fe6ab302a192"
  proof_hash: "3d4c2a73e7a3"
uses_definitions: [grh_num_inf_places]
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape of hyperbolic rank $`\varrho`$ with finite middle index set $`\kappa`$ and distinguished index $`k_0\in\kappa`$. Fix a filling datum $`S`$ for $`(E,\mathfrak s)`$, let $`N`$ be its prime parameter, and write $`f=\#\mathrm{Inf}(E)`$ for the number of infinite places of $`E`$. Take, in order, $`j\in\{0,\ldots,\varrho+1\}`$, $`c,c'\in\mathcal C_S`$, and $`\gamma\in G_S(E)`$. Here the [class set](grh_filling_classes.md) $`\mathcal C_S`$ is the double-coset space $`\Gamma_f\backslash G_f(E,\kappa)/K_c`$ for the standard unitary form on $`\kappa`$, where $`K_c`$ is the column level of $`S`$ and $`\Gamma_f`$ is the finite adelic image of its rational unitary group. The group $`G_S(E)`$ preserves the split Hermitian form with $`\varrho`$ hyperbolic pairs and middle block $`\mathrm{diag}(I_\kappa,-N)`$.

Let $`Z_\gamma`$ be the restriction of $`J_S\gamma`$ to the rows and columns of the ordered frame $`(e_1,\ldots,e_\varrho,z)`$, where $`J_S`$ is the Gram matrix of that split form. Write $`D_\ell`$ for the determinant of the upper-left $`\ell\times\ell`$ submatrix of $`Z_\gamma`$, with $`D_0=1`$. Using CM conjugation $`a\mapsto\bar a`$, set the [term discriminant](grh_term_disc.md) and the [normalized minor norm](grh_minor_norm.md)

```math
\mathfrak d_S(\gamma)=D_{\varrho+1}\overline{D_{\varrho+1}}-N^2 D_\varrho\overline{D_\varrho},
\qquad m_j(\gamma)=\frac{\left|\mathrm{Nm}_{E/\mathbb Q}(D_j)\right|}{N^{2\max(j-\varrho,0)f}}.
```

The norm in $`m_j`$ is viewed in $`\mathbb R`$. Its denominator is $`1`$ for $`j\le\varrho`$ and $`N^{2f}`$ for $`j=\varrho+1`$.

In the finite adelic unitary group $`G^{\mathrm{lat}}_f`$ for the lattice form, put $`k=\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$, the [finite adelic position](grh_term_position.md) of $`\gamma`$ between $`c`$ and $`c'`$. The element $`h_c`$ is the image of the chosen representative of $`c`$ under the [finite adelic inclusion](grh_incl_h_fin.md) of the unitary group of $`X_0`$, and $`h_{c'}`$ is defined from $`c'`$ by the same rule. The element $`\gamma_f`$ is the [finite adelic image](grh_rat_to_fin.md) of $`\gamma`$ in the lattice basis. For $`u\in G^{\mathrm{lat}}_f`$, let $`Z_u`$ be the restriction of $`J^{\mathrm{lat}}u`$ to the same frame indices, where $`J^{\mathrm{lat}}`$ is the split Gram matrix with middle block the [lattice middle Gram matrix](grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$. Let $`L_j(u)`$ be the span over the ring $`\widehat{\mathcal O}_E`$ of integral finite adeles of the conjugate transposes of the first $`\min(j,\varrho)`$ rows of $`Z_u`$, taking all columns. Define $`i_j(u)`$ to be the [additive index](grh_x_rows_index.md) $`[L_\varrho(u):L_j(u)]`$, with value $`0`$ when this index is infinite.

The class gauge is the real number, denoted $`\mathfrak d^{*}_j(c,c',\gamma)`$,

```math
\mathfrak d^{*}_j(c,c',\gamma)=\frac{\max\!\left\{\displaystyle\prod_{v\mid\infty}\left|\Phi_v(\mathfrak d_S(\gamma))\right|,\ N^f m_j(\gamma)\right\}}{i_j(k)\,i_j(k^{-1})}.
```

The product runs over the infinite places $`v\in V_E^\infty`$, and its absolute values are complex moduli. The two natural-number indices are viewed in $`\mathbb R`$, and the gauge is $`0`$ if either index is $`0`$, by the convention that division by zero gives zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L366-L367)

```lean
/-- The gauge 𝗀* = max(∏_v|𝗀(γ)|_v, N^f·`Filling.minorNorm` j γ)/(i(k)·i(k⁻¹)), where k = h_c⁻¹γh_c'
and i = `Filling.xRowsIndex` j. -/
def classGauge := (S.termDiscNorm γ ⊔ S.N ^ numInfPlaces E * S.minorNorm j γ) /
  (S.xRowsIndex j (S.termPosition c c' γ) * S.xRowsIndex j (S.termPosition c c' γ)⁻¹)
```
