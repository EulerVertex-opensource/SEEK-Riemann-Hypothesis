---
type: definition
title: "Standard spaces"
status: draft
depends_on: [grh_cm_type_2, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Space.IsStd"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "22-24"
  statement_hash: "e58c64153619"
  proof_hash: "8f2ad737ba6f"
uses_definitions: []
---

## Statement

A space is standard if all its signs are positive and its adelic point is the identity.

Let $`E`$ be a CM number field with a [CM type](grh_cm_type_2.md), let $`n`$ be a finite index set, and let $`s:n\to\mathbb Z^\times`$. Let $`V=(J,x_V)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for these data. Thus $`J\in M_n(E)`$ and $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$ satisfy
```math
x_V^{\mathrm H}\,\iota(J)\,x_V=J_{s,\mathbb A},
```
where $`\iota`$ embeds $`E`$ diagonally into its adele ring and acts entrywise on $`J`$. The matrix $`J_{s,\mathbb A}`$ equals $`\mathrm{diag}(s)`$ at every infinite place and $`I_n`$ at every finite place. We say that $`V`$ is standard if both of the following hold:
```math
s=1,
\qquad
x_V=1.
```
Here the first $`1`$ is the constant function $`i\mapsto 1`$ in $`n\to\mathbb Z^\times`$, and the second is the identity element of $`\mathrm{GL}_n(\mathbb A_E)`$. Equivalently,
```math
V\text{ is standard}
\quad\Longleftrightarrow\quad
\bigl(\forall i\in n,\ s(i)=1\bigr)\ \land\ x_V=I_n.
```
No nonemptiness assumption on $`n`$ and no [Weil datum](grh_weil_data.md) on $`E`$ is required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L22-L24)

```lean
class Space.IsStd where
  signs_eq_one : s = 1
  point_eq_one : V.x = 1
```
