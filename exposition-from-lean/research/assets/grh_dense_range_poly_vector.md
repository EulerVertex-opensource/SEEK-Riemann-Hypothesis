---
type: lemma
title: "Density of Polynomial–Gaussian Vectors in the Mixed Fock Space"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_hom_ext, grh_exists_tendsto_weighted_norm, grh_is_rapid_datum_vac_vector, grh_weighted_norm_real_heis_op_le, grh_weighted_norm_zero, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_poly_vector, grh_fock_space, grh_hol_coord, grh_vac_vector, grh_real_heis_op, grh_weighted_norm, grh_is_rapid_datum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "denseRange_polyVector"
  module: "Lib.Weil.Fock.FockHarmonicCoeff"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockHarmonicCoeff.lean"
  lines: "70-75"
  statement_hash: "d97608ca89e1"
  proof_hash: "159e99e17a2c"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon:\iota\to\mathbb Z^\times=\{1,-1\}`$ be any sign assignment. Put $`W=\mathbb C^\iota`$ and let $`\mu_\iota=\pi^{-|\iota|}\mathrm{vol}`$, where $`\mathrm{vol}`$ is Lebesgue measure on $`W`$. Let $`\varphi^\circ_\infty(x)=\exp(-\tfrac12\sum_{i\in\iota}|x_i|^2)`$ be the Gaussian vacuum and write $`D_\varepsilon`$ for the diagonal matrix with entries $`\varepsilon_i`$. The bicharacter is $`\beta(x,y)=\exp\bigl((y^*D_\varepsilon x-x^*D_\varepsilon y)/2\bigr)`$, where $`*`$ denotes conjugate transpose. Let $`\mathcal F_\varepsilon`$ be the [Fock space](../definitions/grh_fock_space.md) of $`\mu_\iota`$-integrable functions $`v:W\to\mathbb C`$ satisfying the pointwise identity

```math
v(x)=\int_W v(y)\,\beta(y,x)\,\varphi^\circ_\infty(x-y)\,d\mu_\iota(y)\qquad(x\in W),
```

with the $`L^1(\mu_\iota)`$ norm. Let $`\zeta_\varepsilon`$ be the [holomorphic coordinate map](../definitions/grh_hol_coord.md), so that $`\zeta_\varepsilon(x)_i=\overline{x_i}`$ if $`\varepsilon_i=1`$ and $`\zeta_\varepsilon(x)_i=x_i`$ if $`\varepsilon_i=-1`$. Then the vectors $`v_P(x)=P(\zeta_\varepsilon(x))\varphi^\circ_\infty(x)`$, as $`P`$ ranges over all complex polynomials in the variables indexed by $`\iota`$, are dense in $`\mathcal F_\varepsilon`$ in that norm.

## Proof

The [polynomial vector map](../definitions/grh_poly_vector.md) $`v:P\mapsto v_P`$ is complex linear, so its range is a linear subspace. Let $`V`$ be its closure in $`\mathcal F_\varepsilon`$. We first show that $`V`$ contains every Heisenberg translate of the [vacuum vector](../definitions/grh_vac_vector.md) $`\varphi^\circ_\varepsilon`$, the element of $`\mathcal F_\varepsilon`$ with underlying function $`\varphi^\circ_\infty`$. For $`y\in W`$, let $`\varrho_\varepsilon(y)`$ be the [Heisenberg translation operator](../definitions/grh_real_heis_op.md) at $`y`$, so that $`(\varrho_\varepsilon(y)u)(x)=\beta(y,x)u(x-y)`$. For $`N\in\mathbb N`$, let

```math
\|u\|_{(N)}=\int_W (1+\|x\|_\infty)^N|u(x)|\,d\mu_\iota(x)\in[0,\infty]
```

be the [weighted norm](../definitions/grh_weighted_norm.md). By the [finiteness of all weighted norms of the Fock vacuum](grh_is_rapid_datum_vac_vector.md), $`\|\varphi^\circ_\varepsilon\|_{(N)}<\infty`$ for every $`N`$. Fix $`y\in W`$. The [weighted norm bound for Heisenberg translations](grh_weighted_norm_real_heis_op_le.md) gives

```math
\|\varrho_\varepsilon(y)\varphi^\circ_\varepsilon\|_{(N)}\le (1+\|y\|_\infty)^N \|\varphi^\circ_\varepsilon\|_{(N)}<\infty\qquad(N\in\mathbb N),
```

since $`y`$ has finite norm. Thus $`\varrho_\varepsilon(y)\varphi^\circ_\varepsilon`$ is [rapid](../definitions/grh_is_rapid_datum.md). By [polynomial approximation in every weighted Fock norm](grh_exists_tendsto_weighted_norm.md), there is a sequence of polynomials $`(P_n)_{n\in\mathbb N}`$ for which $`\|\varrho_\varepsilon(y)\varphi^\circ_\varepsilon-v_{P_n}\|_{(N)}\to 0`$ for every $`N`$. At $`N=0`$, the [identification of the zeroth weighted norm with the extended](grh_weighted_norm_zero.md) $`L^1`$ norm identifies the weighted quantity with the extended norm associated to the $`L^1(\mu_\iota)`$ norm. Convergence of these extended norms to zero implies convergence in the ordinary norm, since for every real $`\delta>0`$ the extended norm is eventually less than $`\delta`$. Hence $`v_{P_n}\to \varrho_\varepsilon(y)\varphi^\circ_\varepsilon`$ in $`\mathcal F_\varepsilon`$. Every $`v_{P_n}`$ lies in the range, so $`\varrho_\varepsilon(y)\varphi^\circ_\varepsilon\in V`$.

Because $`\iota`$ is finite, $`W=\mathbb C^\iota`$ with the product topology and Borel $`\sigma`$-algebra is a second-countable topological abelian group, $`\mu_\iota`$ is an additive Haar measure on $`W`$, and $`\varphi^\circ_\infty`$ is a vacuum for the Heisenberg structure defined by $`\beta`$. By part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md), the vacuum model $`\mathcal F_\varepsilon`$ is complete for its $`L^1(\mu_\iota)`$ norm, hence a complex Banach space. Since $`V`$ is a closed linear subspace, the quotient $`\mathcal F_\varepsilon/V`$ with its quotient norm is a complex Banach space. Its canonical continuous complex-linear map $`q:\mathcal F_\varepsilon\to\mathcal F_\varepsilon/V`$ has kernel $`V`$. For every $`y\in W`$ we have $`q(\varrho_\varepsilon(y)\varphi^\circ_\varepsilon)=0`$ by the preceding argument. The [extensionality theorem for bounded linear maps on the reproducing space](grh_is_vacuum_hom_ext.md) says that two continuous complex-linear maps from the vacuum model into a complex Banach space agree if their values agree on all Heisenberg translates of the vacuum. Here the model uses the Haar measure $`\mu_\iota`$ and the vacuum $`\varphi^\circ_\infty`$, and $`\varrho_\varepsilon(y)\varphi^\circ_\varepsilon`$ is precisely the translate of the vacuum vector in that theorem. Applying it to $`q`$ and the zero map gives $`q=0`$. Therefore $`V=\ker q=\mathcal F_\varepsilon`$, which proves density.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockHarmonicCoeff.lean#L70-L75)

```lean
/-- The vectors v_P = P(ζ)·exp(−|x|²/2), P a complex polynomial, are dense in the Fock space 𝓕. -/
lemma denseRange_polyVector : DenseRange (polyVector ε) := let V := (polyVector ε).range.closure
  have := V.2; (V.ker_mkQ.le congr($((hom_ext fun _ ↦
    V.ker_mkQ.ge ((exists_tendsto_weightedNorm fun _ ↦ ENNReal.mul_ne_top (by simp)
    (isRapidDatum_vacVector _) ∘ eq_top_mono (weightedNorm_realHeisOp_le ..)).elim fun _ h ↦
  mem_closure_of_tendsto (by simpa [weightedNorm_zero, enorm_sub_rev,
    tendsto_iff_enorm_sub_tendsto_zero] using h 0) (by simp)) : V.mkQL = 0)) ·))
```
