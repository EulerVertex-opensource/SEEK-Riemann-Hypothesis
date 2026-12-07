---
type: lemma
title: "Agreement of off-level and full right translation for elements trivial at the level places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rep_off, grh_base_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BaseLevel.repOff_eq_of_mem_trivialOn"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "181-182"
  statement_hash: "1bd7ec1a1df9"
  proof_hash: "080a3608956b"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set. Let $`V`$ be a pointed Hermitian space of signature parameter $`1`$, so its chosen adelic change of basis carries its Gram matrix to the identity at every place. Let $`\kappa=(\kappa_1,\kappa_2)`$ be a weight, with $`\kappa_1(w)\colon\mathbb N\to\mathbb N`$ and $`\kappa_2(w)\in\mathbb Z`$ at each infinite place $`w`$. Fix $`m\in\mathbb N`$ and a [base-level datum](../definitions/grh_base_level.md) $`B`$ for $`(V,\kappa,m)`$, and write $`S`$ for its finite set of finite places.

Let $`G_f(E,n)`$ be the unitary group of the identity form over the finite adeles of $`E`$, and write $`k_w\in\mathrm{GL}_n(E_w)`$ for the component of $`k\in G_f(E,n)`$ at a finite place $`w`$. Let $`R_{V,\kappa}`$ be right translation on the complex space $`\mathcal A_\kappa(V)`$ of algebraic modular forms. The operator $`R^{\mathrm{off}}_B(k)`$, the [right translation away from the base-level places](../definitions/grh_rep_off.md), is right translation by the element obtained from $`k`$ by replacing its components at $`S\cup\overline S`$ by the identity, where $`\overline S`$ is the set of conjugate places of $`S`$.

For every $`k\in G_f(E,n)`$ such that $`k_w=1`$ for every $`w\in S`$, one has the equality of complex linear endomorphisms of $`\mathcal A_\kappa(V)`$

```math
R^{\mathrm{off}}_B(k)=R_{V,\kappa}(k).
```

## Proof

For $`k\in G_f(E,n)`$, the unitarity condition $`k^*k=1`$ determines the component $`k_{\bar w}`$ from $`k_w`$, so $`k_w=1`$ for every $`w\in S`$ forces $`k_w=1`$ for every $`w\in S\cup\overline S`$. Replacing these components by the identity therefore leaves $`k`$ unchanged, and $`R^{\mathrm{off}}_B(k)=R_{V,\kappa}(k)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L181-L182)

```lean
lemma repOff_eq_of_mem_trivialOn k (h : k ∈ trivialOn n D.S) : D.repOff k = V.formTranslation κ k :=
  .symm (congrArg _ (k.ext (by simp_all [← supportedOn_compl])))
```
