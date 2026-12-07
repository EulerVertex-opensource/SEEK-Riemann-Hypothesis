---
type: lemma
title: "Integrability and rapidity under integrated Fock moment bounds"
status: draft
source:
  kind: note
depends_on: [grh_weighted_norm_integral_le, grh_weighted_norm_zero, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_weighted_norm, grh_is_rapid_datum, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isRapidDatum_integral"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "67-69"
  statement_hash: "9218581ed39b"
  proof_hash: "1bb399aad7e6"
---

## Statement

Let $`\iota`$ be a finite index set and $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$ a sign assignment. Put $`W=\mathbb C^\iota`$ and let $`\mu_\iota=\pi^{-|\iota|}\,\mathrm{vol}`$ be normalized Lebesgue measure on $`W`$. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`\beta_\varepsilon(a,b)=\exp((b^*J_\varepsilon a-a^*J_\varepsilon b)/2)`$, and $`\varphi^\circ_\infty(z)=\exp(-\sum_{i\in\iota}|z_i|^2/2)`$, where $`*`$ denotes conjugate transpose. The [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the $`\mu_\iota`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying

```math
v(x)=\int_W v(z)\,\beta_\varepsilon(z,x)\varphi^\circ_\infty(x-z)\,d\mu_\iota(z)\qquad\text{for every }x\in W,
```

and carries the $`L^1(\mu_\iota)`$ norm. For $`N\in\mathbb N`$ let

```math
\|v\|_{(N)}=\int_W(1+\|z\|_\infty)^N|v(z)|\,d\mu_\iota(z)\in[0,\infty]
```

be the extended nonnegative [weighted norm](../definitions/grh_weighted_norm.md). Here $`\|\cdot\|_\infty`$ is the supremum norm, with value zero on the empty product. A Fock vector $`v`$ is [rapid](../definitions/grh_is_rapid_datum.md) if $`\|v\|_{(N)}<\infty`$ for every $`N\in\mathbb N`$.

Let $`Y`$ be a measurable space, let $`\nu`$ be an s-finite measure on $`Y`$ (a countable sum of finite measures), and let $`F\colon Y\to\mathcal F_\varepsilon`$. Assume that $`F`$ is $`\nu`$-almost everywhere strongly measurable and that, for every $`N\in\mathbb N`$,

```math
\int_Y\|F(y)\|_{(N)}\,d\nu(y)<\infty,
```

where these are extended nonnegative integrals. Then $`F`$ is integrable with respect to $`\nu`$, and its Bochner integral $`\int_Y F\,d\nu`$ is rapid.

## Proof

Because $`\iota`$ is finite, $`W=\mathbb C^\iota`$ with its product topology and Borel $`\sigma`$-algebra is a second-countable topological abelian group, and by definition the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$ is the vacuum model of $`(\beta_\varepsilon,\mu_\iota,\varphi^\circ_\infty)`$. By part 1 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md), $`\mathcal F_\varepsilon`$ is complete for its $`L^1(\mu_\iota)`$ norm, hence a Banach space. By [the zeroth weighted Fock norm equals the extended](grh_weighted_norm_zero.md) $`L^1`$ norm, $`\|F(y)\|_{(0)}=\|F(y)\|_{L^1}`$ in $`[0,\infty]`$ for every $`y\in Y`$. Therefore the hypothesis at $`N=0`$ yields $`\int_Y\|F(y)\|_{L^1}\,d\nu(y)<\infty`$; together with $`\nu`$-almost everywhere strong measurability of $`F`$ and completeness of $`\mathcal F_\varepsilon`$, this gives Bochner integrability of $`F`$ with respect to $`\nu`$, so $`\int_Y F\,d\nu\in\mathcal F_\varepsilon`$ exists. Finally, since $`\nu`$ is s-finite, for each $`N\in\mathbb N`$ the [weighted moment bound for a Fock-space Bochner integral](grh_weighted_norm_integral_le.md) gives $`\|\int_Y F\,d\nu\|_{(N)}\le\int_Y\|F(y)\|_{(N)}\,d\nu(y)<\infty`$, so $`\int_Y F\,d\nu`$ is rapid.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L67-L69)

```lean
lemma isRapidDatum_integral (hF : AEStronglyMeasurable F ν) (h : ∀ N, ∫⁻ y, weightedNorm N
  (F y) ∂ν ≠ ⊤) : Integrable F ν ∧ IsRapidDatum (integral ν F) := ⟨⟨hF, (h 0).lt_top.trans_eq'
  (by simp [weightedNorm_zero])⟩, (h · ∘ eq_top_mono (weightedNorm_integral_le _))⟩
```
