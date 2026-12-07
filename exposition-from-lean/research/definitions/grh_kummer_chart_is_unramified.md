---
type: definition
title: "Unramified Kummer chart"
status: draft
depends_on: [grh_different_exp, grh_kummer_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.IsUnramified"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "165-165"
  statement_hash: "25ed4feeddb4"
  proof_hash: "dd300d90f7e6"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](grh_kummer_chart.md) for $`\Gamma`$. Write $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$ for the underlying chart map, where $`f`$ is the chart’s positive integer and $`A_{\inf}=W(\mathcal O^\flat)`$. In the image subalgebra $`S_k=\mathrm{im}(\alpha)`$, put $`z_k=\alpha(X)`$ and $`E_k=\alpha(X^{e_k}A(X)+p)`$, where $`e_k\in\mathbb N`$ is the chart index and $`A(X)\in W(\mathbb F_{p^f})[[X]]^\times`$ is its specified unit series. The natural number $`\delta_k`$ is the [different exponent](grh_different_exp.md) of $`k`$:

```math
\delta_k=\begin{cases}
0 & \text{if } e_k=1,\\
v_p(e_k)+1 & \text{otherwise},
\end{cases}
```

where $`v_p(e_k)`$ is the exponent of $`p`$ in $`e_k`$, with $`v_p(0)=0`$. We say that $`k`$ is unramified if all three conditions hold:

```math
E_k=z_k+p\quad\text{in }S_k,\qquad e_k=1,\qquad \delta_k=0.
```

In the equality in $`S_k`$, $`p`$ denotes the image of the natural number $`p`$ in that ring.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L165-L165)

```lean
/-- The Kummer chart is unramified: E = z + p, the index e is 1, and d = 0. -/
def Lift.KummerChart.IsUnramified := k.E = k.z + p ∧ k.e = 1 ∧ differentExp = 0
```
