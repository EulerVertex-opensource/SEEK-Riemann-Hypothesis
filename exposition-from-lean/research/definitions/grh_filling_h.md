---
type: definition
title: "Finite adelic image of a chosen double-coset representative"
status: draft
depends_on: [grh_incl_h_fin, grh_filling_2, grh_filling_g_fin, grh_lat_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.h"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "229-229"
  statement_hash: "6d426218f65e"
  proof_hash: "3b787636b33c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ of shape $`\mathfrak s`$ over $`E`$, and write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$, with the involution induced by CM conjugation.

Let $`H=\{g\in\mathrm{GL}_{\kappa}(A):g^*g=I_\kappa\}`$, where $`g^*`$ is the conjugate transpose. Let $`\Gamma\le H`$ be the finite adelic image of the unitary group of the identity form over $`E`$, and let $`K_c\le H`$ be the column level of $`S`$. For each double coset $`c\in\Gamma\backslash H/K_c`$, let $`r_c\in H`$ be a fixed representative of $`c`$.

We write $`h_c`$ for the image of $`r_c`$ under the [finite adelic inclusion of the unitary group](grh_incl_h_fin.md) of $`X_0`$ in the lattice basis. This map first extends $`r_c`$ from the $`X_0`$ block to the whole space $`V`$ by fixing $`z`$ and both sets of $`\rho`$ hyperbolic basis vectors, then expresses the resulting operator in the lattice basis. If $`B^{\mathrm{lat}}`$ has the lattice basis vectors as its columns in the standard basis, it is the identity basis matrix with the column for the standard basis vector $`x_{k_0}`$ of $`X_0`$ replaced by the coordinates of $`(\bar\pi^\star)^{-1}x_{k_0}+N^{-1}z`$, where $`\bar\pi\in A^\times`$ is the finite idele specified by $`S`$, $`\star`$ is the CM involution on $`A`$, and $`N=\bar\pi\bar\pi^\star`$ in $`A`$ is the image of the prime of $`S`$. Thus, in block order $`(e_j),X_0,\langle z\rangle,(e_j^*)`$, the defining formula is

```math
h_c=(B^{\mathrm{lat}})^{-1}\mathrm{diag}(I_\rho,r_c,1,I_\rho)B^{\mathrm{lat}}.
```

Its value lies in $`G^{\mathrm{lat}}_f`$, the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md): the group of invertible matrices over $`A`$, indexed by the disjoint union $`\{0,\ldots,\rho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\}`$, that satisfy $`g^*J^{\mathrm{lat}}g=J^{\mathrm{lat}}`$. Here $`J^{\mathrm{lat}}`$ is the full Gram matrix formed from the $`\rho`$ hyperbolic pairs and the [middle Gram matrix in the lattice basis](grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,A}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L229-L229)

```lean
/-- For a double coset class c, the image h_c in the finite adelic unitary group of V of a
chosen representative of c. -/
abbrev h := S.inclHFin c.out
```
