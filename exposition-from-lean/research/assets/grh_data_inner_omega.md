---
type: lemma
title: "Weil operators preserve the adelic model inner product"
status: draft
source:
  kind: note
depends_on: [grh_model_inner_weil_rep]
uses_definitions: [grh_data_inner, grh_space_omega, grh_weil_data, grh_space_2, grh_std_form_2, grh_vacuum_measure, grh_adelic_heis, grh_vacuum_fn, grh_adelic_action, grh_model_inner, grh_weil_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_omega"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "195-195"
  statement_hash: "8d158b1f3761"
  proof_hash: "b2d87d7db137"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is obtained by embedding the entries of $`J`$ into the adeles. The [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places.

Let $`G(E,s)`$ be the product of one copy of $`U(\mathrm{diag}(s))`$ at each infinite place and the unitary group of the identity form over the finite adeles. Write $`W=\mathbb A_E^n`$ for the space of adelic vectors and $`\mu=\mu_{\mathbb A}`$ for the [vacuum Haar measure](../definitions/grh_vacuum_measure.md). The space $`\mathcal S(V)`$ is the Banach model of integrable complex-valued functions $`u`$ on $`W`$ satisfying $`u(a)=\int_W u(b)\beta(b,a)e(a-b)\,d\mu(b)`$ for every $`a\in W`$, where $`\beta`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ and $`e=\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](../definitions/grh_vacuum_fn.md). Write $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) on this model, and put $`\langle u,v\rangle_V=\int_W\overline{u(a)}v(a)\,d\mu(a)`$, conjugate-linear in the first variable. Then for every $`g\in G(E,s)`$ and every $`f,f'\in\mathcal S(V)`$,

```math
\big\langle\omega_V(g)f,\omega_V(g)f'\big\rangle_V=\langle f,f'\rangle_V.
```

## Proof

Put $`H=\mathsf H_{\mathbb A,s}`$ and take $`\mu`$ and $`e`$ as in the statement. With its adelic topology and Borel structure, $`W`$ is a second-countable topological abelian group. Indeed, the finite adeles form a restricted product over countably many finite places, with a countable open cover by second-countable products of local fields and local integer rings. The archimedean part and the index set $`n`$ contribute only finite products. The measure $`\mu`$ is an additive Haar measure, and $`e`$ is a vacuum for $`(H,\mu)`$.

Let $`\mathcal A_s`$ be the [adelic multiplier action](../definitions/grh_adelic_action.md). It is a multiplier action with trivial cocycle for the continuous matrix action of $`G(E,s)`$ on $`W`$. In particular, its defining properties supply preservation of the bicharacter and Haar measure, the multiplier identities, and the cocycle identity with value $`1`$. By the definition of $`\mathcal S(V)`$, the vectors $`f`$ and $`f'`$ belong to the vacuum model $`\mathcal S(H)`$. Apply the [invariance](grh_model_inner_weil_rep.md) of the [model form](../definitions/grh_model_inner.md) $`\langle\cdot,\cdot\rangle_H`$ under the [Weil representation](../definitions/grh_weil_rep.md) of a multiplier action with trivial cocycle with this vacuum, the multiplier action $`\mathcal A_s`$, the group element $`g`$, and the model vectors $`f`$ and $`f'`$. This gives

```math
\bigl\langle\omega_{\mathcal A_s}(g)f,\omega_{\mathcal A_s}(g)f'\bigr\rangle_H=\langle f,f'\rangle_H.
```

By definition, $`\omega_V`$ is $`\omega_{\mathcal A_s}`$ on this same model, and the [inner product](../definitions/grh_data_inner.md) $`\langle\cdot,\cdot\rangle_V`$ is $`\langle\cdot,\cdot\rangle_H`$. Substituting $`\omega_{\mathcal A_s}=\omega_V`$ and $`\langle u,v\rangle_H=\langle u,v\rangle_V`$ gives the asserted equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L195-L195)

```lean
/-- The Weil operators preserve the inner product: ⟨ω(g)f, ω(g)f′⟩ = ⟨f, f′⟩ for g in G and f,
f′ in 𝒮(V). -/
lemma dataInner_omega : V.dataInner (V.ω g f) (V.ω g f') = V.dataInner f f' := modelInner_weilRep ..
```
