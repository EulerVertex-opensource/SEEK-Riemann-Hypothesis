---
type: definition
title: "Complex-conjugate Weyl representation of a product of signature unitary groups"
status: draft
depends_on: [grh_weyl_index, grh_conj_weyl_matrix, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "conjWeylRep"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "25-26"
  statement_hash: "fc27c2088468"
  proof_hash: "a05c479d46d3"
uses_definitions: [grh_u_sign]
---

## Statement

We write $`\overline\rho_{\kappa,e}`$ for the representation of $`\prod_{\varphi\in\Phi}U(J_s)`$ on $`\mathbb C^{I}`$ obtained by composing the product of the entrywise complex conjugations with the [Weyl representation](grh_weyl_rep.md) $`\rho_{\kappa,e}`$ of weight $`(\kappa,e)`$, where $`I=I_{n,\kappa}`$ is the [Weyl index set](grh_weyl_index.md).

**Scope and conventions.** $`\Phi`$ and $`n`$ are finite sets, $`\kappa:\Phi\to\mathbb N\to\mathbb N`$, $`e:\Phi\to\mathbb Z`$, and $`s:n\to\mathbb Z^\times`$. $`U(J_s)`$ is the indefinite unitary group of $`s`$, the subgroup of $`\mathrm{GL}_n(\mathbb C)`$ preserving the diagonal matrix of signs $`J_s`$. Let $`\mathrm{inc}:U(J_s)\to \mathrm{GL}_n(\mathbb C)`$ be the inclusion. Let $`c:\mathrm{GL}_n(\mathbb C)\to\mathrm{GL}_n(\mathbb C)`$ be the group homomorphism $`g\mapsto\bar g`$ that applies complex conjugation to every matrix entry. Let $`\rho_{\kappa,e}`$ be the monoid homomorphism from $`\prod_{\varphi\in\Phi}\mathrm{GL}_n(\mathbb C)`$ to $`\mathrm{Mat}_{I\times I}(\mathbb C)`$. Write $`T:\mathrm{Mat}_{I\times I}(\mathbb C)\to \mathrm{End}_{\mathbb C}(\mathbb C^{I})`$ for the algebra isomorphism sending a matrix to the linear map it defines, so $`T(M)v=Mv`$.

**Definition.** Write $`[\overline\rho_{\kappa,e}(g)]`$ for the [matrix](grh_conj_weyl_matrix.md) of $`\overline\rho_{\kappa,e}(g)`$ in the Weyl basis:
```math
[\overline\rho_{\kappa,e}(g)]=\rho_{\kappa,e}\big((c(\mathrm{inc}(g_\varphi)))_{\varphi\in\Phi}\big)\quad\text{for } g\in\prod_{\varphi\in\Phi}U(J_s) .
```
```math
\overline\rho_{\kappa,e}:=T\circ[\overline\rho_{\kappa,e}(\cdot)]:\ \Big(\prod_{\varphi\in\Phi}U(J_s)\Big)\to\mathrm{End}_{\mathbb C}(\mathbb C^{I}),
```
that is, $`\overline\rho_{\kappa,e}(g)v=[\overline\rho_{\kappa,e}(g)]\,v`$ for $`v\in\mathbb C^{I}`$. This is a $`\mathbb C`$-linear representation (a monoid homomorphism into $`\mathrm{End}_{\mathbb C}(\mathbb C^{I})`$) because it is a composite of monoid homomorphisms.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L25-L26)

```lean
def conjWeylRep : Representation ℂ (Φ → USign s) (WeylIndex n κ → ℂ) :=
  toLinAlgEquiv'.toMonoidHom.comp (conjWeylMatrix κ e)
```
