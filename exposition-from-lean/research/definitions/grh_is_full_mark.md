---
type: definition
title: "Full marking of a finite set of places"
status: draft
depends_on: [grh_is_marked, grh_tops, grh_data_2, grh_is_served, grh_is_short_prime, grh_ceil_log_m]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsFullMark"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "85-86"
  statement_hash: "f8c23d82a2d1"
  proof_hash: "aeae53170e82"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, a natural prime $`p`$, and a choice of ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Write $`E`$ for the cyclotomic field over $`K=\mathbb Q(i\sqrt{d})`$ at the exponent $`s`$ of $`D`$, where $`d`$ is the prime of $`P`$. Let $`\Lambda`$ be a finite set of finite places of $`E`$, viewed as nonzero prime ideals of $`\mathcal O_E`$. Write $`\overline{\mathfrak l}`$ for the complex-conjugate prime of $`\mathfrak l`$.

The set $`\mathrm{Tops}`$ of [infinite places with trivial class modulo](grh_tops.md) $`N_0`$ consists of the infinite places of $`E`$ whose class in $`(\mathbb Z/N_1\mathbb Z)^\times`$, with $`N_1=N_1(s)`$, reduces to $`1`$ modulo $`N_0`$. For an infinite place $`\tau`$, let $`\Phi_\tau\colon E\hookrightarrow\mathbb C`$ be its chosen embedding over $`K`$. The induced finite place $`\mathfrak P_\tau`$ is the prime above $`p`$ given by

```math
\mathfrak P_\tau=\{a\in\mathcal O_E:\lVert\iota_p(\Phi_\tau(a))\rVert_p<1\}.
```

We say that $`\Lambda`$ is fully marked if $`\Lambda`$ is [marked](grh_is_marked.md) and satisfies a covering condition. Being marked consists of four conditions.

1. For every $`\mathfrak l\in\Lambda`$, one has $`\overline{\mathfrak l}\notin\Lambda`$.
2. If $`\Lambda`$ is nonempty, then $`p`$ is [served](grh_is_served.md) for $`D`$. This means that $`\chi_K(p)=-1`$, that $`p`$ is not [short](grh_is_short_prime.md) for $`D`$, and that $`o_0(p)`$, the order of $`-p`$ modulo $`N_0`$ in the served condition, is odd and at most the [ceiling logarithm](grh_ceil_log_m.md) $`r_p`$.
3. For every $`\mathfrak l\in\Lambda`$, there exists $`\tau\in\mathrm{Tops}`$ with $`\mathfrak P_\tau=\mathfrak l`$.
4. The prime $`p`$ satisfies $`p< x_1`$ and $`\chi_K(p)\ne 1`$, where $`x_1`$ is the auxiliary real scale of $`D`$ and $`\chi_K`$ is the quadratic character of $`K`$.

The covering condition requires that for every $`\tau\in\mathrm{Tops}`$, either $`\mathfrak P_\tau\in\Lambda`$ or $`\overline{\mathfrak P_\tau}\in\Lambda`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L85-L86)

```lean
/-- Λ satisfies `Data.IsMarked` and, for each top τ, contains the prime of E above p induced
by τ or its conjugate. -/
structure Data.IsFullMark extends D.IsMarked Λ where
  cover : ∀ τ ∈ D.tops, inducedPlace τ ∈ Λ ∨ star (inducedPlace τ) ∈ Λ
```
