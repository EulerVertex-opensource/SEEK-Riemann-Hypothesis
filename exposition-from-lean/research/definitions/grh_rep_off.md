---
type: definition
title: "Right translation away from the base-level places and their conjugates"
status: draft
depends_on: [grh_component_on, grh_space_2, grh_base_level, grh_weyl_index, grh_emb_fin, grh_weight_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BaseLevel.repOff"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "166-166"
  statement_hash: "8cd6807440ee"
  proof_hash: "c1e4fe76cfa3"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) over $`E`$ with index set $`n`$ and all signs equal to $`1`$. Its data are a matrix $`J`$ over $`E`$ and an adelic invertible matrix $`x`$ such that $`x^\dagger Jx`$ is the identity at every place, with $`J`$ viewed adelically. Let $`\kappa=(\kappa_1,\kappa_2)`$ be a weight, where $`\kappa_1`$ assigns a function $`\mathbb N\to\mathbb N`$ to each infinite place and $`\kappa_2`$ assigns an integer to each infinite place. Fix $`m\in\mathbb N`$ and a [base-level datum](grh_base_level.md) $`B`$ for $`(V,\kappa,m)`$, and let $`S=S_B`$ be its finite set of finite places, viewed as a subset of all finite places of $`E`$.

Write $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^\dagger g=I_n\}`$ and $`M=\mathcal A_\kappa(V)`$. The space $`M`$ consists of functions $`f:G_f\to\mathbb C^{I_{n,\kappa_1}}`$, where $`I_{n,\kappa_1}`$ is the [Weyl index set](grh_weyl_index.md), with open right stabilizer and satisfying $`f((x^{-1}\gamma x)_f\,a)=\rho^V_{\kappa}(\gamma)f(a)`$ for every $`\gamma\in U(J)(E)`$ and $`a\in G_f`$. Here $`(x^{-1}\gamma x)_f`$ is the [finite part](grh_emb_fin.md) of $`x^{-1}\gamma x`$, and $`\rho^V_{\kappa}`$ is the [weight representation](grh_weight_rep.md) of $`V`$ for the weight $`\kappa`$.

Let $`T=(S\cup\overline S)^c`$, where $`\overline S=\{w:\overline w\in S\}`$ and the complement is taken among the finite places of $`E`$. For $`g\in G_f`$, let $`g_T`$ be the [component](grh_component_on.md) of $`g`$ on $`T`$. This map keeps components on the conjugation closure of $`T`$, which is $`T`$ itself because conjugation is an involution. Thus

```math
(g_T)_w=\begin{cases}g_w&\text{if }w\in T,\\ I_n&\text{if }w\notin T.\end{cases}
```

We write $`R^{\mathrm{off}}_B:G_f\to\mathrm{End}_{\mathbb C}(M)`$ for the monoid homomorphism obtained by composing $`g\mapsto g_T`$ with the right translation $`R_{V,\kappa}`$, so that $`R^{\mathrm{off}}_B(g)=R_{V,\kappa}(g_T)`$. Explicitly, for every $`g\in G_f`$, $`f\in M`$, and $`a\in G_f`$,

```math
\bigl(R^{\mathrm{off}}_B(g)f\bigr)(a)=f(a g_T).
```

The target has composition as multiplication. The identity is sent to the identity endomorphism, and $`R^{\mathrm{off}}_B(gh)=R^{\mathrm{off}}_B(g)\circ R^{\mathrm{off}}_B(h)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L166-L166)

```lean
/-- The action of G_f on forms of weight κ on V by right translation through the components at
the places outside S ∪ S̄. -/
abbrev repOff := (V.formTranslation κ).comp (componentOn n (.conjClosure D.S)ᶜ)
```
