---
type: lemma
title: "Finiteness of rescaled unipotent submatrices in compact sets"
status: draft
source:
  kind: note
depends_on: [grh_exists_has_fund_domain_to_adele, grh_coe_rat_to_fin, grh_rat_to_inf_apply, grh_basis_scale_ne_zero]
uses_definitions: [grh_class_unip, grh_rat_to_inf, grh_basis_scale, grh_lat_basis, grh_filling_h, grh_filling_2, grh_filling_classes, grh_bessel_index, grh_rat_to_fin, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.finite_classUnip_inter_compact"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "332-339"
  statement_hash: "4b371837285a"
  proof_hash: "33615c1a876b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape, $`S`$ a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$, and $`c\in\mathcal C_S`$ a column-level [double coset](../definitions/grh_filling_classes.md). Write $`I_{\mathrm{Bessel}}`$ for the [Bessel index set](../definitions/grh_bessel_index.md), the basis index set of the whole Hermitian space, and $`V_E^\infty`$ for the infinite places of $`E`$. Let $`\mathsf U_c(g)`$ be the [class unipotent group](../definitions/grh_class_unip.md): the subgroup of rational points of the block upper unitriangular subgroup of $`G_S(E)`$ whose finite-adelic images in the lattice basis, conjugated by $`h_c^{-1}`$ on the left and $`h_c`$ on the right, lie in the principal congruence subgroup $`K(g)`$, where $`h_c`$ is the [image of the chosen representative](../definitions/grh_filling_h.md) of $`c`$. For $`u\in\mathsf U_c(g)`$, let $`R_v(u)`$ be the underlying matrix of the $`v`$-component $`(u_\infty)_v`$ of the [rescaled image](../definitions/grh_rat_to_inf.md) $`u_\infty`$.

For every finite set $`m`$, every map $`f:m\to I_{\mathrm{Bessel}}`$, and every compact subset $`C`$ of $`\prod_{v\in V_E^\infty}\mathrm{Mat}_{m\times m}(\mathbb C)`$ with its product topology, the set
```math
C\cap\left\{\bigl((R_v(u)_{f(i),f(j)})_{i,j\in m}\bigr)_{v\in V_E^\infty}:u\in \mathsf U_c(g)\right\}
```
is finite. The map $`f`$ may repeat indices, and $`m`$ may be empty.

## Proof

Write $`\lambda_v(a)`$ for the [normalized basis scale](../definitions/grh_basis_scale.md) at $`a\in I_{\mathrm{Bessel}}`$. By the [nonvanishing of the normalized basis scales](grh_basis_scale_ne_zero.md), every $`\lambda_v(a)`$ is nonzero. By the [entry formula for the rational-to-archimedean map](grh_rat_to_inf_apply.md), for $`a,b\in I_{\mathrm{Bessel}}`$ the rescaled entry is
```math
R_v(u)_{a,b}=\Phi_v(u_{a,b})\frac{\lambda_v(b)}{\lambda_v(a)},
```
where $`u_{a,b}\in E`$ is the entry in the rational standard basis.

Let $`L=B^{\mathrm{lat}}`$ be the [lattice basis matrix](../definitions/grh_lat_basis.md) and write $`h_c`$ also for its underlying invertible matrix in the lattice basis over $`\mathbb A_{E,f}`$. For a rational matrix $`u`$, write $`u^{\mathrm{diag}}`$ for the matrix obtained by applying the diagonal map $`E\to\mathbb A_{E,f}`$ entrywise. The [finite adelic image in lattice coordinates](../definitions/grh_rat_to_fin.md) takes the finite component and changes from the standard basis to the basis with column matrix $`L`$, so by the [finite adelic realization in the lattice basis](grh_coe_rat_to_fin.md) its underlying matrix is $`u_f=L^{-1}u^{\mathrm{diag}}L`$. For $`u\in\mathsf U_c(g)`$, the matrix
```math
k=h_c^{-1}L^{-1}u^{\mathrm{diag}}Lh_c
```
belongs to $`\mathrm{GL}_I(\widehat{\mathcal O}_E)`$. Indeed, the definition of $`\mathsf U_c(g)`$ places this conjugate in $`K(g)`$, which is the image of the reduction kernel inside the lattice stabilizer $`K^{\mathrm{lat}}`$. By the definition of $`K^{\mathrm{lat}}`$, the matrix and its inverse have entries in the ring $`\widehat{\mathcal O}_E`$ of integral finite adeles. With $`A=Lh_c`$, the displayed identity gives $`u^{\mathrm{diag}}=AkA^{-1}`$.

Fix $`i,j\in m`$ and put $`a=f(i)`$ and $`b=f(j)`$. Consider the map from $`C\times\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$ into $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ given by
```math
(X,k)\longmapsto
\left(\left(X_v(i,j)\frac{\lambda_v(a)}{\lambda_v(b)}\right)_{v\in V_E^\infty},\ (AkA^{-1})_{a,b}\right).
```
The infinite component is continuous because every output coordinate is a coordinate projection followed by multiplication by a fixed scalar. The finite component is continuous because the matrix entries of $`k`$ vary continuously and the indicated entry of $`AkA^{-1}`$ is a finite sum of those entries multiplied by fixed finite-adelic coefficients. By the compactness of the everywhere-integral finite adeles and the compactness of the general linear group over a compact subring, the integral general linear group is compact. Its product with $`C`$ is compact, so the image $`B_{ij}`$ of this map is compact.

Let $`P_{ij}=\{x\in E:\iota(x)\in B_{ij}\}`$, where $`\iota\colon E\to\mathbb A_E`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md). The map $`\iota`$ is an injective unital ring homomorphism from a field to a nonzero ring. Since $`E`$ is totally complex and the chosen embeddings induce its infinite places, take a [volume-one fundamental domain](grh_exists_has_fund_domain_to_adele.md) for $`E`$ in its adeles, denoted by $`D`$. The adelic product measure is additive Haar measure, so Steinhaus's theorem applied to the measurable set $`D`$ of positive measure gives a neighborhood of zero contained in $`D-D`$. If $`\iota(t)=x-y`$ with $`x,y\in D`$, then both $`t`$ and $`0`$ translate $`y`$ into $`D`$. Uniqueness in the fundamental-domain property gives $`t=0`$. Thus zero is isolated in the diagonal subgroup, which is therefore discrete. Choose an open neighborhood $`V`$ of zero with $`V-V\subseteq D-D`$. Each translate of $`V`$ contains at most one diagonal point, since the difference of any two such points lies in $`(D-D)\cap\iota(E)=\{0\}`$. Finitely many translates cover the compact set $`B_{ij}`$, so injectivity of $`\iota`$ gives finiteness of $`P_{ij}`$.

Take any $`X`$ in the asserted intersection and choose $`u\in\mathsf U_c(g)`$ giving $`X`$. For the corresponding integral matrix $`k`$ above, the image of $`(X,k)`$ in the construction of $`B_{ij}`$ is $`\iota(u_{a,b})`$. At each infinite place the factors $`\lambda_v(b)/\lambda_v(a)`$ and $`\lambda_v(a)/\lambda_v(b)`$ cancel. The finite component is the $`(a,b)`$ entry of $`u^{\mathrm{diag}}`$. Thus $`u_{a,b}\in P_{ij}`$. Consequently, for every $`v,i,j`$, the entry $`X_v(i,j)`$ lies in the finite set
```math
\left\{\Phi_v(x)\frac{\lambda_v(f(j))}{\lambda_v(f(i))}:x\in P_{ij}\right\}.
```
There are finitely many infinite places and finitely many pairs $`(i,j)`$. A tuple of matrices is determined by these coordinates, so the coordinate map embeds the intersection into the finite product of the displayed finite sets. If $`m`$ is empty this product is a singleton, and the same conclusion holds.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L332-L339)

```lean
/-- For a finite family f of basis indices and a compact set C, only finitely many points of C
have the form (submatrix on rows and columns f of the rescaled u at v)_v with u ∈ 𝖴_c(g). -/
lemma finite_classUnip_inter_compact {m} [Finite m] (f : m → _) {C} (hC : IsCompact C) : (C ∩ range
  fun (u : S.classUnip c) v ↦ (S.ratToInf u v).1.1.submatrix f f).Finite := .subset (.pi' fun v ↦
  .pi' fun i ↦ .pi' fun j ↦ (isCovolOneLattice_ratAdeles.finite_preimage ((hC.prod (isCompact_intGL
  isCompact_Ô)).image_auto fun p ↦ ((p.1 · i j) * (S.basisScale · (f i)) / (S.basisScale · (f j)),
  (S.latBasis * (S.h c).1 * p.2 / (S.latBasis * (S.h c).1) :) (f i) (f j)))).image (Φ v · * _))
  (by rintro _ ⟨h, ⟨u, _, k, _⟩, ⟨⟩⟩ v i j
      exact ⟨_, ⟨(_, _), ⟨h, k.2⟩, by aesop (add simp [coe_ratToFin, mul_assoc])⟩,
        (ratToInf_apply ..).symm⟩)
```
