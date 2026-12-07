---
type: lemma
title: "A finite adele is integral outside every sufficiently large finite set of places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_af, grh_fin_place, grh_integral_off]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Filling.eventually_mem_integralOff"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "52-53"
---

## Statement

Let $`E`$ be a CM field equipped with a [CM type structure](../definitions/grh_cm_type_2.md) choosing, for each infinite place $`w`$ of $`E`$, a complex embedding $`E\to\mathbb C`$ inducing $`w`$. For each $`a`$ in the [finite adele ring](../definitions/grh_af.md) $`\mathbb A_{E,f}`$, there exists a finite set $`T_0`$ of [finite places](../definitions/grh_fin_place.md) of $`E`$ such that $`a`$ is [integral off](../definitions/grh_integral_off.md) $`T`$ for every finite set $`T`$ of finite places containing $`T_0`$.

## Proof

Take $`T_0`$ to be the set of finite places at which the component of $`a`$ is nonintegral. The restricted product condition makes this set finite. For every finite set $`T \supseteq T_0`$, each component of $`a`$ at a finite place outside $`T`$ is integral, so $`a \in \mathrm{integralOff}(T)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L52-L53)

```lean
lemma eventually_mem_integralOff (a : 𝔸f E) : ∀ᶠ T in .atTop, a ∈ integralOff T :=
  Filter.eventually_atTop.2 ⟨a.2.toFinset, by simp [integralOff, compl_subset_comm]; tauto⟩
```
