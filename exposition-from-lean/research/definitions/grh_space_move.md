---
type: definition
title: "Transport of a unitary space by a group element"
status: draft
depends_on: [grh_space_2, grh_to_unitary, grh_cm_type_2, grh_std_form_2, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Space.move"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "225-225"
  statement_hash: "124f81019876"
  proof_hash: "c459fa7e1f0c"
uses_definitions: []
---

## Statement

For $`g\in G(E,s)`$ and a [Hermitian space with an adelic point](grh_space_2.md) $`V`$, the translate of $`V`$ by $`g`$, denoted $`V\cdot g`$, is the space with the same Gram matrix $`J_V`$ and with the point $`x_V`$ replaced by the product $`x_Vg`$, where $`g`$ is viewed as an adelic unitary matrix.

**Scope and conventions.** $`E`$ is a field with a [CM type](grh_cm_type_2.md). $`n`$ is a finite index set, $`s : n \to \mathbb{Z}^\times`$ is a sign function, and $`\mathbb{A}_E`$ denotes the adeles of $`E`$. The notation $`x^{H}`$ is the conjugate transpose on adelic matrices. The matrix $`J_{s,\mathbb A}`$ is the [standard adelic sign form](grh_std_form_2.md) attached to $`s`$.

A space $`V`$ of signs $`s`$ is a pair $`(J_V,x_V)`$ with $`J_V\in M_n(E)`$ and $`x_V\in \mathrm{GL}_n(\mathbb{A}_E)`$ such that

```math
x_V^{H}\,J_V\,x_V=J_{s,\mathbb A},
```

where $`J_V`$ is mapped into the adeles by the [diagonal embedding](grh_to_adele_2.md).

Under the [identification](grh_to_unitary.md) of $`G(E,s)`$ with the adelic unitary group $`U(J_{s,\mathbb A})`$, the element $`g`$ has an underlying matrix, again written $`g`$, which lies in $`\mathrm{GL}_n(\mathbb{A}_E)`$ and satisfies

```math
g^{H}\,J_{s,\mathbb A}\,g=J_{s,\mathbb A}.
```

The definition is

```math
V\cdot g:=(J_V,\;x_V g),
```

where $`V=(J_V,x_V)`$, and the Gram condition of $`V\cdot g`$ is obtained from the Gram identity for a product of invertible matrices applied to the Gram condition of $`V`$ and the unitarity of $`g`$. It reads

```math
(x_Vg)^{H}J_V(x_Vg)=J_{s,\mathbb A}.
```

The [Gram matrix identity for a product](../assets/grh_gram_mul_of_gram_eq.md) is applied with $`J=J_V`$, $`J'=J''=J_{s,\mathbb A}`$, $`x=x_V`$ and $`y=g`$. It shows that $`V\cdot g`$ is again a space of signs $`s`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L225-L225)

```lean
def move (g : G E s) : Space E n s := ⟨_, _, gram_mul_of_gram_eq V.3 g.toUnitary.2⟩
```
