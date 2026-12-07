---
type: lemma
title: "Bessel subgroup membership under change to the lattice basis"
status: draft
source:
  kind: note
depends_on: [grh_gram_bessel_lattice_basis]
uses_definitions: [grh_to_lat_basis, grh_lat_basis, grh_bessel_u, grh_bessel_lattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.toLatBasis_mem_besselU"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "39-41"
  statement_hash: "f266269d80f4"
  proof_hash: "c10cd2a5fb28"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, at each infinite place, of a complex embedding inducing that place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling of shape $`\mathfrak{s}`$ over $`E`$, and put $`A=\mathbb A_{E,f}`$, the ring of finite adeles of $`E`$. Write $`G_S(A)`$ and $`G^{\mathrm{lat}}_f`$ for the unitary groups in the standard and lattice bases, respectively. In each group, let $`\mathsf U_{\mathrm{std}}`$ or $`\mathsf U_{\mathrm{lat}}`$ denote its [Bessel subgroup](../definitions/grh_bessel_u.md), consisting of the matrices that are block upper triangular with identity diagonal blocks for the levels $`\mathrm{lev}`$. These levels are $`i`$ on the first copy of $`\{0,\dots,\varrho-1\}`$, $`\varrho`$ on the middle index set $`\kappa\sqcup\{z\}`$, and $`2\varrho-i`$ on the last copy of $`\{0,\dots,\varrho-1\}`$. Then every $`x\in G_S(A)`$ satisfies

```math
(B^{\mathrm{lat}})^{-1}xB^{\mathrm{lat}}\in \mathsf U_{\mathrm{lat}}\quad\Longleftrightarrow\quad x\in \mathsf U_{\mathrm{std}},
```

where $`x\mapsto(B^{\mathrm{lat}})^{-1}xB^{\mathrm{lat}}`$ is the [change to the lattice basis](../definitions/grh_to_lat_basis.md) $`G_S(A)\to G^{\mathrm{lat}}_f`$.

## Proof

Let $`D=B^{\mathrm{lat}}`$ be the [lattice basis matrix](../definitions/grh_lat_basis.md) and let $`J_{\mathrm{std}}`$ and $`J_{\mathrm{lat}}`$ be the full Gram matrices of the two unitary groups. The [Gram matrix identity in the Bessel lattice basis](grh_gram_bessel_lattice_basis.md), applied to the adelic unit $`p=\bar\pi`$ using the filling relation $`p\overline p=N`$ in $`A`$, gives $`D^*J_{\mathrm{std}}D=J_{\mathrm{lat}}`$, where $`D^*`$ is the conjugate transpose. Thus the change to the lattice basis is the inverse of the conjugation isomorphism for this Gram identity, and the underlying matrix of the image $`y`$ of $`x`$ is $`D^{-1}xD`$, where we also write $`x`$ for its underlying matrix.

The defining block formula for the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md) gives $`D=\mathrm{diag}(I,X,I)`$ for the decomposition into the first, middle, and last summands. Since $`D`$ is invertible, the middle block of $`D^{-1}`$ is a two-sided inverse of $`X`$, as follows by taking the middle diagonal block in $`DD^{-1}=D^{-1}D=I`$. Hence $`D^{-1}=\mathrm{diag}(I,X^{-1},I)`$. Every index in the middle summand has the same level, and the outside blocks are identities. Both $`D`$ and $`D^{-1}`$ therefore have zero entries between distinct levels and are block upper triangular for the level function.

Let $`H`$ be the group of block unitriangular matrices for the level function $`\mathrm{lev}`$ in the ambient general linear group over $`A`$. By the definition of the Bessel subgroup, membership in either Bessel subgroup is equivalent to membership of the underlying matrix in $`H`$. Write $`D_a`$ for the diagonal block of $`D`$ at level $`a`$. Since $`D`$ and $`D^{-1}`$ are block diagonal by level, block multiplication gives $`y_{ab}=D_a^{-1}x_{ab}D_b`$. If $`x\in\mathsf U_{\mathrm{std}}`$, then for $`a>b`$ we have $`x_{ab}=0`$, so $`y_{ab}=0`$. For $`a=b`$ we have $`x_{aa}=I`$, so $`y_{aa}=D_a^{-1}D_a=I`$. Thus $`y\in\mathsf U_{\mathrm{lat}}`$. Conversely, if $`y\in\mathsf U_{\mathrm{lat}}`$, then $`x=DyD^{-1}`$ gives $`x_{ab}=D_a y_{ab}D_b^{-1}`$. This is zero for $`a>b`$ and equals $`D_aD_a^{-1}=I`$ for $`a=b`$, so $`x\in\mathsf U_{\mathrm{std}}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L39-L41)

```lean
lemma toLatBasis_mem_besselU : S.toLatBasis x ∈ besselU ↔ x ∈ besselU := ⟨(by
  simpa using! conj_mem_unitriangular (d := S.latBasis⁻¹) (by aesop) ·.out),
  (conj_mem_unitriangular (by aesop) ·.out)⟩
```
