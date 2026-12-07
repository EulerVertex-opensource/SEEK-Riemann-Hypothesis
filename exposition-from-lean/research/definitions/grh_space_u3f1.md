---
type: definition
title: "The adelic Heisenberg operator on the vacuum model"
status: draft
depends_on: [grh_heis_rep, grh_weil_data, grh_std_form_2, grh_space_2, grh_std_add_char, grh_adelic_heis, grh_u1d4ae, grh_vacuum_fn, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ϱ"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "96-96"
  statement_hash: "a237b2947762"
  proof_hash: "aa23e920a4f7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a specified [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`A=\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places and $`\mathbb A_{E,f}`$ is the finite adele ring. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times=\{1,-1\}`$, and put $`W=A^I`$. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity on the finite part. Let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) of signs $`s`$, consisting of a matrix $`J\in M_I(E)`$ and a point $`g\in\mathrm{GL}_I(A)`$ satisfying $`g^*J_Ag=J_{s,\mathbb A}`$. Here $`J_A`$ is the entrywise adelic image of $`J`$, and $`*`$ denotes conjugate transpose for the adelic involution.

Let $`\iota:E\to A`$ be the diagonal embedding, let $`j\in E`$ be the distinguished element of the Weil datum, and let $`\psi_E`$ be the [standard adelic additive character](grh_std_add_char.md), viewed as complex-valued. The bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ is

```math
\beta(u,v)=\psi_E\!\left(\iota(j/2)\,v^*J_{s,\mathbb A}u\right)\qquad(u,v\in W).
```

The Banach space $`\mathcal S(V)`$ is the [vacuum model](grh_u1d4ae.md). It consists of integrable functions $`c:W\to\mathbb C`$ satisfying

```math
c(x)=\int_W c(t)\,\beta(t,x)\,\varphi^\circ_{\mathbb A}(x-t)\,d\mu_{\mathbb A}(t)\qquad(x\in W),
```

with the $`L^1(\mu_{\mathbb A})`$ norm, where $`\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](grh_vacuum_fn.md) and $`\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md) supplied by the construction. For each $`y\in W`$, we write $`\varrho_V(y)`$ for the Heisenberg operator at $`y`$: the bounded complex-linear endomorphism of $`\mathcal S(V)`$ given by the [adelic Heisenberg representation](grh_heis_rep.md) $`\varrho_V`$ at $`y`$. Its action is

```math
(\varrho_V(y)c)(x)=\beta(y,x)\,c(x-y)\qquad(c\in\mathcal S(V),\ x\in W).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L96-L96)

```lean
/-- For an adelic vector y, the Heisenberg operator ϱ(y) on 𝒮(V): the bounded operator sending c
to x ↦ β(y,x)c(x−y). -/
abbrev ϱ := V.heisRep.ρ y
```
