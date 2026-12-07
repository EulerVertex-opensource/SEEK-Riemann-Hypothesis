---
type: definition
title: "Unit lift of an element, defaulting to the identity"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "unitOrOne"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "74-74"
  statement_hash: "b98c32a87bcb"
  proof_hash: "5331f444dc17"
---

## Statement

For a monoid $`A`$ and an element $`c \in A`$, we write $`\mathrm{unit}(c)`$ for the element of the unit group $`A^\times`$ that lifts $`c`$ when $`c`$ is a unit, and for the identity of $`A^\times`$ otherwise.

```math
\mathrm{unit} : A \to A^\times, \qquad
\mathrm{unit}(c) =
\begin{cases}
u_c & \text{if } c \text{ is a unit},\\
1_{A^\times} & \text{otherwise,}
\end{cases}
```

where, when $`c`$ is a unit, $`u_c \in A^\times`$ is the unit whose image in $`A`$ is $`c`$. Here $`c`$ is a unit when there is $`u \in A^\times`$ whose image in $`A`$ is $`c`$. The unit $`u_c`$ is uniquely determined by this condition, because the map $`A^\times \to A`$ is injective.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L74-L74)

```lean
def unitOrOne (c : A) := if h : IsUnit c then h.unit else 1
```
