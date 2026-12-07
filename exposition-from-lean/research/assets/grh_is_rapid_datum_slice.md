---
type: lemma
title: "Mixed-model slices preserve rapid Fock data"
status: draft
source:
  kind: note
depends_on: [grh_exists_weighted_norm_slice_le]
uses_definitions: [grh_mixed_model, grh_is_rapid_datum, grh_fock_space, grh_weighted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "MixedModel.isRapidDatum_slice"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "160-162"
  statement_hash: "0db9bf5de392"
  proof_hash: "d4533bc631c7"
---

## Statement

Let $`\iota`$, $`\iota'`$ and $`p`$ be finite index sets, with sign maps $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$ and $`\varepsilon\colon\iota\to\mathbb Z^\times`$. Fix a [mixed Schrödinger–Fock model](../definitions/grh_mixed_model.md) $`h\in\mathrm{Mix}_p(\varepsilon',\varepsilon)`$ and a point $`a\in\mathbb C^p`$. Write $`v[a]=S_h(a)v`$ for the value of the slice map of $`h`$ at $`a`$, from the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_{\varepsilon'}`$ to $`\mathcal F_\varepsilon`$. For a Fock vector $`u`$ with coordinate index set $`J`$, define its [weighted norms](../definitions/grh_weighted_norm.md) by the extended nonnegative integral

```math
\|u\|_{(N)}=\int_{\mathbb C^J}(1+\|y\|_\infty)^N |u(y)|\,\mathrm d\mu_J(y),\qquad N\in\mathbb N,
```

where $`\mu_J`$ is Lebesgue measure scaled by $`\pi^{-|J|}`$. For every $`v\in\mathcal F_{\varepsilon'}`$, if $`\|v\|_{(N)}<\infty`$ for every $`N\in\mathbb N`$, then $`\|v[a]\|_{(N)}<\infty`$ for every $`N\in\mathbb N`$.

## Proof

By the [uniform weighted moment bound for mixed Fock slices](./grh_exists_weighted_norm_slice_le.md), taken with weight exponent $`0`$ in the slice variable, there is a finite constant $`C`$ with $`\|v[a]\|_{(N)}\le C\|v\|_{(N)}`$ for every $`a`$ and $`v`$. The right-hand side is finite by hypothesis.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L160-L162)

```lean
/-- In a mixed model, if all weighted norms mom_N(v) are finite, then so are those of v[a] for
every point a. -/
lemma MixedModel.isRapidDatum_slice (h : MixedModel ε' ε p) a {v} (_ : IsRapidDatum v) :
    IsRapidDatum (h.slice a v) :=
  (by grind [h.exists_weightedNorm_slice_le · 0, IsRapidDatum, mul_ne_top])
```
