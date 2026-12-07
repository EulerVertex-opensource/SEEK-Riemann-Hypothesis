---
type: lemma
title: "Equality of the theta functional and the raw theta functional"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_theta, grh_raw_theta, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.theta_eq_rawTheta"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "121-121"
  statement_hash: "2e9ff2e076f0"
  proof_hash: "d97743b9d97f"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type (a chosen complex embedding inducing each infinite place) and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a Hermitian space with its specified adelic frame for $`E`$, $`n`$ and $`s`$. Write $`\mathcal S(V)`$ for the Banach space given by the adelic Heisenberg vacuum model for $`E`$ and $`s`$, and write $`\varrho_V(y)`$ for the Heisenberg operator on $`\mathcal S(V)`$ indexed by $`y\in\mathbb A_E^n`$. The functional $`\theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0)`$ satisfies

```math
\theta_V=\theta^{\mathrm{raw}}_V
```

as continuous $`\mathbb C`$-linear maps from $`\mathcal S(V)`$ to $`\mathbb C`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md).

## Proof

A Heisenberg representation acts as the identity at $`0`$, so $`\theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0)=\theta^{\mathrm{raw}}_V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L121-L121)

```lean
/-- The theta functional θ of V equals the functional `Space.rawTheta`, that is, composing the
latter with the Heisenberg operator ϱ(0) changes nothing. -/
lemma theta_eq_rawTheta : V.θ = V.rawTheta := by ext; simp [θ]
```
