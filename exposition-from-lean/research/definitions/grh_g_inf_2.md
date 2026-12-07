---
type: definition
title: "Archimedean unitary group $G_\\infty$ for a sign vector $s$"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic]
uses_definitions: [grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "GInf"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "115-115"
  statement_hash: "762d026dc7b5"
  proof_hash: "08568dd201f7"
---

## Statement

$`G_\infty`$ is the product, over the infinite places of $`E`$, of one copy of the complex unitary group $`U(\mathrm{diag}(s))`$.

**Scope and conventions.** $`E`$ is a field. $`n`$ is a finite index set. $`s : n \to \mathbb{Z}^\times`$ is a sign vector, where $`\mathbb{Z}^\times=\{\pm1\}`$.

Let $`S=\mathrm{diag}(s)\in M_n(\mathbb{C})`$ be the diagonal matrix with entries $`S_{ii}=s(i)`$ viewed in $`\mathbb{C}`$. Let

```math
U(S)=\{\,g\in \mathrm{GL}_n(\mathbb{C}) : g^{H} S\, g = S\,\},
```

where $`g^H`$ is the conjugate transpose with respect to complex conjugation. Here $`U(J)`$ is the subgroup of $`\mathrm{GL}_n(R)`$ with $`g^H J g = J`$, taken with $`R=\mathbb{C}`$ and $`J=S`$. Then the indefinite unitary group of the sign vector $`s`$ is $`U(S)`$.

**Definition.** Let $`V_E^\infty`$ be the set of infinite places of $`E`$. Each such place is an absolute value $`w`$ on $`E`$ of the form $`|\varphi(\cdot)|`$ for some ring homomorphism $`\varphi:E\to\mathbb{C}`$. We write $`G_\infty`$ for the group

```math
G_\infty := U(S)^{V_E^\infty}
```

of all functions from the infinite places of $`E`$ to $`U(S)`$. This is the group $`\prod_{w\mid\infty}U(S)`$ with componentwise structure.

## Relation to the standard definition

When $`E`$ is a CM field with maximal totally real subfield $`F`$, $`G_\infty`$ is the group $`U(S)(F\otimes_{\mathbb Q}\mathbb R)=\prod_{w\mid\infty}U(S_w)`$ of real points of the unitary group of the Hermitian matrix $`S=\mathrm{diag}(s)\in\mathrm{GL}_n(E)`$ in [Unitary group of a Hermitian form over a CM field, its real and adelic points, and its integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Its image $`S_w`$ at every infinite place $`w`$ is $`\mathrm{diag}(s)`$, so every factor is $`U(S)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L115-L115)

```lean
abbrev GInf := InfinitePlace E → USign s
```
