---
type: lemma
title: "Complex conjugation of the weighted principal-minor product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weight_minors, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "conj_weightMinors"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "25-26"
  statement_hash: "2057d62fae1b"
  proof_hash: "8d6d9a49f03b"
---

## Statement

Let $`I`$ be a finite index type, let $`w:I\to\mathbb Z`$, and let $`X\in\mathbb C^{I\times I}`$. For $`t\in\mathbb Z`$, put $`I_t=\{i\in I:w(i)\ge t\}`$ and set $`D_t(X)=\det X`$ if $`t\le 0`$ and $`D_t(X)=1`$ if $`t>0`$. The [weight minors](../definitions/grh_weight_minors.md) of $`X`$ are

```math
m_w(X)=\prod_{t\in\mathbb Z}^{\mathrm f}\frac{\det X[I_t,I_t]}{D_t(X)}.
```

Here the empty principal minor has determinant $`1`$, complex division by zero is defined to be $`0`$, and the finite product over $`\mathbb Z`$ multiplies the factors different from $`1`$ when there are finitely many of them and equals $`1`$ otherwise. Then, with $`X^*=\overline X^{\,\mathsf T}`$,

```math
\overline{m_w(X)}=m_w(X^*).
```

## Proof

Complex conjugation is a field automorphism with $`\overline0=0`$, so it preserves quotients (including the convention that division by zero gives $`0`$, item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md)). It also satisfies $`\overline{\det Y}=\det(Y^*)`$ and $`(X^*)[I_t,I_t]=(X[I_t,I_t])^*`$. Hence it sends the factor of $`m_w(X)`$ at $`t`$ to the factor of $`m_w(X^*)`$ at $`t`$. Since a factor equals $`1`$ exactly when its conjugate does, the two products have the same set $`S`$ of indices $`t\in\mathbb Z`$ at which the factor differs from $`1`$. If $`S`$ is finite, both products reduce to ordinary finite products over $`S`$, and conjugation commutes with multiplication over $`S`$ because it is multiplicative and sends each factor of $`m_w(X)`$ to the corresponding factor of $`m_w(X^*)`$. If $`S`$ is infinite (for instance when $`\det X=0`$, where every $`t\le 0`$ gives factor $`0`$ by the division-by-zero convention), both weight-minor products equal $`1`$ by the stated finite-product convention, and $`\overline 1=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L25-L26)

```lean
lemma conj_weightMinors : conj (weightMinors w x) = weightMinors w xᴴ :=
  conjAe.map_finprod _ ▸ by simp [weightMinors, apply_ite]
```
