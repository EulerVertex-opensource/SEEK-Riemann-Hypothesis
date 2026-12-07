---
type: lemma
title: "Equal Bessel frame images force equal target classes"
status: draft
source:
  kind: note
depends_on: [grh_eq_and_mem_class_unip_of_bessel_s, grh_mem_bessel_s_iff_frame_image, grh_terms_over_mul, grh_terms_over_inv, grh_frame_image_inv_mul_eq_iff]
uses_definitions: [grh_filling_is_admissible, grh_terms_over, grh_frame_image, grh_class_unip0, grh_filling_2, grh_rat_to_fin, grh_filling_classes, grh_g_res, grh_bessel_index, grh_bessel_u, grh_fi_level, grh_class_unip, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termsOver.eq_and_mem_classUnip₀"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "309-313"
  statement_hash: "d6bf88917c42"
  proof_hash: "6215b4c1adbf"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$. Write $`G_S(E)`$ for the unitary group of the rational form of $`S`$. Its Gram matrix has $`\varrho`$ hyperbolic pairs and middle block $`\mathrm{diag}(I_{\kappa},-N)`$, where $`N`$ is the prime of $`S`$. For $`g\in G_S(E)`$, write $`g[\ast,f]`$ for the [frame image](../definitions/grh_frame_image.md) of $`g`$, the matrix whose columns are the images under $`g`$ of the ordered frame $`(e_1,\ldots,e_{\varrho},z)`$.

For classes $`a,b\in \mathcal C_S`$ and a residue element $`t\in \mathsf G_S`$, the set $`\mathcal T(a,t,b)`$ of [terms over](../definitions/grh_terms_over.md) $`(a,t,b)`$ consists of the $`g\in G_S(E)`$ for which $`h_a^{-1}g_fh_b`$ lies in the lattice stabilizer $`K^{\mathrm{lat}}`$ and has reduction $`t`$. Here $`h_a`$ is the finite adelic image of the chosen representative of $`a`$, and $`g\mapsto g_f`$ is the [rational-to-finite-adelic homomorphism](../definitions/grh_rat_to_fin.md) in the lattice basis. The [classes](../definitions/grh_filling_classes.md) are the double cosets of the finite adelic unitary group of the standard form on $`\kappa`$ by the rational subgroup on the left and the column level on the right. The [residue group](../definitions/grh_g_res.md) $`\mathsf G_S`$ is the product, for $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$, the set of chosen places over the $`i`$-th level prime, of the general linear groups indexed by the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ over the residue fields at $`w`$. Write $`K(g)`$ for the principal congruence subgroup, the kernel of reduction viewed inside the finite adelic unitary group. The subgroup $`\mathsf U^0_c(g)`$ for $`c=a`$ consists of the elements $`u`$ of the [block upper unitriangular Bessel subgroup](../definitions/grh_bessel_u.md) $`\mathsf U(E)`$ for which $`h_a^{-1}u_fh_a\in K(g)`$ and which fix every frame vector. The blocks are those of the [level function](../definitions/grh_fi_level.md) $`\mathrm{lev}`$.

Let $`\gamma,u\in G_S(E)`$, let $`c,c'\in \mathcal C_S`$, and let $`r\in \mathsf G_S`$. Suppose $`\gamma\in \mathcal T(c,r,c')`$, and assume that $`S`$ [is admissible](../definitions/grh_filling_is_admissible.md). For every $`d\in \mathcal C_S`$, if $`u\in \mathcal T(c,r,d)`$ and $`\gamma[\ast,f]=u[\ast,f]`$, then

```math
c'=d\qquad\text{and}\qquad \gamma^{-1}u\in \mathsf U^0_{c'}(g).
```

## Proof

Put $`v=\gamma^{-1}u`$. The hypothesis on frame images says that $`\gamma w=uw`$ for every vector $`w`$ of the ordered frame. Multiplying by $`\gamma^{-1}`$ gives $`vw=w`$ for every such $`w`$. This is the implication from [the comparison of frame images with stabilization by the relative element](grh_frame_image_inv_mul_eq_iff.md) used here. Thus $`v[\ast,f]=1[\ast,f]`$. In particular, for every row index $`i`$ and every frame index $`j\in\{0,\ldots,\varrho\}`$ with $`j\leq\mathrm{lev}(i)`$, the $`(i,j)`$ entries of these frame-image matrices agree. By [the frame criterion for membership in the Bessel subgroup](grh_mem_bessel_s_iff_frame_image.md), $`v`$ belongs to the Bessel subgroup $`\mathsf S`$.

By [inversion of terms](grh_terms_over_inv.md), $`\gamma^{-1}`$ belongs to $`\mathcal T(c',r^{-1},c)`$. Multiplying this term by $`u`$ using [multiplication of terms](grh_terms_over_mul.md) gives $`v\in \mathcal T(c',1,d)`$, since the intermediate class is $`c`$ and $`r^{-1}r=1`$. By the definition of this term set, $`h_{c'}^{-1}v_fh_d`$ lies in $`K^{\mathrm{lat}}`$ and reduces to the identity. It therefore belongs to $`K(g)`$. Admissibility and [the result that a principal-level Bessel term forces equality of the classes](grh_eq_and_mem_class_unip_of_bessel_s.md), applied with source class $`c'`$ and target class $`d`$, now give $`c'=d`$ and $`v\in \mathsf U_{c'}(g)`$, the [class unipotent group](../definitions/grh_class_unip.md).

By definition, $`\mathsf U_{c'}(g)`$ is contained in $`\mathsf U(E)`$. Moreover, if a column index $`j`$ is in the range of the [Bessel frame](../definitions/grh_bessel_frame.md) $`f_{\mathfrak s}`$, there is a frame index $`a`$ with $`j=f_{\mathfrak s}(a)`$. At every row $`i`$, equality of the frame-image entries at $`(i,a)`$ gives $`v_{ij}=\delta_{ij}`$. These column identities, together with $`v\in\mathsf U(E)`$, are exactly the defining conditions for $`v\in\mathsf U^0`$, the frame-fixing Bessel unipotent subgroup. Hence $`v`$ is in the intersection $`\mathsf U_{c'}(g)\cap\mathsf U^0=\mathsf U^0_{c'}(g)`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L309-L313)

```lean
lemma termsOver.eq_and_mem_classUnip₀ [S.IsAdmissible]
    {d} (h : u ∈ S.termsOver c r d) (e : frameImage γ =
  frameImage u.1.1) : c' = d ∧ γ⁻¹ * u ∈ S.classUnip₀ c' := eq_and_mem_classUnip_of_besselS (by
  simp [mem_besselS_iff_frameImage, ↓frameImage_inv_mul_eq_iff.2 e]) (by simpa using! mul (inv k) h)
    |>.imp_right fun b ↦ ⟨b, b.1, fun i _ ⟨a, h⟩ ↦ h ▸ congrFun₂ (frameImage_inv_mul_eq_iff.2 e) ..⟩
```
