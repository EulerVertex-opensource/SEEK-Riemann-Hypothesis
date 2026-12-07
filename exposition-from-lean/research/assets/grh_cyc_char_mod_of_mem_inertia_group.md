---
type: lemma
title: "Triviality of the cyclotomic character modulo N on inertia when N is a valuation unit"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_inertia_group, grh_cyc_char_mod, grh_is_frob_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycCharMod_of_mem_inertiaGroup"
  module: "Lib.ClassField.Places.CyclotomicCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/CyclotomicCharacter.lean"
  lines: "84-85"
---

## Statement

Let $`\Omega`$ be an algebraically closed field of characteristic $`0`$, let $`\Gamma`$ act on $`\Omega`$ by ring automorphisms, let $`A`$ be a valuation subring of $`\Omega`$, and let $`N > 0`$ be a natural number with $`v_A(N) = 1`$. If $`\sigma \in`$ $`\mathrm{inertiaGroup}(\Gamma, A)`$ [↗](../definitions/grh_inertia_group.md), then $`\mathrm{cycCharMod}_N`$ [↗](../definitions/grh_cyc_char_mod.md)$`(\sigma) = 1`$.

## Proof

Write $`v_A`$ for the valuation of $`A`$, so the hypothesis is $`v_A(N) = 1`$, meaning $`N`$ is a unit in $`A`$ (hence nonzero in the residue field of $`A`$). By definition of the [inertia group](../definitions/grh_inertia_group.md), $`\sigma`$ is a [Frobenius element](../definitions/grh_is_frob_2.md) of exponent $`q = 1`$ at $`A`$, so $`\sigma`$ stabilizes $`A`$ and acts trivially on the residue field of $`A`$.

Let $`\zeta \in \Omega`$ be any $`N`$-th root of unity ($`\zeta^N = 1`$). Then $`v_A(\zeta)^N = v_A(1) = 1`$, so $`v_A(\zeta) = 1`$ and $`\zeta \in A^\times`$; similarly $`\sigma(\zeta)^N = \sigma(\zeta^N) = 1`$, so $`\sigma(\zeta) \in A^\times`$. Set $`u = \sigma(\zeta)/\zeta \in A^\times`$. Then $`u^N = 1`$, and since $`\sigma`$ acts trivially on the residue field of $`A`$, $`u`$ reduces to $`1`$ in the residue field of $`A`$. If $`u \neq 1`$, then $`0 = u^N - 1 = (u - 1)(1 + u + \cdots + u^{N-1})`$ forces $`1 + u + \cdots + u^{N-1} = 0`$ in $`A`$. Reducing modulo the maximal ideal of $`A`$ gives $`N = 0`$ in the residue field, contradicting $`v_A(N) = 1`$. Hence $`u = 1`$, i.e., $`\sigma(\zeta) = \zeta`$ for every $`N`$-th root of unity $`\zeta`$.

Since $`\Omega`$ is algebraically closed of characteristic $`0`$ and $`N > 0`$, $`\Omega`$ contains a primitive $`N`$-th root of unity $`\zeta_N`$. Evaluating at $`\zeta_N`$ gives $`\sigma(\zeta_N) = \zeta_N^1`$, whence $`\mathrm{cycCharMod}_N(\sigma) = 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/CyclotomicCharacter.lean#L84-L85)

```lean
lemma cycCharMod_of_mem_inertiaGroup : σ ∈ inertiaGroup Γ A → A N = 1 → cycCharMod Ω N σ = 1 :=
  (·.mem_ker_cycCharMod_iff · |>.2 rfl)
```
