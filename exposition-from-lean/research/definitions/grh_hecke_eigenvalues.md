---
type: definition
title: "Chosen system of Hecke eigenvalues for an isotypic space"
status: draft
depends_on: [grh_space_2, grh_space_forms, grh_isotypic_2, grh_eigenforms_at, grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Isotypic.heckeEigenvalues"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "60-60"
  statement_hash: "a78f24147927"
  proof_hash: "7c53eab2fa92"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`V`$ be a [space](grh_space_2.md) with all signs equal to $`1`$. Its data consist of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and a point $`g\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`g^*J_{\mathbb A_E}g`$ is the identity at every place, where $`J_{\mathbb A_E}`$ is the entrywise adelic image of $`J`$. Let $`\kappa`$ be a weight, given by a function $`\mathbb N\to\mathbb N`$ recording column multiplicities and an integer determinant exponent at each infinite place. Write $`M=\mathcal A_\kappa(V)`$ for the complex space of [algebraic modular forms](grh_space_forms.md) of weight $`\kappa`$ on $`V`$, and write $`\Sigma_f`$ for the set of finite places of $`E`$, the nonzero prime ideals of the ring of integers of $`E`$.

An [isotypic space](grh_isotypic_2.md) $`x`$ for $`(V,\kappa)`$ consists of a complex subspace $`X\subseteq M`$, possibly zero, and it is required that there exists a function $`t\colon\Sigma_f\to(\mathbb N\to\mathbb C)`$ satisfying

```math
\forall f\in M,\qquad f\in X\quad\Longleftrightarrow\quad
f\in\mathcal A_\kappa(V)_{w,t(w)}
\text{ for all but finitely many }w\in\Sigma_f,
```

where $`\mathcal A_\kappa(V)_{w,t(w)}`$ is the [subspace of forms with Hecke eigenvalues](grh_eigenforms_at.md) $`t(w)`$ at $`w`$. At a split place $`w`$ (one with $`w\ne\bar w`$), the local membership condition means that $`f`$ is spherical at $`w`$ for the right-translation representation on $`M`$ and satisfies $`T_{w,j}f=t(w)(j)f`$ for every $`j\in\mathbb N`$, with $`T_{w,j}`$ the [Hecke operator at the split place](grh_hecke_split.md) $`w`$ for that representation. At a nonsplit place, every $`f\in M`$ belongs to the local subspace, regardless of the sequence $`t(w)`$. The finite exceptional set may depend on $`f`$.

We write $`t_{x,w}=t(w)`$, for $`w\in\Sigma_f`$, where $`t`$ is a witness chosen once and for all among the functions whose existence is required for $`x`$. It gives a full sequence $`t_{x,w}\colon\mathbb N\to\mathbb C`$ at every finite place, including the nonsplit places.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L60-L60)

```lean
/-- A chosen system of Hecke eigenvalues, one sequence for each finite place, whose isotypic
space is x. -/
abbrev Isotypic.heckeEigenvalues := x.2.choose
```
