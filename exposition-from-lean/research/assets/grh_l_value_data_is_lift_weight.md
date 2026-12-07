---
type: lemma
title: "The lift-weight condition for the auxiliary pair attached to L-value data"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_l_value_data, grh_l_value_data_aux_pair, grh_aux_pair_kappa, grh_is_lift_weight, grh_fits_ranks]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "LValueData.isLiftWeight"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "117-118"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, and let $`\mathcal X`$ be a [level, jet, and character datum](../definitions/grh_l_value_data.md) over $`E`$ indexed by $`n`$. Write $`N=|n|`$ and $`d(\tau)\in\mathbb N`$ for the jet degree of $`\mathcal X`$ at each infinite place $`\tau`$. Let $`\kappa_O`$ be the [column multiplicity function](../definitions/grh_aux_pair_kappa.md) of the [auxiliary pair](../definitions/grh_l_value_data_aux_pair.md) $`O=O_{\mathcal X}`$. Then $`(\kappa_O,-d,0)`$ is a [lift weight](../definitions/grh_is_lift_weight.md) from the one-point set $`\{*\}`$ to $`n`$. Explicitly: at every infinite place $`\tau`$ one has $`1\le N`$ and $`\kappa_O(\tau,h)=0`$ for every $`h\in\mathbb N`$ with $`1< h< N`$; moreover $`1< N`$; and at every infinite place $`\tau`$ one has $`0=-d(\tau)+\kappa_O(\tau,1)`$ in $`\mathbb Z`$.

## Proof

By the definition of the [auxiliary pair](../definitions/grh_l_value_data_aux_pair.md), $`k^+_O(\tau,h)`$ equals $`d(\tau)`$ for $`h=1`$ and $`0`$ otherwise, and $`k^-_O\equiv0`$. Hence the [column multiplicity function](../definitions/grh_aux_pair_kappa.md) is $`\kappa_O(\tau,h)=k^+_O(\tau,h)`$, which is $`d(\tau)`$ at $`h=1`$ and zero at every other height. We check the three conditions for a [lift weight](../definitions/grh_is_lift_weight.md) from $`\{*\}`$, of cardinality $`1`$, to $`n`$. The datum $`\mathcal X`$ requires $`1< N`$, which gives $`1\le N`$ and the strict inequality. For $`1< h< N`$ we have $`h\ne1`$, so $`\kappa_O(\tau,h)=0`$. Finally $`-d(\tau)+\kappa_O(\tau,1)=-d(\tau)+d(\tau)=0`$ for every $`\tau`$.

## Formalization

```lean
lemma LValueData.isLiftWeight : IsLiftWeight Unit n X.auxPair.κ
  (-X.jetDeg ·) 0
```
