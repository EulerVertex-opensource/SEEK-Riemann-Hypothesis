---
type: definition
title: "The chosen primitive root of unity in the ring of integers"
status: draft
depends_on: [grh_parameters_2, grh_parameters_e, grh_parameters_zeta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.zetaInt"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "260-260"
  statement_hash: "ad6ba51c18d0"
  proof_hash: "1dfb5c6d549a"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) with natural numbers $`N_0,d`$ such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, set $`c=\lfloor\log_3 s\rfloor+5`$ if $`s\ge 1`$ and $`c=5`$ if $`s=0`$. Put $`N_1=N_0\,3^c2^s`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, and let $`E=K(\zeta_{N_1})`$ be the [cyclotomic extension](grh_parameters_e.md) of $`K`$. Let $`\zeta`$ be the [chosen primitive](grh_parameters_zeta.md) $`N_1`$-th root of unity in $`E`$; [it is a primitive root of unity](../assets/grh_is_primitive_root_zeta.md). We write $`\zeta\in\mathcal O_E`$ for the element of the ring of integers of $`E`$ that this primitivity provides for $`\zeta`$: the chosen root, regarded as an element of $`\mathcal O_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L260-L260)

```lean
/-- The chosen primitive N₁-th root of unity of E, regarded as an element of the ring of
integers of E. -/
abbrev zetaInt P s := (@isPrimitiveRoot_zeta P s).toInteger
```
