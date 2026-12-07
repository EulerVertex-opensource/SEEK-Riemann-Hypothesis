---
type: definition
title: "The unit in the Witt ring associated with an iterated Frobenius image of the chart element"
status: draft
depends_on: [grh_kummer_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.frobEUnit"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "114-114"
  statement_hash: "21430c9f8e6d"
  proof_hash: "9374303c4549"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$, with underlying chart $`c`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$, where $`\mathcal O^\flat`$ is the tilt of the ring of integers of $`\mathbb C_p`$, and put $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$. Let $`\iota:A_{\inf}\to W(C^\flat)`$ be the algebra map induced by the inclusion $`\mathcal O^\flat\hookrightarrow C^\flat`$. Here $`W`$ denotes the ring of $`p`$-typical Witt vectors.

For the chart map $`\alpha:W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, put $`S=\mathrm{im}(\alpha)`$, $`z=\alpha(X)\in S`$, and $`E=\alpha(X^e A(X)+p)=z^e A(z)+p\in S`$, where $`e`$ and the unit series $`A(X)`$ are chart data and $`W(\mathbb F_{p^f})`$ is the ring of Witt vectors of $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$ for the chart's positive integer $`f`$. Let $`\varphi:S\to S`$ be the restriction of the Witt-vector Frobenius on $`A_{\inf}`$.

For every $`a\in\mathbb N`$, we write $`\varphi^a(E)\in W(C^\flat)^\times`$ also for the unit with value

```math
\iota\bigl(\varphi^a(E)\bigr),
```

where $`\varphi^a(E)`$ is viewed in $`A_{\inf}`$ via $`S\subseteq A_{\inf}`$, and $`\varphi^0`$ is the identity on $`S`$. Its inverse is the unique $`v_a\in W(C^\flat)`$ satisfying $`\iota(\varphi^a(E))\,v_a=1=v_a\,\iota(\varphi^a(E))`$. That $`\iota(\varphi^a(E))`$ is a unit follows from the invertibility of images of Witt vectors indivisible by $`p`$, using that $`p\nmid\varphi^a(E)`$ in $`A_{\inf}`$ [↗](../assets/grh_p_not_dvd_frob_e.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L114-L114)

```lean
/-- The image in W(C^♭) of the element φ^a(E) of A_inf attached to the Kummer chart, as a unit; it
is invertible because p does not divide φ^a(E). -/
def frobEUnit := (isUnit_WittCFlat_of_not_p_dvd (p_not_dvd_frobE a)).unit
```
