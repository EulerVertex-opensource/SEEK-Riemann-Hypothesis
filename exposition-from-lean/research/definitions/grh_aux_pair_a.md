---
type: definition
title: "Auxiliary character determined by the negative signs"
status: draft
depends_on: [grh_aut_char, grh_upsilon_u1, grh_cm_type_2, grh_weil_data, grh_aux_pair_2, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AuxPair.a"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "134-134"
  statement_hash: "3c9266989e45"
  proof_hash: "89e08d8a9708"
uses_definitions: [grh_neg_count]
---

## Statement

Let $`E`$ be a [CM number field equipped with a choice of complex embedding for each infinite place](grh_cm_type_2.md) and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$, let $`r,n`$ be finite sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. We write $`a=a_O`$ for the character obtained by raising the distinguished character $`\upsilon_{U(1)}`$, the [restriction of the splitting character to the norm-one ideles](grh_upsilon_u1.md), to the number of negative entries of the signs $`\varepsilon_O`$ of $`O`$.

With $`\varepsilon_O:r\to\mathbb Z^\times`$ and $`\#\varepsilon_O^{-1}(-1)`$ the number of indices with sign $`-1`$, define
```math
\#\varepsilon_O^{-1}(-1)=\#\{i\in r:\varepsilon_O(i)=-1\}\in\mathbb N,
\qquad a_O=\upsilon_{U(1)}^{\#\varepsilon_O^{-1}(-1)}\in\widehat{[U(1)]}.
```
Here $`\widehat{[U(1)]}`$ consists of the [continuous multiplicative characters](grh_aut_char.md) from
```math
U(\mathbb A_E)=\{x\in\mathbb A_E:x^*x=1\text{ and }xx^*=1\}
```
to the complex unit circle that equal $`1`$ whenever the underlying adele lies in the image of the [diagonal embedding](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$. The character $`\upsilon_{U(1)}`$ is the composition of the supplied character $`\upsilon`$ with the map regarding a unitary adele as an invertible adele. Powers are pointwise natural-number powers: for every $`x\in U(\mathbb A_E)`$,
```math
a_O(x)=\bigl(\upsilon_{U(1)}(x)\bigr)^{\#\varepsilon_O^{-1}(-1)}.
```
In particular, if there are no negative entries, $`a_O`$ is the constant character $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L134-L134)

```lean
abbrev a : AutChar E := upsilonU1 ^ negCount O.signs
```
