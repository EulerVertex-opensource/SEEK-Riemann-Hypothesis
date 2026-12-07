---
type: definition
title: "Chosen lift of a family of residue matrices"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_is_conj_apart, grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "liftResidue"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "189-189"
  statement_hash: "1337df080039"
  proof_hash: "1ca8c540f5d2"
uses_definitions: []
---

## Statement

For a finite family $`\mathbf w`$ of distinct finite places, none conjugate to another or itself, and a family $`s`$ of residue matrices, we write $`\widetilde s_{\mathbf w}`$ for a chosen element of the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0(E,n)`$ with the prescribed reductions $`s`$ and with identity local component outside those places and their conjugates.

Let $`E`$ be a CM number field, let $`n`$ and $`\iota`$ be finite sets, and let $`\mathbf w=(w_i)_{i\in\iota}`$ be a family of finite places of $`E`$, that is, a map $`\iota\to\Sigma_f`$, such that the places $`w_i`$ are [conjugate-apart](grh_is_conj_apart.md): $`\mathbf w`$ is injective and $`\overline{w_i}\ne w_j`$ for every $`i,j\in\iota`$. For each family
```math
s\in\prod_{i\in\iota}\mathrm{GL}_{n}(k_{w_i}),
```
where $`k_{w_i}`$ is the residue field at $`w_i`$, define $`\widetilde s_{\mathbf w}\in K_0(E,n)`$ to be a chosen witness $`k`$ of
```math
\exists k\in K_0(E,n),\qquad
k\in G_{f,\{w_i:i\in\iota\}}
\quad\text{and}\quad
\mathrm{red}_{\mathbf w}(k)=s.
```
Here $`K_0(E,n)`$ is a subgroup of $`G_f(E,n)`$, and $`k`$ is regarded as an element of $`G_f(E,n)`$ in the support condition. The notation in this definition is the [subgroup of elements supported on a set of places and its conjugate](grh_supported_on.md) and the simultaneous reduction at the family $`\mathbf w`$:
```math
G_{f,S}
=
\bigcap_{\substack{v\in\Sigma_f\\v\notin S\,\land\,\bar v\notin S}}
\ker(g\mapsto g_v),
\qquad
\mathrm{red}_{\mathbf w}(k)
=\bigl(\mathrm{red}_{w_i}(k)\bigr)_{i\in\iota},
```
where $`g\mapsto g_v`$ is the component at $`v`$ and $`\mathrm{red}_{w_i}`$ is reduction modulo $`w_i`$. Thus the support condition requires $`k_v=1`$ whenever both $`v`$ and $`\bar v`$ lie outside $`\{w_i:i\in\iota\}`$. Existence of the chosen witness is supplied by the lifting of residue matrices to integral unitary adeles with prescribed support; the definition specifies a choice, without asserting uniqueness. The matrices are indexed by $`n\times n`$, and neither finite set is assumed nonempty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L189-L189)

```lean
@[local grind] noncomputable def liftResidue := (exists_reduceFamily_eq s).choose
```
