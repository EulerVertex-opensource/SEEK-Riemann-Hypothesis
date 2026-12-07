---
type: lemma
title: "Heisenberg operators preserve the adelic sesquilinear pairing"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_inner, grh_space_u3f1, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_rho"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "191-191"
  statement_hash: "c7aacd177717"
  proof_hash: "2ae714abbe28"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Write $`W=(\mathbb A_E)^n`$ for the group of adelic vectors, and let $`\mathcal S(V)`$ be the vacuum model for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ on $`W`$. Write $`\beta`$ for its bicharacter and $`\mu=\mu_{\mathbb A}`$ for the additive Haar measure given by the [vacuum Haar measure](../definitions/grh_vacuum_measure.md). The [Heisenberg operator](../definitions/grh_space_u3f1.md) $`\varrho_V(x)`$ acts by $`(\varrho_V(x)f)(z)=\beta(x,z)f(z-x)`$, and the [pairing](../definitions/grh_data_inner.md) is $`\langle f,f'\rangle_V=\int_W\overline{f(z)}f'(z)\,d\mu(z)`$, conjugate-linear in the first variable. For every $`x\in W`$ and every $`f,f'\in\mathcal S(V)`$,

```math
\big\langle \varrho_V(x)f,\varrho_V(x)f'\big\rangle_V=\langle f,f'\rangle_V.
```

## Proof

Since $`|\beta(x,z)|=1`$, the integrand of $`\langle\varrho_V(x)f,\varrho_V(x)f'\rangle_V`$ at $`z`$ is $`\overline{f(z-x)}f'(z-x)`$. The claim follows because the Haar measure $`\mu`$ is invariant under the translation $`z\mapsto z-x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L191-L191)

```lean
lemma dataInner_rho : V.dataInner (V.ϱ x f) (V.ϱ x f') = V.dataInner f f' := modelInner_heisOp ..
```
