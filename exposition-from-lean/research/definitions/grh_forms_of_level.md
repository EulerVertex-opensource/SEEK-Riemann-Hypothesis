---
type: definition
title: "Forms in the base-level subspace fixed by principal congruence components away from the designated places"
status: draft
depends_on: [grh_rep_off, grh_level_of_2, grh_space_2, grh_base_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BaseLevel.formsOfLevel"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "170-170"
  statement_hash: "0bde1d03b4e2"
  proof_hash: "c348c9ad464b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`V`$ be a [space](grh_space_2.md) of signature identically $`+1`$, with its specified adelic point, and let $`\kappa`$ be a weight. At each infinite place, $`\kappa`$ specifies the number of columns of each height and an integer determinant exponent. For $`m\in\mathbb N`$, let $`B`$ be a [base-level datum](grh_base_level.md) for $`(V,\kappa,m)`$, with finite set of places $`S`$ and complex subspace $`Y`$ of the space $`\mathcal A_\kappa(V)`$ of algebraic modular forms. Let $`J`$ be any index set and let $`L\colon J\to\Sigma_f`$ be any family of finite places of $`E`$.

Write $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$ for the finite adelic unitary group, where $`*`$ is conjugate transpose, and $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ for the subgroup stabilizing the standard integral lattice. If $`k_w`$ denotes the residue field at the finite place $`w`$, define the [congruence level subgroup](grh_level_of_2.md)

```math
K(L)=\{k\in K_0 : \mathrm{red}_{L(j)}(k)=1\text{ in }\mathrm{GL}_n(k_{L(j)})\text{ for every }j\in J\}.
```

Here $`\mathrm{red}_w`$ reduces the integral component at $`w`$, and $`1`$ is the identity matrix. The definition allows repeated places. When $`J`$ is empty, $`K(L)=K_0`$.

Let $`k_{\mathrm{off}}`$ be the element obtained from $`k\in G_f`$ by retaining its components outside $`S\cup\overline S`$ and replacing its components at $`S\cup\overline S`$ by the identity, so that [right translation away from the base-level places](grh_rep_off.md) is $`R^{\mathrm{off}}_B(k)f=f(\,\cdot\,k_{\mathrm{off}})`$. Here $`\overline S`$ is the set of complex-conjugate places of $`S`$. With the trivial level character, we write $`\mathrm{Forms}_B(L)`$ for the complex subspace of $`\mathcal A_\kappa(V)`$, a level space, given by

```math
\mathrm{Forms}_B(L)=\{f\in Y : f(gk_{\mathrm{off}})=f(g)\text{ for every }k\in K(L)\text{ and every }g\in G_f\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L170-L170)

```lean
/-- The forms in Y that are fixed by the components off S ∪ S̄ of the principal level subgroup
of K₀ at the places L. -/
abbrev formsOfLevel := D.Y ⊓ levelSpace D.repOff (levelOf L ⊥)
```
