---
type: definition
title: "Adelic unitary group G = G_∞ × G_f for signs s"
status: draft
depends_on: [grh_g_inf_2, lib_unitary_group_hermitian_adelic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "119-119"
  statement_hash: "c2c935bf8f27"
  proof_hash: "dd36a77eb87c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field; complex conjugation on $`E`$ induces an involution on the finite adeles $`\mathbb A_{E,f}`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times`$ a sign vector. We write $`G=G(E,s)`$ for the product group $`G_\infty\times G_f`$, where the two factors are as follows.

1. $`G_\infty=G_\infty(E,s)`$ is the [archimedean unitary group](grh_g_inf_2.md), the group of functions from the set $`V_E^\infty`$ of infinite places of $`E`$ to $`U(J_s)`$. Here the indefinite unitary group $`U(J_s)`$ is the subgroup of $`\mathrm{GL}_n(\mathbb C)`$ of the $`g`$ with $`g^* J_s g=J_s`$, where $`J_s`$ is the diagonal sign matrix $`\mathrm{diag}(s)`$ and $`g^*`$ is the conjugate transpose.

2. $`G_f=G_f(E,n)`$ is the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`U(1)`$, the subgroup of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ of the $`g`$ with $`g^*\cdot 1\cdot g=1`$, that is, $`g^*g=1`$, where the involution on $`\mathbb A_{E,f}`$ is the one built from conjugation on $`E`$. The group $`G_f`$ carries a topology, for which it is a Polish space and second countable, and a measurable structure, together with the relevant actions. It does not depend on $`s`$.

The group structure on $`G`$ is the product structure, with pointwise multiplication on the function factor $`G_\infty`$. Each $`U(J_s)`$ has the subspace topology from $`\mathrm{GL}_n(\mathbb C)`$, and $`G_f`$ has the subspace topology from $`\mathrm{GL}_n(\mathbb A_{E,f})`$. For each coefficient ring $`R\in\{\mathbb C,\mathbb A_{E,f}\}`$, the topology on $`\mathrm{GL}_n(R)`$ is induced by $`g\mapsto(g,g^{-1})`$ into two copies of $`M_n(R)`$ with the entrywise product topology. The topology on $`G_\infty`$ is the product topology over the infinite places of $`E`$, and $`G=G_\infty\times G_f`$ has the product topology of these two factors.

## Relation to the standard definition

Let $`F`$ be the maximal totally real subfield of $`E`$. In the notation of [Unitary group of a Hermitian form over a CM field, its real and adelic points, and its integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the factors are $`G_\infty=U(J_s)(F\otimes_{\mathbb Q}\mathbb R)`$ and $`G_f=U(I_n)(\mathbb A_{F,f})`$, the real points of the unitary group of the Hermitian matrix $`J_s=\mathrm{diag}(s)\in\mathrm{GL}_n(E)`$ and the finite adelic points of that of $`I_n`$. When every $`s(i)=1`$, the same Hermitian matrix $`I_n`$ defines both factors. For general $`s`$, the definition specifies the forms at the infinite and finite places separately.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L119-L119)

```lean
/-- The adelic unitary group G = G_∞ × G_f for signs s at the infinite places and the identity
matrix at the finite places. -/
abbrev G := GInf E s × Gf E n
```
