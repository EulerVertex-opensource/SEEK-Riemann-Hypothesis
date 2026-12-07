---
type: definition
title: "Chart condition for the field fixed by the image of a homomorphism"
status: draft
depends_on: [grh_fixes_theta_z, grh_lift_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.IsChartOf"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "168-168"
  statement_hash: "9b7752466796"
  proof_hash: "2be7691e603a"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\theta\colon A_{\inf}\to\mathcal O_{C_p}`$ be Fontaine’s map. Here $`A_{\inf}=W(\mathcal O_{C_p}^{\flat})`$, with $`W`$ denoting the $`p`$-typical Witt vector functor.

Let $`c`$ be a [chart](grh_lift_chart.md). Its data are a positive integer $`f`$, the associated coefficient ring $`W(\mathbb F_{p^f})`$ with $`\mathbb F_{p^f}=\{x\in\mathcal O_{C_p}^{\flat}:x^{p^f}=x\}`$, a $`W(\mathbb F_{p^f})`$-algebra homomorphism $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, a unit $`A(X)\in W(\mathbb F_{p^f})[[X]]^\times`$, an element $`\varpi^\flat\in\mathcal O_{C_p}^{\flat}`$, and a natural number $`e`$. The chart requires that $`z=\alpha(X)`$ be a nonunit, that $`z=[\varpi^\flat]`$ be the Teichmüller lift of $`\varpi^\flat`$, and that $`\alpha(X^eA(X)+p)`$ be associated to the designated element $`\xi\in A_{\inf}`$. Write $`\iota_f\colon W(\mathbb F_{p^f})\to A_{\inf}`$ for the coefficient algebra map.

For a group $`\Gamma`$ and a group homomorphism $`j\colon\Gamma\to G_p`$, we say that $`c`$ is a chart for $`j`$ if every $`g\in G_p`$ that [fixes](grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ pointwise and fixes $`\theta(z)`$ lies in $`j(\Gamma)`$, that is,

```math
\forall g\in G_p,\quad
\Bigl[\bigl(\forall a\in W(\mathbb F_{p^f}),\ g\cdot\iota_f(a)=\iota_f(a)\bigr)
\land g\cdot\theta(z)=\theta(z)\Bigr]
\ \Longrightarrow\ \exists\gamma\in\Gamma,\ j(\gamma)=g.
```

The first action is on $`A_{\inf}`$ and the second is on $`\mathcal O_{C_p}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L168-L168)

```lean
/-- The chart is a chart of the field fixed by j(Γ): every g in G_p fixing Λ and θ(z) lies
in the image of j. -/
def IsChartOf (j : Γ →* Gp p) := ∀ g, c.FixesThetaZ g → g ∈ j.range
```
