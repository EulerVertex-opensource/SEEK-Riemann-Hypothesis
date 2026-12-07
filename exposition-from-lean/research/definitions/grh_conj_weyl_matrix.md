---
type: definition
title: "Weyl matrix representation of sign-unitary groups via entrywise conjugation"
status: draft
depends_on: [grh_weyl_rep, grh_is_std_tableau_set, grh_weyl_index_fam, grh_schur_2, grh_nabla_basis, grh_det_pow_2, grh_schur_det_exp, grh_row_subst]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "conjWeylMatrix"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "20-21"
  statement_hash: "d322a33824e2"
  proof_hash: "222d9e68649e"
uses_definitions: [grh_u_sign]
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`e\colon\Phi\to\mathbb Z`$, and let $`s\colon n\to\mathbb Z^\times`$. Set $`J_s=\mathrm{diag}(s_i)_{i\in n}`$, the diagonal matrix of signs, viewing the signs $`s_i\in\{1,-1\}`$ as complex numbers. The indefinite unitary group of $`s`$ is

```math
U(J_s)=\{g\in\mathrm{GL}_n(\mathbb C)\mid g^*J_sg=J_s\},
```

where $`g^*`$ denotes the conjugate transpose. Put $`N=|n|`$. For each $`\tau\in\Phi`$, let $`T_\tau`$ be the finite set of fillings chosen, by a fixed choice function, to be a [standard tableau set](grh_is_std_tableau_set.md) for $`(n,N,\kappa_\tau)`$. The ambient set of fillings is $`\prod_{h=0}^{N-1}\bigl(\{0,\dots,\kappa_\tau(h)-1\}\times\{0,\dots,h-1\}\to n\bigr)`$, with no ordering condition on the ambient fillings. The chosen set is a standard tableau set if one exists and is arbitrary otherwise. The common row and column index set is the [Weyl index set](grh_weyl_index_fam.md) $`I_{n,\kappa}=\prod_{\tau\in\Phi}T_\tau`$.

We write $`g\mapsto\overline\rho_{\kappa,e}(g)`$ for the monoid homomorphism from $`\prod_{\tau\in\Phi}U(J_s)`$ to $`\mathrm{Mat}_{I_{n,\kappa}\times I_{n,\kappa}}(\mathbb C)`$, with matrix multiplication in the codomain, given by the matrix of the complex-conjugate Weyl representation in the Weyl basis:

```math
\overline\rho_{\kappa,e}(g)
=\rho_{\kappa,e}(z)
=\left(\prod_{\tau\in\Phi}\det(z_\tau)^{e_\tau}\right) S_\kappa(z),
\qquad z_\tau=\overline{g_\tau}.
```

Here $`\rho_{\kappa,e}`$ is the [determinant-twisted Weyl representation](grh_weyl_rep.md), and $`z_\tau`$ is obtained by evaluating $`g`$ at $`\tau`$, viewing $`g_\tau`$ in $`\mathrm{GL}_n(\mathbb C)`$, and conjugating every matrix entry. Each integer power is taken in $`\mathbb C^\times`$, and the product acts on the matrix by complex scalar multiplication. The homomorphism preserves the identity and multiplication.

In this formula $`S_\kappa(z)`$ is the [Schur matrix](grh_schur_2.md) of $`z`$. Write $`b_j=b_j^{\mathbb C,n,\kappa}`$ for the [Weyl basis polynomial](grh_nabla_basis.md) indexed by $`j`$, and write $`D=\Delta_n^{e^{\mathrm{sch}}}`$ for the [product of powers of block determinants](grh_det_pow_2.md) at the [Schur determinant exponent](grh_schur_det_exp.md) $`e^{\mathrm{sch}}`$ for the source and target row families, both the constant family with value $`n`$. Define the linear-combination map $`L(c)=\sum_{j\in I_{n,\kappa}}c_j b_jD`$, and let $`L^{-1}`$ be a chosen section of $`L`$ (so $`L(L^{-1}(f))=f`$ for $`f`$ in the image of $`L`$). Then

```math
S_\kappa(z)_{ij}=\bigl(L^{-1}(b_i(zY))\bigr)_j.
```

Here $`f\mapsto f(zY)`$ is the [row substitution](grh_row_subst.md) that substitutes $`z_\tau y_\tau`$ for $`y_\tau`$ at each $`\tau`$. The section $`L^{-1}`$ is arbitrary outside the image of $`L`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L20-L21)

```lean
/-- The matrix representation of the product over places of the unitary groups of the diagonal
form of signs s: g acts by `weylRep` at the entrywise complex conjugate of g. -/
abbrev conjWeylMatrix := (weylRep κ e).comp (.pi ((GeneralLinearGroup.map (starRingEnd ℂ)).comp <|
  (USign s).subtype.comp <| Pi.evalMonoidHom _ ·))
```
