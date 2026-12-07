---
type: definition
title: "Standard Fock dual pair with sign 1 and variables indexed by R × C"
status: draft
depends_on: [grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "FockDualPair.std"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "29-29"
  statement_hash: "31de88a321e8"
  proof_hash: "3ea0615a62b9"
---

## Statement

The standard Fock dual pair is the [Fock dual pair](grh_fock_dual_pair.md) with sign $`1`$, integers $`\gamma`$ and $`\gamma'+|R|`$, and variables indexed by $`R\times C`$ itself.

**Scope.** $`R`$ and $`C`$ are sets, $`R`$ is finite, and $`|R|`$ is its cardinality. Let $`\varepsilon : R\to\mathbb{Z}^\times`$ and $`\varepsilon' : C\to\mathbb{Z}^\times`$ be sign vectors, where $`\mathbb{Z}^\times=\{\pm1\}`$. The set $`C`$ may be arbitrary.

**Definition.** For integers $`\gamma,\gamma'\in\mathbb{Z}`$, we write $`T^{\mathrm{std}}_{\gamma,\gamma'}`$ for the Fock dual pair

```math
T^{\mathrm{std}}_{\gamma,\gamma'} \;:=\; \bigl(1,\ \gamma,\ \gamma'+|R|,\ \mathrm{id}_{R\times C}\bigr)
```

for the sign vectors $`(\varepsilon,\varepsilon')`$, with variables indexed by $`R\times C`$.

A Fock dual pair $`T=(\sigma,\gamma,\gamma',v_T)`$ consists of a sign $`\sigma\in\mathbb{Z}^\times`$, integers $`\gamma,\gamma'\in\mathbb{Z}`$ and a bijection $`v_T\colon R\times C\to\iota`$ onto the index set $`\iota`$ of the variables. Here $`\iota=R\times C`$ and $`v_T`$ is the identity, so the variable of row $`r`$ and column $`c`$ is $`X_{rc}`$ itself.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L29-L29)

```lean
abbrev FockDualPair.std γ γ' := (⟨1, γ, γ' + card R, .refl _⟩ : FockDualPair ε ε' _)
```
