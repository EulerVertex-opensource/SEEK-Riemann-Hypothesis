---
type: definition
title: "Adapted adelic basis matrix for the Hom space"
status: draft
depends_on: [grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "adaptedHomBasis"
  module: "Lib.SiegelWeil.SingularForms.AdaptedHom"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/AdaptedHom.lean"
  lines: "159-159"
  statement_hash: "9e3494994aa9"
  proof_hash: "c87b35be99fc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w:E\to\mathbb C`$ inducing each infinite place $`w`$. Let $`r`$ and $`p`$ be finite index sets, let $`t:r\to\mathbb Z^\times=\{1,-1\}`$, and let $`T`$ be a [space of adelic Gram points](grh_space_2.md) for $`(E,r,t)`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, with complex conjugation on the infinite factors and the involution induced by CM conjugation on the finite adeles. Write $`M^{\mathrm H}`$ for the transpose of a matrix with this involution applied entrywise.

The data of $`T`$ are a matrix $`J`$ over $`E`$ indexed by $`r\times r`$ and an adelic frame $`x=x_T\in\mathrm{GL}_r(\mathbb A_E)`$, together with the condition that $`x^{\mathrm H}J_{\mathbb A_E}x`$ equals $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A_E}`$ is obtained by applying the diagonal embedding to each entry of $`J`$, using $`\Phi_w`$ at the infinite places and the canonical embedding at the finite places.

We write $`B_T`$ (for fixed $`p`$) for the adapted basis of the Hom space: the element of $`\mathrm{GL}_{r\times p}(\mathbb A_E)`$ whose matrix and inverse are, respectively,

```math
(x^{-1})^{\mathrm H}\otimes I_p
\qquad\text{and}\qquad
x^{\mathrm H}\otimes I_p.
```

Here $`I_p`$ is the identity matrix indexed by $`p`$, and $`\otimes`$ is the Kronecker product of invertible matrices. The Kronecker product uses ordered pairs as indices, so the entry of the defining matrix in row $`(i,a)`$ and column $`(j,b)`$ is $`((x^{-1})^{\mathrm H})_{ij}(I_p)_{ab}`$. As an element of the general linear group, $`B_T`$ comes with the identities that the displayed matrices multiply to the identity in both orders.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/AdaptedHom.lean#L159-L159)

```lean
/-- The invertible adelic matrix (x⁻¹)ᴴ ⊗ 1, a Kronecker product of the adjoint of the inverse
adelic frame x of T with the p×p identity. -/
def adaptedHomBasis := kroneckerGL (n := p) (star T.x⁻¹) 1
```
