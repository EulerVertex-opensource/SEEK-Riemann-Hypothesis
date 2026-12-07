---
type: definition
title: "Level modulus attached to the data and a tame character"
status: draft
depends_on: [grh_data_level_places, grh_data_tame_char, grh_chosen_place, grh_data_chosen, grh_level_modulus, grh_modulus_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.𝔪"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "46-46"
  statement_hash: "632948d614e9"
  proof_hash: "aa0fea83df29"
uses_definitions: []
---

## Statement

Let $`P`$ be parameters, $`D`$ admissible data for $`P`$ with CM field $`E`$, $`\vartheta`$ a [tame character](grh_data_tame_char.md) of $`D`$ with finite set of places $`Q_\vartheta`$, $`c\in\mathbb N`$ an exponent, and $`b\in\{\mathrm{true},\mathrm{false}\}`$ a flag with default value $`\mathrm{true}`$. We write $`\mathfrak m_{\mathsf P_\vartheta}(c,b)`$ for the level modulus formed from the chosen places with exponent $`c`$, including the places of $`\vartheta`$ precisely when $`b`$ is true, and $`\mathfrak m_{\mathsf P_\vartheta}(c)=\mathfrak m_{\mathsf P_\vartheta}(c,\mathrm{true})`$.

Set
```math
M=\prod_{(i,w)\in\bigsqcup_{i}\mathcal P_i}\mathfrak p_{w},\qquad
\mathfrak q_\vartheta=\prod_{w\in Q_\vartheta}\mathfrak p_w,
```
where $`\mathcal P_i`$ is the set of [chosen places above](grh_chosen_place.md) $`g_i`$, $`(i,w)\mapsto w`$ is the [projection to the underlying finite place](grh_data_chosen.md), and $`\mathfrak p_w`$ is the prime ideal of the finite place $`w`$. The definition is the [level modulus](grh_level_modulus.md) of the [level places](grh_data_level_places.md) $`\mathsf P_\vartheta`$, a [modulus](grh_modulus_2.md) of $`E`$:
```math
\mathfrak m_{\mathsf P_\vartheta}(c,b)
=\mathfrak m_S(c,b)\quad\text{with }S=\mathsf P_\vartheta,
```
whose underlying ideal is
```math
M^c\cdot
\begin{cases}
\mathfrak q_\vartheta,&b=\mathrm{true},\\
1,&b=\mathrm{false}.
\end{cases}
```
Products and powers are ideal operations; empty products and zeroth powers are the unit ideal. In particular, $`c=0`$ is allowed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L46-L46)

```lean
abbrev 𝔪 c (b := true) := (D.levelPlaces ϑ).levelModulus c b
```
