---
type: definition
title: "Finite adelic inclusion of the unitary group of $X_0$ in the lattice basis"
status: draft
depends_on: [grh_to_bessel_h, grh_to_lat_basis, grh_filling_2, grh_filling_g_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.inclHFin"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "223-223"
  statement_hash: "e7a87a1657da"
  proof_hash: "621a5f7cdbc2"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with $`\rho`$ hyperbolic pairs, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$. Put $`A=\mathbb A_{E,f}`$, the ring of finite adeles of $`E`$, with the involution $`a\mapsto a^\star`$ induced by CM conjugation. Write $`N`$ for the image in $`A`$ of the prime $`N\in\mathbb N`$ of $`S`$, and $`\bar\pi\in A^\times`$ for the conjugate generator of $`S`$. The filling data give $`\bar\pi\bar\pi^\star=N`$, so $`N`$ is a unit in $`A`$.

Write $`U_A(J)=\{g\in\mathrm{GL}(A):g^\dagger Jg=J\}`$, where the general linear group uses the index set of $`J`$ and $`\dagger`$ is transpose followed by entrywise involution. The domain is $`U_A(I_\kappa)`$, the unitary group of the identity form on $`X_0=A^\kappa`$. In the standard basis of the full space, the four blocks are indexed by the first hyperbolic vectors $`e_j`$, the vectors $`x_i`$ for $`i\in\kappa`$, the vector $`z`$, and the dual hyperbolic vectors $`e_j^*`$, with $`0\le j<\rho`$. The standard Gram matrix $`J_{\mathrm{std}}`$ pairs the two hyperbolic blocks by identity matrices and has middle block $`\mathrm{diag}(I_\kappa,-N)`$.

Let $`B^{\mathrm{lat}}`$ be the change-of-basis matrix whose columns are the lattice basis vectors in standard coordinates. These are the standard basis vectors with $`x_{k_0}`$ replaced in its slot by
```math
v=(\bar\pi^\star)^{-1}x_{k_0}+N^{-1}z.
```
The target $`G^{\mathrm{lat}}_f`$, the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md), is $`U_A(J^{\mathrm{lat}})`$, where $`J^{\mathrm{lat}}=(B^{\mathrm{lat}})^\dagger J_{\mathrm{std}}B^{\mathrm{lat}}`$. Its hyperbolic blocks are as above. In the middle block, the $`x_i`$ with $`i\ne k_0`$ have identity Gram matrix and are orthogonal to $`v`$ and $`z`$. In the pair $`(v,z)`$ the Gram matrix is
```math
\begin{pmatrix}0&-1\\-1&-N\end{pmatrix}.
```

The definition is the group homomorphism
```math
U_A(I_\kappa)\longrightarrow G^{\mathrm{lat}}_f,\qquad
h\longmapsto (B^{\mathrm{lat}})^{-1}\mathrm{diag}(I_\rho,h,1,I_\rho)B^{\mathrm{lat}}.
```
The block diagonal map is the [block-diagonal embedding](grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$. It acts by $`h`$ on $`X_0`$ and fixes $`z`$ and both hyperbolic blocks. The conjugation is the [change from standard to lattice coordinates](grh_to_lat_basis.md) $`g\mapsto(B^{\mathrm{lat}})^{-1}gB^{\mathrm{lat}}`$. The homomorphism preserves the identity and multiplication. Since $`\iota_{\mathfrak s,N}`$ is injective and conjugation by $`B^{\mathrm{lat}}`$ is an isomorphism, this homomorphism is injective. As an inclusion it is usually not written: an element $`h\in U_A(I_\kappa)`$ is viewed in $`G^{\mathrm{lat}}_f`$ through this map.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L223-L223)

```lean
/-- The homomorphism including the finite adelic points of U(X₀) in the finite adelic unitary
group of V, written in the lattice basis. -/
def inclHFin := S.toLatBasis.toMonoidHom.comp (toBesselH ..)
```
