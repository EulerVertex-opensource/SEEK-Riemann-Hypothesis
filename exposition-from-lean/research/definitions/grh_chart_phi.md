---
type: definition
title: "Frobenius on the image of a chart"
status: draft
depends_on: [grh_chart_s, grh_lift_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.φ"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "251-256"
  statement_hash: "d2ef58bf73c2"
  proof_hash: "644dc5012488"
---

## Statement

Let $`p`$ be a prime natural number and let $`c`$ be a [chart](grh_lift_chart.md). Write $`O^\flat=\varprojlim_{x\mapsto x^p}O_C/pO_C`$, where $`O_C`$ is the ring of integers of $`C_p`$, and set $`A_{\inf}=W(O^\flat)`$, using $`p`$-typical Witt vectors. The chart specifies a positive integer $`f`$ and a $`W(\mathbb F_{p^f})`$-algebra map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, where $`W(\mathbb F_{p^f})`$ is the ring of $`p`$-typical Witt vectors of $`\mathbb F_{p^f}=\{u\in O^\flat:u^{p^f}=u\}`$. Its remaining data are a unit $`U\in W(\mathbb F_{p^f})[[X]]^\times`$, an element $`\varpi^\flat\in O^\flat`$, and an integer $`e\in\mathbb N`$. By the chart axioms, $`\alpha(X)=[\varpi^\flat]`$ is a nonunit and $`\alpha(X^eU+p)`$ differs from $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$ by multiplication by a unit of $`A_{\inf}`$, where $`\varepsilon^{1/p}\in O^\flat`$ is the chosen cyclotomic root from that definition.

Set $`S=\mathrm{im}(\alpha)\subseteq A_{\inf}`$, the [image subalgebra](grh_chart_s.md), and let $`\iota\colon S\hookrightarrow A_{\inf}`$ be the inclusion. Let $`\varphi`$ be the Frobenius endomorphism of $`A_{\inf}`$ induced on Witt vectors by $`u\mapsto u^p`$ on $`O^\flat`$. This is the action of $`(\varphi,1)`$ in $`\varphi^{\mathbb N}\times G_p`$, with $`G_p`$ the absolute Galois group of $`\mathbb Q_p`$. We write $`\varphi|_S\colon S\to S`$, or simply $`\varphi`$ when no confusion arises, for the unital ring endomorphism given by

```math
\varphi|_S(s)=\varphi(\iota(s))\in S\qquad(s\in S).
```

The codomain restriction is possible because $`\varphi(\iota(s))\in\mathrm{im}(\alpha)`$. This membership follows from range membership by successive approximation, applied to $`F\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, $`F(G)=\alpha\bigl(G(X^p)\bigr)`$, the composite of $`\alpha`$ with the substitution $`X\mapsto X^p`$. It uses adic completeness of $`A_{\inf}`$ at $`(F(X))`$ and the chart decomposition of each $`s`$ as a scalar plus $`\alpha(X)`$ times another element of $`S`$. Under $`\varphi`$, the scalar remains in the image of $`W(\mathbb F_{p^f})`$, and $`\alpha(X)`$ maps to $`F(X)=\alpha(X)^p`$. The zero, one, addition, and multiplication laws are inherited from the composite $`\varphi\circ\iota`$ by codomain restriction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L251-L256)

```lean
/-- For a chart, the ring endomorphism of S obtained by restricting the Frobenius φ of A_inf. -/
def φ : c.S →+* c.S :=
  (frobEnd.comp c.S.val.1).codRestrict _ (let F := c.seriesMap.comp (expand p out)
  have := isAdicComplete_span_singleton (a := F X) (by simp [F, c.4])
  (⟨_, mem_range_of_approx F.toAddMonoidHom (F.toSemilinearMap.2 X) _ (c.exists_z_dvd_sub_const ·
  |>.rec fun a ⟨t, e⟩ ↦ (a.exists_smul_algebraMap_eq _).imp' C fun _ _ ↦ ⟨t, by
  simpa [F, e, C_eq_algebraMap, z, seriesMap_X]⟩) · |>.choose_spec⟩))
```
