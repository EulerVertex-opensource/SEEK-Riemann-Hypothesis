---
type: definition
title: "Chosen adic basis index whose coordinate fixes the chart subalgebra"
status: draft
depends_on: [grh_lift_chart, grh_adic_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.oneIndex"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "239-239"
  statement_hash: "9830eafe458b"
  proof_hash: "c25aad5fc5c1"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime and $`c`$ a [chart](grh_lift_chart.md) with positive integer $`f`$ and chart map $`\alpha`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$, let $`S=\alpha(W(\mathbb F_{p^f})[[X]])\subseteq A_{\inf}`$ be the image subalgebra, and put $`\mathfrak m_S=(p,z)\subseteq S`$, where $`z=\alpha(X)`$ and $`W(\mathbb F_{p^f})`$ is the ring of Witt vectors of $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^{f}}=x\}`$. An adic basis of $`A_{\inf}`$ with a coordinate that fixes the chart subalgebra supplies an $`\mathfrak m_S`$-adic basis $`d`$ of the $`S`$-module $`A_{\inf}`$ and an index $`i`$ of $`d`$ such that

```math
\lambda_i(s)=s\qquad\text{for every }s\in S.
```

In this equality, $`s`$ on the left is viewed in $`A_{\inf}`$ via the inclusion, and the $`i`$-th coordinate $`\lambda_i\colon A_{\inf}\to S`$ of $`d`$ is $`S`$-linear. Let $`d=(b_i,\lambda_i)_{i\in J}`$ be the [chosen](grh_adic_basis.md) $`(p,z)`$-adic basis of $`A_{\inf}`$ over $`S`$ already selected for $`c`$ from this existence result, which supplies a witness $`\exists i\in J,\;\forall s\in S,\;\lambda_i(s)=s`$. We write $`i_0\in J`$ for an index chosen from that witness for this fixed $`d`$, so that $`\lambda_{i_0}(s)=s`$ for every $`s\in S`$ (equivalently, $`\lambda_{i_0}(1)=1`$, since $`S`$-linearity gives $`\lambda_{i_0}(s)=s\lambda_{i_0}(1)`$ for every $`s\in S`$).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L239-L239)

```lean
/-- For a chart, a chosen index i₀ of the chosen topological basis of A_inf over S whose
coordinate function A_inf → S is the identity on S. -/
def oneIndex := c.exists_adicBasis_coord_eq_self.choose_spec.choose
```
