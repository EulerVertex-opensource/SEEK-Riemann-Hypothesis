---
type: lemma
title: "Labelled terms are determined by their translated frame images"
status: draft
source:
  kind: note
depends_on: [grh_terms_over_mul, grh_frame_image_term_position, grh_frame_image_inv_mul_eq_iff, grh_mem_bessel_s_iff_frame_image, grh_eq_and_mem_class_unip0]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_is_admissible, grh_filling_classes, grh_filling_g_2, grh_class_unip0, grh_reduced_image, grh_is_labelled_term, grh_frame_image]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.IsLabelledTerm.eq_of_frameImage_eq"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "70-81"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`S`$ a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$ that is [admissible](../definitions/grh_filling_is_admissible.md). Let $`j\in\{0,\dots,\varrho+1\}`$, $`c`$ in the [class set](../definitions/grh_filling_classes.md) $`\mathcal C_S`$, $`t`$ in the [reduced image](../definitions/grh_reduced_image.md) $`\overline{\mathsf S}`$, and let $`u,u'`$ lie in the [frame-fixing subgroup](../definitions/grh_class_unip0.md) $`\mathsf U^0_c(g)`$ of $`G_S(E)`$, the [unitary group of the filling form](../definitions/grh_filling_g_2.md). Let $`p=(c_1,\gamma)`$ and $`p'=(c_1',\gamma')`$ in $`\mathcal C_S\times G_S(E)`$ be [labelled terms](../definitions/grh_is_labelled_term.md) of level $`j`$ over $`c`$ with label $`t`$. If the [frame images](../definitions/grh_frame_image.md) agree,

```math
(u\gamma)[\ast,f]=(u'\gamma')[\ast,f],
```

then $`p=p'`$.

## Proof

By the definition of a [labelled term](../definitions/grh_is_labelled_term.md) there are $`s,r\in\mathsf G_S`$ with $`\gamma\in\mathcal T(c,s,c_1)`$, $`\gamma'\in\mathcal T(c,r,c_1')`$ and with $`t`$ the second coordinate of both $`\Psi(s)`$ and $`\Psi(r)`$. An element of $`\mathsf U^0_c(g)`$ lies in $`\mathcal T(c,1,c)`$, so [products of terms](grh_terms_over_mul.md) give $`u\gamma\in\mathcal T(c,s,c_1)`$ and $`u'\gamma'\in\mathcal T(c,r,c_1')`$: there are $`k,k'\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(k)=s`$, $`\mathrm{red}(k')=r`$, $`k=\mathrm{pos}_S(c,c_1,u\gamma)`$ and $`k'=\mathrm{pos}_S(c,c_1',u'\gamma')`$.

By the [frame image of a term position](grh_frame_image_term_position.md), $`k[\ast,f]`$ and $`k'[\ast,f]`$ are $`C_c`$ times the images of $`(u\gamma)[\ast,f]`$ and $`(u'\gamma')[\ast,f]`$, which agree by hypothesis. Hence $`(k'^{-1}k)[\ast,f]=1[\ast,f]`$ by the [frame image criterion](grh_frame_image_inv_mul_eq_iff.md) for $`s^{-1}s'`$, so $`k'^{-1}k`$ lies in the Bessel subgroup by the [frame description of the Bessel subgroup](grh_mem_bessel_s_iff_frame_image.md). Thus $`r^{-1}s=\mathrm{red}(k'^{-1}k)\in\overline{\mathsf S}`$, and $`s`$ and $`r`$ lie in the same left coset of $`\overline{\mathsf S}`$. Since $`\Psi(s)`$ and $`\Psi(r)`$ also have the same second coordinate $`t`$ and $`\Psi`$ is a bijection, $`s=r`$.

Now $`u\gamma\in\mathcal T(c,s,c_1)`$ and $`u'\gamma'\in\mathcal T(c,s,c_1')`$ have the same frame image, so [equal frame images of terms](grh_eq_and_mem_class_unip0.md) give $`c_1=c_1'`$ and $`x=(u\gamma)^{-1}u'\gamma'\in\mathsf U^0_{c_1}(g)`$. Then $`\gamma'=u'^{-1}u\,\gamma\,x`$ with $`u'^{-1}u\in\mathsf U^0_c(g)`$, so $`\gamma`$ and $`\gamma'`$ lie in the same double coset $`\mathsf U^0_c\gamma\mathsf U^0_{c_1}`$. Both are its chosen representative, being near representatives for $`(c,c_1)`$, so $`\gamma=\gamma'`$ and $`p=p'`$.

## Formalization

```lean
lemma IsLabelledTerm.eq_of_frameImage_eq [S.IsAdmissible]
    {j t p p' u u'} (hu : u ∈ S.classUnip₀ c) (hu' :
  u' ∈ S.classUnip₀ c) : S.IsLabelledTerm j c t p → S.IsLabelledTerm j c t p' →
  frameImage (u * p.2).1.1 = frameImage (u' * p'.2).1.1 → p = p' :=
```
