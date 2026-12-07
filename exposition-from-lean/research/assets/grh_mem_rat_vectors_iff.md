---
type: lemma
title: "Rational vectors in an adelic frame"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_rat_vectors, grh_to_adele_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.mem_ratVectors_iff"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "180-181"
  statement_hash: "933365073e2a"
  proof_hash: "b89a69bc3d08"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a chosen complex embedding inducing that place. Write $`\mathbb A_E`$ for its adele ring and $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) defined using those choices. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`J`$ is a matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^*\iota(J)x`$ is the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$, with matrix $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. Here $`x^*`$ is the conjugate transpose, and $`\iota`$ acts on matrices and vectors entrywise. For every $`y\in\mathbb A_E^n`$, one has

```math
y\in R_V\quad\Longleftrightarrow\quad xy\in\iota(E^n),
```

where $`R_V`$ is the [subgroup of rational vectors](../definitions/grh_space_rat_vectors.md) of $`V`$, the image of $`a\mapsto x^{-1}\iota(a)`$ on $`E^n`$, and $`\iota(E^n)`$ is the subgroup of rational adelic vectors, the image of $`a\mapsto\iota(a)`$ on $`E^n`$.

## Proof

For $`a\in E^n`$, $`x^{-1}\iota(a)=y`$ holds if and only if $`\iota(a)=xy`$, because $`x`$ is invertible. The same $`a`$ therefore witnesses both memberships.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L180-L181)

```lean
lemma mem_ratVectors_iff {y} : y ∈ V.ratVectors ↔ V.x *ᵥ y ∈ _root_.ratVectors E n :=
  exists_congr fun _ ↦ inv_smul_eq_iff (g := V.x)
```
