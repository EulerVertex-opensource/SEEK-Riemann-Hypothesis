---
type: lemma
title: "The finite adelic inclusion lands in the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_gram_bessel_lattice_basis]
uses_definitions: [grh_incl_h_fin, grh_bessel_lattice_basis, grh_to_bessel_h, grh_to_lat_basis, grh_agree_with_one_on, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.inclHFin_mem_besselH"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "46-46"
  statement_hash: "0157af99ac7b"
  proof_hash: "a5e5a11116a3"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be filling data for $`E`$ and $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the finite adele ring with its CM involution $`a\mapsto\bar a`$, and let $`p=\bar\pi\in A^\times`$ be the conjugate generator of $`S`$.

For every $`h\in U(I_\kappa)(A)=\{h\in\mathrm{GL}_\kappa(A):h^*h=I_\kappa\}`$, the image of $`h`$ under the [finite adelic inclusion](../definitions/grh_incl_h_fin.md) belongs to the Bessel subgroup $`\mathsf H`$ of $`G^{\mathrm{lat}}_f`$. The inclusion acts by $`h`$ on $`X_0`$ and by the identity on the hyperbolic basis vectors $`e_a,e_a^*`$ and on $`z`$, then expresses this action in the lattice basis. That basis replaces the standard vector $`x_{k_0}`$ of $`X_0`$ by $`(\bar p)^{-1}x_{k_0}+(p\bar p)^{-1}z`$ and keeps the other basis vectors. The Bessel subgroup consists of the elements of $`G^{\mathrm{lat}}_f`$ that fix every $`e_a`$, every $`e_a^*`$, and $`z`$.

## Proof

Use the block order $`(e_a)_a,(x_i)_{i\in\kappa},z,(e_a^*)_a`$, where $`a\in\{0,\ldots,\varrho-1\}`$. The standard-basis matrix of the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$ applied to $`h`$ is $`D=\mathrm{diag}(I_{\varrho},h,1,I_{\varrho})`$. It preserves the standard Gram matrix $`J_{\mathrm{std}}`$: it fixes both vectors of every hyperbolic pair and the vector $`z`$, and it preserves the identity Gram matrix on the orthogonal summand $`X_0`$ by $`h^*h=I_\kappa`$.

Let $`B=B^{\mathrm{lat}}(p)`$ be the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md), whose columns are the lattice basis vectors in standard coordinates. The norm identity $`p\bar p=N`$ in $`A`$ is a requirement of the filling datum, with $`N`$ cast to $`A`$. Applying the [Gram matrix identity in the Bessel lattice basis](grh_gram_bessel_lattice_basis.md) gives $`J_{\mathrm{lat}}=B^*J_{\mathrm{std}}B`$, where $`J_{\mathrm{lat}}`$ is the Gram matrix defining $`G^{\mathrm{lat}}_f`$. By the definitions of the finite adelic inclusion and of the [change to the lattice basis](../definitions/grh_to_lat_basis.md), the matrix of the image is $`g=B^{-1}DB`$. It is invertible and satisfies
```math
g^*J_{\mathrm{lat}}g=B^*D^*J_{\mathrm{std}}DB=B^*J_{\mathrm{std}}B=J_{\mathrm{lat}}.
```

By the definition of $`\mathsf H`$ as the subgroup [agreeing with the identity](../definitions/grh_agree_with_one_on.md) on the basis below the floor $`\varrho+1`$, membership in the Bessel subgroup requires the $`j`$-th column of $`g`$ to equal the $`j`$-th identity column whenever $`\mathrm{fl}(j)< n=\varrho+1`$, where $`\mathrm{fl}`$ is the [floor of a Bessel basis index](../definitions/grh_floor_of.md). The two hyperbolic indices for each $`a`$ have floor $`a<\varrho`$, the index of $`z`$ has floor $`\varrho`$, and all $`\kappa`$-indices have floor $`\varrho+1`$. Thus the required columns are precisely those indexed by the hyperbolic basis vectors and $`z`$. For any such index $`j`$, let $`u_j`$ be its coordinate unit column. The defining columns of $`B`$ give $`Bu_j=u_j`$, and the block form of $`D`$ gives $`Du_j=u_j`$. Hence $`gu_j=B^{-1}DBu_j=B^{-1}u_j=u_j`$, proving the required membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L46-L46)

```lean
lemma inclHFin_mem_besselH k : S.inclHFin k ∈ besselH := by simp [besselLatticeBasis, Sum.forall]
```
