---
type: lemma
title: "The global Artin map on a finite idele supported at one place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_artin_map_2, grh_artin_at, grh_is_pro_galois]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "artinMap_locIdele"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "162-163"
  statement_hash: "d77b3beb3eeb"
  proof_hash: "c3f3878d8982"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms, making $`\Gamma`$ a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, and $`\Gamma`$ is a compact, totally disconnected topological group in which the stabilizer of each element of $`\Omega`$ is open.

For every finite place $`v`$ of $`K`$ and every $`x\in K_v^\times`$, let $`[x]_v\in\mathbb A_{K,f}^\times`$ be the finite idele with component $`x`$ at $`v`$ and component $`1`$ at every other finite place. Here $`K_v`$ is the completion of $`K`$ at $`v`$. Write $`\mathrm{Art}`$ for the [global Artin map](../definitions/grh_artin_map_2.md) on finite ideles and $`\mathrm{Art}_v`$ for the [local Artin homomorphism](../definitions/grh_artin_at.md): the local Artin map at the chosen place of $`\Omega`$ over $`v`$, followed by the map induced by inclusion of its decomposition group into $`\Gamma`$. Then in the topological abelianization $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$,

```math
\mathrm{Art}([x]_v)=\mathrm{Art}_v(x).
```

## Proof

Let $`\chi`$ be a continuous character of $`\Gamma`$ with values in $`\mathbb Q/\mathbb Z`$. By the product formula, $`\chi`$ evaluated at $`\mathrm{Art}([x]_v)`$ is the product over the finite places $`w`$ of $`\chi`$ evaluated at $`\mathrm{Art}_w`$ of the $`w`$-component of $`[x]_v`$. Only the factor at $`v`$ can be nontrivial, since the idele is $`1`$ at every $`w\ne v`$, and that factor is $`\chi(\mathrm{Art}_v(x))`$. Continuous characters separate the points of $`\Gamma^{\mathrm{ab}}`$, so the two elements agree.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L162-L163)

```lean
/-- The global Artin map sends the idele with the single component x at v to the local Artin
symbol Art_v x. -/
@[simp] lemma artinMap_locIdele v x : artinMap Γ (locIdele v x) = artinAt Γ v x :=
  abelianization_ext (by simp_all [finprod_eq_single _ v])
```
