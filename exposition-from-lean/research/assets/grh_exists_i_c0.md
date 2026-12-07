---
type: lemma
title: "Elements of square −1 and of conjugate trace 1 and norm 2 in a CM field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "StablyUnram.exists_i_c₀"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "235-243"
  statement_hash: "4cc9a0bbb14d"
  proof_hash: "a0eb8f71851a"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity (that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md)). Write $`\mathcal O_E`$ for its ring of integers and $`\overline{x}`$ for CM conjugation. There exist $`i,\omega\in\mathcal O_E`$ such that

```math
i^2=-1,\qquad \overline{i}=-i,\qquad \omega+\overline{\omega}=1,\qquad \omega\overline{\omega}=2.
```

## Proof

Let $`\zeta\in E`$ be a primitive $`5040`$th root of unity and put $`i=\zeta^{1260}`$, a primitive fourth root of unity, and $`\omega=(1+\delta)/2`$ with $`\delta=\sum_{k=1}^{6}\left(\frac k7\right)\zeta^{720k}`$ the quadratic Gauss sum, so that $`\delta^2=-7`$ and $`\omega`$ is a root of $`X^2-X+2`$, hence lies in $`\mathcal O_E`$. CM conjugation inverts roots of unity, so $`\overline i=i^{-1}=-i`$ and $`\overline\delta=\left(\frac{-1}{7}\right)\delta=-\delta`$. Therefore $`\omega+\overline\omega=1`$ and $`\omega\overline\omega=(1+7)/4=2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L235-L243)

```lean
/-- If the CM field E contains a primitive 5040-th root of unity, then O_E contains i with i² =
−1, ī = −i, and ω with ω + ω̄ = 1, ωω̄ = 2. -/
lemma StablyUnram.exists_i_c₀ [h : StablyUnram E] : ∃ i ω : 𝓞 E, i * i = -1 ∧ star i = -i ∧
  ω + star ω = 1 ∧ ω * star ω = 2 := have ⟨y, z⟩ : ∃ y, IsPrimitiveRoot y 28 :=
    ⟨_ ^ 180, h.1.choose_spec.toInteger_isPrimitiveRoot.pow (by simp) rfl⟩
  have g a := (z.pow_of_dvd (p := a) · · |>.geom_sum_eq_zero)
  ⟨y ^ 7, y ^ 2 - y ^ 4 - y ^ 8, by
  obtain := g 14, g 4, (congr($(IsCMField.unitsComplexConj_torsion E
    ⟨_, (z.isUnit_unit (by simp)).isOfFinOrder nofun⟩).1 * y) : star y * y = _)
  simp [Finset.sum_range_succ] at *
  grind⟩
```
