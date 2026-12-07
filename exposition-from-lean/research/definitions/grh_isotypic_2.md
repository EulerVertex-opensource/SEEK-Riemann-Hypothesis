---
type: definition
title: "Isotypic subspaces of algebraic modular forms"
status: draft
depends_on: [grh_eigenforms_at, grh_space_2, grh_weyl_index, grh_emb_fin, grh_weight_rep, grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Isotypic"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "53-54"
  statement_hash: "86eea5ae7c7a"
  proof_hash: "88fb83ecfe94"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`V=(J,x)`$ be a pointed definite Hermitian space, that is, a [Hermitian space with a chosen adelic point](grh_space_2.md) over $`E`$ with index set $`n`$ and all signs equal to $`1`$. Here $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`x^*J_{\mathbb A_E}x=I_n`$, where $`J_{\mathbb A_E}`$ is the adelic image of $`J`$. Let $`\kappa=(k,d)`$ be a weight, with $`k_v\colon\mathbb N\to\mathbb N`$ giving the column multiplicities by height and $`d_v\in\mathbb Z`$ giving the determinant exponent at each infinite place $`v`$.

Write $`M=\mathcal A_\kappa(V)`$ for the complex vector space of algebraic modular forms of weight $`\kappa`$ on $`V`$. Its elements are functions on the finite adelic unitary group $`G_f(E,n)`$ with values in $`\mathbb C^{I_{n,k}}`$, where $`I_{n,k}`$ is the [Weyl index set](grh_weyl_index.md). They have open right stabilizer and satisfy $`f((x^{-1}\gamma x)_f\,g)=\rho^V_{k,d}(\gamma)f(g)`$ for $`\gamma\in U(J)(E)`$ and $`g\in G_f(E,n)`$, where $`(x^{-1}\gamma x)_f`$ is the [finite adelic component](grh_emb_fin.md) of $`x^{-1}\gamma x`$ and $`\rho^V_{k,d}`$ is the [weight representation](grh_weight_rep.md) of $`V`$. Write $`\Sigma_f`$ for the set of finite places of $`E`$.

We write $`\mathrm{Isot}_\kappa(V)`$ for the set of isotypic subspaces of $`M`$: the complex-linear subspaces $`X\subseteq M`$ satisfying

```math
\exists\,t:\Sigma_f\to(\mathbb N\to\mathbb C),\quad
\forall f\in M,\qquad
f\in X\ \Longleftrightarrow\ f\in\mathcal A_\kappa(V)_{w,t(w)}\text{ for all but finitely many }w\in\Sigma_f.
```

At a split place $`w`$ (one with $`\bar w\ne w`$), membership in the [Hecke eigenspace](grh_eigenforms_at.md) $`\mathcal A_\kappa(V)_{w,t(w)}`$ means that $`f`$ is fixed under right translation by every element of the maximal compact subgroup $`K_w`$ and that $`T_{w,j}f=t(w)(j)f`$ for every $`j\in\mathbb N`$, where $`T_{w,j}`$ is the [Hecke operator at the split place](grh_hecke_split.md) $`w`$ acting through the right-translation representation on $`M`$. At a nonsplit place the local subspace is all of $`M`$.

A single system $`t`$ serves the entire membership equivalence, and the finite exceptional set on its right-hand side may depend on $`f`$. An element of $`\mathrm{Isot}_\kappa(V)`$ is the subspace $`X`$, subject to the requirement that the displayed condition holds. The system $`t`$ is only required to exist and is not part of the data. The definition allows $`X`$ to be the zero subspace.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L53-L54)

```lean
/-- Isotypic spaces: for a system t of eigenvalues at all places, the space (possibly zero) of
forms that are spherical eigenforms with eigenvalues t_w at almost all split w. -/
def Isotypic :=
  {x : Submodule ℂ _ // ∃ t : _ → _, ∀ f, f ∈ x ↔ ∀ᶠ w in cofinite, f ∈ eigenformsAt V κ w (t w)}
```
