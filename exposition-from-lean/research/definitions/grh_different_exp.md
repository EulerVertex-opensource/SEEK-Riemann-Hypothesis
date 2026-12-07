---
type: definition
title: "Different exponent of a Kummer chart"
status: draft
depends_on: [grh_kummer_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.differentExp"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "162-162"
  statement_hash: "f5d3064cea26"
  proof_hash: "a2f2854b8e00"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](grh_kummer_chart.md) for this group and homomorphism. Write $`e\in\mathbb N`$ for the exponent in the series $`X^e A(X)+p`$ of the underlying chart, where $`A(X)`$ is its chosen unit power series. We write $`\delta_k`$ for the different exponent of $`k`$, the natural number

```math
\delta_k=\begin{cases}
0 & \text{if }e=1,\\
v_p(e)+1 & \text{if }e\ne 1.
\end{cases}
```

For $`e>0`$, $`v_p(e)`$ is the largest $`r\in\mathbb N`$ such that $`p^r\mid e`$. The valuation uses the convention $`v_p(0)=0`$, so the formula assigns $`1`$ when $`e=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L162-L162)

```lean
/-- The number d = 0 if the index e of the chart is 1, and d = v_p(e) + 1 otherwise. -/
def Lift.KummerChart.differentExp := if k.e = 1 then 0 else padicValNat p k.e + 1
```
