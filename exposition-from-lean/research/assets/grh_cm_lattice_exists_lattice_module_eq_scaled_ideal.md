---
type: lemma
title: "A CM lattice as a scaled fractional ideal"
status: draft
source:
  kind: note
depends_on: [lib_cm_lattice_homothetic_to_ideal]
uses_definitions: [grh_scaled_ideal, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.exists_latticeModule_eq_scaledIdeal"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "230-234"
  statement_hash: "7aeb28162db3"
  proof_hash: "e42ec5c89b3d"
---

## Statement

Let $`d\in\mathbb N`$ be prime with $`d\equiv 7\pmod 8`$. Set $`K=\mathbb Q(i\sqrt d)\subset\mathbb C`$, let $`\mathcal O_K`$ be its ring of integers, and let $`\omega_d=(1+i\sqrt d)/2`$ be the complex quadratic generator. For every [CM lattice](../definitions/grh_cm_lattice.md) $`C`$ for $`d`$, write $`\Lambda`$ for its period lattice, regarded as an $`\mathcal O_K`$-module. Such a datum consists of a period pair and complex numbers $`t,a_1`$ satisfying $`g_2(\Lambda)=12\wp_\Lambda(t)^2-4`$, $`\mathcal O_K\Lambda\subseteq\Lambda`$, $`2t\in\Lambda`$, $`t\notin\Lambda`$, $`\omega_d t,\overline{\omega_d} t\notin\Lambda`$, and $`a_1^2=12\wp_\Lambda(t)`$. There exist $`u\in\mathbb C^\times`$ and an invertible fractional ideal $`\mathfrak a`$ of $`\mathcal O_K`$ in $`K`$ such that
```math
\Lambda=u\,\mathfrak a=\{ua:a\in\mathfrak a\}
```
as $`\mathcal O_K`$-submodules of $`\mathbb C`$, using the given embedding $`K\subset\mathbb C`$; here $`u\,\mathfrak a`$ is the [scaled ideal](../definitions/grh_scaled_ideal.md).

## Proof

This is [Lattices with CM by the maximal order are homothetic to fractional ideals](../library/silverman_advanced_topics/assets/lib_cm_lattice_homothetic_to_ideal.md), stated in the notation of this project.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L230-L234)

```lean
lemma CMLattice.exists_latticeModule_eq_scaledIdeal C : ∃ x, latticeModule C = scaledIdeal d x :=
  have ⟨m, n, h⟩ := mem_lattice.1 (C.5 quadGen_mem_quadInt C.ω₂_mem_lattice)
  ⟨(.mk0 _ (C.indep.ne_zero 0), .mk0 (spanFinset _ {1, ↑m / (⟨quadGen _, (c₀ d).1.2⟩ - ↑n)} id) (by
  simp)), by erw [← C.latticeModule.span_eq, span_span_of_tower]; simp [scaledIdeal, map_span,
    span_mul_span, image_pair]; grind [show quadGen d ≠ n by simp [quadGen, Complex.ext_iff, ne]]⟩
```
