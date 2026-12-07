---
type: definition
title: "Frobenius iterates of the chart element E"
status: draft
depends_on: [grh_chart_phi, grh_chart_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.frobE"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "259-259"
  statement_hash: "28180cb13e97"
  proof_hash: "39da33d60321"
---

## Statement

Let $`p`$ be a prime and $`c`$ a chart for $`p`$. Write $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_{\mathbf C_p}/p`$ and $`A_{\inf}=W(\mathcal O^\flat)`$, where $`W`$ denotes the $`p`$-typical Witt vectors and $`\mathcal O_{\mathbf C_p}`$ is the ring of integers of $`\mathbf C_p`$. The chart specifies a positive integer $`f`$, the coefficient ring $`W(\mathbb F_{p^f})`$ of $`p`$-typical Witt vectors of $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$, and a $`W(\mathbb F_{p^f})`$-algebra map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$. It also specifies a unit $`U\in W(\mathbb F_{p^f})[[X]]^\times`$, an element $`u\in\mathcal O^\flat`$, and an exponent $`e\in\mathbb N`$ with zero allowed. It requires $`\alpha(X)=[u]`$ to be a nonunit, where $`[u]`$ is the Teichmüller lift, and requires $`\alpha(X^eU+p)`$ to differ from the distinguished element $`\xi\in A_{\inf}`$ by multiplication by a unit of $`A_{\inf}`$. Here $`U`$ in the series denotes its underlying element and $`p`$ is the constant series $`p`$.

Let $`S=\mathrm{im}(\alpha)`$ as a $`W(\mathbb F_{p^f})`$-subalgebra of $`A_{\inf}`$, write also $`\alpha\colon W(\mathbb F_{p^f})[[X]]\xrightarrow{\sim} S`$ for the chart map with codomain restricted to its image, and put $`z=\alpha(X)`$. The [chart element](grh_chart_e.md) is $`E=z^e\alpha(U)+p\in S`$. Let $`\varphi\colon S\to S`$ be the [Frobenius on the image of the chart](grh_chart_phi.md), the restriction of the Witt-vector endomorphism induced by $`x\mapsto x^p`$ on $`\mathcal O^\flat`$. For each $`n\in\mathbb N`$, we write $`\varphi^n(E)`$ for the $`n`$-th Frobenius iterate of the chart element:

```math
\varphi^n(E)=\varphi^{\circ n}(E)=\varphi^{\circ n}\bigl(z^e\alpha(U)+p\bigr)\in S.
```

The power denotes iteration under composition, with $`\varphi^{\circ 0}=\mathrm{id}_S`$ and hence $`\varphi^0(E)=E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L259-L259)

```lean
/-- The element φ^n(E) of S, the image of E under the n-th power of the Frobenius φ of S. -/
def frobE n := (c.φ ^ n) c.E
```
