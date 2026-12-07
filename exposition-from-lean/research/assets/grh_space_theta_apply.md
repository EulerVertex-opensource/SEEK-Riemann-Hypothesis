---
type: lemma
title: "The theta functional evaluates the theta coefficient at zero"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_theta, grh_raw_theta, grh_space_u3f1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.θ_apply"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "161-161"
  statement_hash: "02feb49a2e7f"
  proof_hash: "5356066aa637"
---

## Statement

Let $`E`$ be a CM field with a CM type and Weil data, let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a Hermitian space with a chosen adelic point for $`E`$, $`n`$ and $`s`$. For each $`f\in\mathcal S(V)`$, define its theta coefficient by $`F_f(a)=\theta^{\mathrm{raw}}_V(\varrho_V(a)f)`$ for $`a\in\mathbb A_E^n`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md) and $`\varrho_V(a)`$ is the [Heisenberg operator](../definitions/grh_space_u3f1.md). Then the [theta functional](../definitions/grh_space_theta.md) satisfies $`\theta_V(f)=F_f(0)`$.

## Proof

By definition, $`\theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0)`$. Applying this composition to $`f`$ gives $`\theta^{\mathrm{raw}}_V(\varrho_V(0)f)=F_f(0)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L161-L161)

```lean
lemma θ_apply : V.θ f = f 0 := rfl
```
