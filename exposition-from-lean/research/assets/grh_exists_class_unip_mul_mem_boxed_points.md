---
type: lemma
title: "A class-unipotent translate satisfying the box bounds at every infinite place"
status: draft
source:
  kind: note
depends_on: [grh_tsum_class_cutoff_eq_one, grh_is_box_partition_epsilon, grh_bessel_size_bessel_s_mul, grh_mem_unitri_group_of_mem_bessel_u]
uses_definitions: [grh_in_cut, grh_class_unip, grh_rat_to_inf, grh_boxed_points, grh_class_cutoff, grh_filling_is_admissible, grh_rat_to_fin, grh_bessel_size, grh_is_box_partition, grh_class_unip0, grh_frame_box, grh_box_size, grh_frame_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_classUnip_mul_mem_boxedPoints"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "558-561"
  statement_hash: "a239a907f336"
  proof_hash: "eee0ec0c8fbe"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) filling of shape $`\mathfrak s`$ over $`E`$, let $`b`$ be its scale, and put $`n=\varrho+1`$.

Fix a double coset $`c\in \mathcal C_S`$ for the standard unitary group on $`X_0`$, with the image of its rational points on the left and the column level of $`S`$ on the right. Write $`\mathsf U_c(g)`$ for the [class unipotent group](../definitions/grh_class_unip.md). This is the subgroup of the rational Bessel unipotent group consisting of the elements $`u`$ with $`h_c^{-1}u_fh_c\in K(g)`$, where $`u_f`$ is the [finite adelic image](../definitions/grh_rat_to_fin.md) of $`u`$, $`K(g)`$ is the principal congruence subgroup of $`S`$, and $`h_c`$ is the image of the chosen representative of $`c`$ in the finite adelic unitary group of the whole space. Write $`u_\infty`$ for the tuple of [rescaled archimedean images](../definitions/grh_rat_to_inf.md) of $`u`$.

Let $`G_1`$ be the complex unitary group for the form with $`\varrho`$ hyperbolic pairs, identity Gram matrix on $`X_0`$, and Gram entry $`-1`$ on $`z`$. Write $`(f_a)_{0\le a< n}=(e_1,\ldots,e_\varrho,z)`$ for the Bessel frame, and let $`\mathsf S`$ be the Bessel subgroup of $`G_1`$ consisting of elements unitriangular on that frame. For $`x\in G_1`$, the [Bessel size](../definitions/grh_bessel_size.md) is $`\lVert x\rVert_{\mathsf S}=\inf_{s\in \mathsf S}(\lVert sx\rVert_{\mathrm{op}}+1)`$, using the operator norm for the standard Euclidean norm in the given basis.

For every tuple $`y=(y_v)_{v\in\mathrm{Inf}(E)}`$ in $`\prod_{v\in\mathrm{Inf}(E)}G_1`$ with $`\lVert y_v\rVert_{\mathsf S}\le b^{6n+2}`$ at every infinite place $`v`$, there exists a single $`u\in \mathsf U_c(g)`$ such that, for every infinite place $`v`$,
```math
\lVert u_{\infty,v}y_v\rVert_{\mathsf S}\le b^{6n+2}
\qquad\text{and}\qquad
\bigl\|(u_{\infty,v}y_v)^{-1}f_a\bigr\|_2\le b^{2n^2}
\quad\text{for every }a\in\{0,\ldots,n-1\}.
```

## Proof

Let $`\omega_c`$ be the box-partition function selected in the definition of the [class cutoff](../definitions/grh_class_cutoff.md) $`\beta_c`$. By [the selection of a box-partition weight by Hilbert's epsilon](grh_is_box_partition_epsilon.md), this particular function is a [box partition](../definitions/grh_is_box_partition.md) for $`c`$. Write $`\beta_c=\chi_c\,\omega_c`$, where $`\chi_c`$ is the other factor in the class cutoff, the chosen cutoff for the [frame-fixing subgroup](../definitions/grh_class_unip0.md) $`\mathsf U^0_c(g)`$. By [the summation of the class cutoff to one over the rational unipotent subgroup](grh_tsum_class_cutoff_eq_one.md),
```math
\sum_{u\in \mathsf U_c(g)}\chi_c(u_\infty y)\,\omega_c(u_\infty y)=1,
```
where the products and the sum take values in $`[0,\infty]`$ and tuple multiplication is pointwise. Some summand is nonzero, since the sum of an identically zero family is zero. Choose such a $`u`$ and put $`x=u_\infty y`$. Since zero is absorbing for multiplication in $`[0,\infty]`$, the nonzero summand gives $`\omega_c(x)\ne0`$.

Fix an infinite place $`v`$. By the definition of $`\mathsf U_c(g)`$, the rational matrix $`u`$ belongs to the Bessel unipotent subgroup. Its defining block-unitriangular entry equalities pass to $`u_{\infty,v}`$. [The containment of the Bessel unipotent subgroup in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$, applied with $`l=n`$, then puts $`u_{\infty,v}`$ in the frame-unitriangular group $`\mathsf S`$. By [the left invariance of Bessel size under the Bessel subgroup](grh_bessel_size_bessel_s_mul.md),
```math
\lVert x_v\rVert_{\mathsf S}=\lVert y_v\rVert_{\mathsf S}\le b^{6n+2}.
```
Thus $`x_v`$ [lies in the cut](../definitions/grh_in_cut.md) for $`b`$. The frame-box clause of the box-partition property of $`\omega_c`$ applies to $`x`$ and $`v`$ because $`\omega_c(x)\ne0`$ and $`x_v`$ lies in the cut. It gives $`x_v\in\mathrm{Box}(b^{2n^2})`$, the [frame box](../definitions/grh_frame_box.md) of the [box size](../definitions/grh_box_size.md) $`b^{2n^2}`$. By the definitions of the frame box and of the [inverse-translated frame vectors](../definitions/grh_frame_vector.md) $`x_v^{-1}f_a`$, this means $`\lVert x_v^{-1}f_a\rVert_2\le b^{2n^2}`$ for every $`a\in\{0,\ldots,n-1\}`$. The place $`v`$ was arbitrary, so the same $`u`$ gives both bounds at every infinite place.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L558-L561)

```lean
lemma exists_classUnip_mul_mem_boxedPoints {y} (h : ∀ v, InCut (y v) S.b) : ∃ u ∈ S.classUnip c,
  S.ratToInf u * y ∈ S.boxedPoints := (ENNReal.summable.tsum_ne_zero_iff.1 (tsum_classCutoff_eq_one
  c y ▸ one_ne_zero)).imp' (↑) fun u _ ↦ by simp_all [classCutoff, ↓(isBoxPartition_epsilon c).2,
  besselSize_besselS_mul (mem_unitriGroup_of_mem_besselU (u.2.1.ratToInf_mem_unitriangularOn _))]
```
