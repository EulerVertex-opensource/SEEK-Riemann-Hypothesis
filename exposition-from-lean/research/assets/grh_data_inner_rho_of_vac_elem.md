---
type: lemma
title: "The vacuum matrix coefficient of an adelic Heisenberg translation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_data, grh_space_2, grh_u1d4ae, grh_data_inner, grh_vac_elem, grh_space_u3f1, grh_vacuum_fn, grh_adelic_sum]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.dataInner_rho_of_vacElem"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "203-204"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign vector, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$. Let $`\mathcal S(V)`$ be its [vacuum model](../definitions/grh_u1d4ae.md), with [inner product](../definitions/grh_data_inner.md) $`\langle\cdot,\cdot\rangle_V`$ (conjugate-linear in the first variable), [vacuum element](../definitions/grh_vac_elem.md) $`\varphi^\circ_V`$ and [Heisenberg operators](../definitions/grh_space_u3f1.md) $`\varrho_V(y)`$. Then for every $`y\in\mathbb A_E^n`$,

```math
\langle\varphi^\circ_V,\varrho_V(y)\varphi^\circ_V\rangle_V=\varphi^\circ_{\mathbb A}(y),
```

where $`\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](../definitions/grh_vacuum_fn.md).

## Proof

Write $`e=\varphi^\circ_{\mathbb A}`$, $`\beta`$ for the bicharacter of $`\mathsf H_{\mathbb A,s}`$ and $`\mu=\mu_{\mathbb A}`$; the function $`e`$ is a vacuum for $`(\beta,\mu)`$, so it is real-valued and even. Since $`\beta`$ is multiplicative in each variable with $`\beta(z,z)=1`$, one has $`\beta(x,y)\beta(y,x)=\beta(x+y,x+y)=1`$, and with $`|\beta|=1`$ this gives $`\beta(y,x)=\overline{\beta(x,y)}`$. By the definitions of the [inner product](../definitions/grh_data_inner.md) and of the [Heisenberg operators](../definitions/grh_space_u3f1.md),

```math
\langle\varphi^\circ_V,\varrho_V(y)\varphi^\circ_V\rangle_V=\int\overline{e(x)}\,\beta(y,x)\,e(x-y)\,d\mu(x)=\overline{\int e(x)\,\beta(x,y)\,e(y-x)\,d\mu(x)}.
```

The last integral is $`e(y)`$ by the reproducing identity of the [vacuum element](../definitions/grh_vac_elem.md) at the point $`y`$, and $`\overline{e(y)}=e(y)`$.

## Formalization

```lean
lemma dataInner_rho_of_vacElem : V.dataInner V.vacElem (V.ϱ y V.vacElem) = vacuumFn y :=
```
