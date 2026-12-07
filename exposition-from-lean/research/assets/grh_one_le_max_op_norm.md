---
type: lemma
title: "Lower bound for the maximum archimedean operator norm"
status: draft
source:
  kind: note
depends_on: [grh_sign_matrix_mul_self]
uses_definitions: [grh_max_op_norm, grh_g_inf_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "one_le_maxOpNorm"
  module: "New.Rows.SparseThetaSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/SparseThetaSum.lean"
  lines: "21-22"
---

## Statement

Let $`E`$ be a number field, $`n`$ a nonempty finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign function, and $`h\in G_\infty(E,s)`$ an element of the [archimedean unitary group](../definitions/grh_g_inf_2.md). Then the [maximum archimedean operator norm](../definitions/grh_max_op_norm.md) satisfies
```math
1 \le \mathrm{maxOpNorm}(h).
```

## Proof

Choose an infinite place $`v`$ of $`E`$, put $`A=h(v)`$, and write $`J=\mathrm{diag}(s)`$. The diagonal entries of $`J`$ are real, so $`J^*=J`$. Since $`s`$ assigns a sign to each element of the finite set $`n`$, the [diagonal sign matrix squares to the identity](grh_sign_matrix_mul_self.md). Thus $`J`$ is unitary for the Euclidean norm. From $`A^*JA=J`$ and $`J^2=I`$ we get $`A^{-1}=JA^*J`$. Multiplication on either side by a unitary matrix preserves the $`L^2`$-operator norm, as does taking the adjoint, so $`\|A^{-1}\|_{\mathrm{op}}=\|A\|_{\mathrm{op}}`$. Since $`n`$ is nonempty, $`\|I\|_{\mathrm{op}}=1`$, and submultiplicativity gives
```math
1=\|A^{-1}A\|_{\mathrm{op}}\le \|A^{-1}\|_{\mathrm{op}}\,\|A\|_{\mathrm{op}}=\|A\|_{\mathrm{op}}^2.
```
Taking square roots gives $`1\le \|A\|_{\mathrm{op}}`$. The maximum over all infinite places is at least this component norm, so $`1\le \mathrm{maxOpNorm}(h)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/SparseThetaSum.lean#L21-L22)

```lean
@[bound] lemma one_le_maxOpNorm (h : GInf E s) : 1 ≤ maxOpNorm h :=
  (norm_le_pi_norm _ Classical.ofNonempty).trans' (U.one_le_norm _)
```
