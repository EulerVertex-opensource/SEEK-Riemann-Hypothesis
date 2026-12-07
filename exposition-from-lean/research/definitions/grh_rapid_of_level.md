---
type: definition
title: "Rapidly decaying automorphic functions invariant under a principal congruence subgroup"
status: draft
depends_on: [grh_principal_level, grh_kf, grh_space_2]
uses_definitions: [grh_principal_level, grh_rapid_functions]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "rapidOfLevel"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "53-54"
  statement_hash: "e0260fa2d8b2"
  proof_hash: "a005d6be97e3"
---

## Statement

$`R^{\mathrm{lev}}`$ is the subspace of rapidly decaying automorphic functions on $`G(E,s)`$ that are fixed by right translation by the principal congruence subgroup of level $`a'`$.

Let $`E`$ be a CM number field equipped with a [choice of complex embedding inducing each infinite place](grh_cm_type_2.md), let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$. Let $`a'\in\mathcal O_E`$, the ring of integers of $`E`$.

Let $`V'=(J,x)`$ be a [Hermitian space with a chosen adelic Gram point](grh_space_2.md) for $`(E,n,s)`$. It consists of a matrix $`J\in M_n(E)`$ and an invertible matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ over the adele ring $`\mathbb A_E`$ satisfying

```math
x^*J_{\mathbb A}x=J_{s,\mathbb A}.
```

Here $`x^*`$ is the adelic conjugate transpose, $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$, and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix $`I_n`$ at the finite places.

Write $`G=G(E,s)=G_\infty\times G_f`$ for the [adelic group](grh_g.md), with finite factor $`G_f=G_f(E,n)`$. Let $`\rho=R_f`$ be the [right-translation representation](grh_fin_right_rep.md) of $`G_f`$ on the complex vector space of all functions $`G\to\mathbb C`$. It is the right regular representation restricted along $`k\mapsto(1,k)`$, so $`(\rho(k)F)(g)=F(g(1,k))`$.

Let $`R=\mathcal A^{\mathrm{rd}}(V')`$ be the [subrepresentation of rapidly decreasing automorphic functions](grh_rapid_functions.md) of $`\rho`$. Its underlying complex subspace $`R_{\mathrm{vec}}`$ is spanned by the continuous functions $`F\colon G\to\mathbb C`$ that are left invariant under the [rational subgroup](grh_space_gamma.md) $`\Gamma_{V'}=x^{-1}U(J)(E)x`$, right invariant under some open subgroup of $`G_f`$, and [rapidly decaying](grh_space_is_rapid.md) with respect to the adelic height for $`V'`$. In this formula, the rational unitary group $`U(J)(E)`$ is viewed in adelic matrix coordinates through the diagonal embedding.

Let $`K=K(a')\le G_f`$ be the [principal congruence subgroup of level](grh_principal_level.md) $`a'`$. Its elements are the matrices $`g`$ in the [integral subgroup](grh_kf.md) $`K_f`$ such that for each $`i,j\in n`$ there is a $`y\in\widehat{\mathcal O}_E`$ with $`(g-I_n)_{ij}=a'y`$, where $`\widehat{\mathcal O}_E`$ is the ring of finite integral adeles and $`a'`$ is viewed in that ring via the diagonal embedding. The level subspace is

```math
R^{\mathrm{lev}}=R_{\mathrm{vec}}\cap\{F\colon G\to\mathbb C\mid \rho(k)F=F\text{ for every }k\in K\}.
```

The second subspace is the fixed subspace of the restriction of $`\rho`$ to $`K`$, so the intersection is a complex subspace of the space of functions on $`G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L53-L54)

```lean
noncomputable def rapidOfLevel := V'.rapidFunctions.1 ⊓ Representation.invariants
  ((finRightRep ..).comp (principalLevel n a').subtype)
```
