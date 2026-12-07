---
type: lemma
title: "Complex Conjugation of the Quadratic Integer in the Cyclotomic Extension"
status: draft
source:
  kind: note
depends_on: [grh_star_sqrt_neg_d_in_e]
uses_definitions: [grh_c0_in_e, grh_tower_deg, grh_sqrt_neg_d_in_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.star_c₀InE"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "291-292"
  statement_hash: "3edce9bde678"
  proof_hash: "a9fd813807c7"
---

## Statement

Let $`P=(N_0,d)`$ be any parameter tuple with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, let $`K=\mathbb Q(i\sqrt d)`$ and let $`E=E(P,s)`$ be the cyclotomic extension of $`K`$ obtained by adjoining a primitive root of unity of order $`N_1(P,s)=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md) of $`s`$. Let $`c_0\in\mathcal O_E`$ [↗](../definitions/grh_c0_in_e.md) be the image of $`(1+i\sqrt d)/2\in\mathcal O_K`$ in $`\mathcal O_E`$. Then complex conjugation on $`\mathcal O_E`$ satisfies

```math
\overline{c_0}=1-c_0.
```

## Proof

Let $`u=\sqrt{-d}\in\mathcal O_E`$ [↗](../definitions/grh_sqrt_neg_d_in_e.md) be the image of $`i\sqrt d`$ in $`\mathcal O_E`$. The formula $`c_0=(1+i\sqrt d)/2`$ gives $`2c_0=1+u`$ after clearing the denominator in $`K`$ and applying the inclusion into $`E`$. Both sides are integral, so the equality holds in $`\mathcal O_E`$. By [the action of complex conjugation](grh_star_sqrt_neg_d_in_e.md) on $`\sqrt{-d}`$, we have $`\overline u=-u`$. The star on $`\mathcal O_E`$ is the ring involution induced by CM complex conjugation. It preserves addition and fixes $`1`$ and $`2`$, so

```math
2\overline{c_0}=\overline{2c_0}=1+\overline u=1-u=2-2c_0=2(1-c_0).
```

Since $`\mathcal O_E`$ is a subring of the characteristic-zero field $`E`$, multiplication by $`2`$ is injective. Cancelling $`2`$ gives $`\overline{c_0}=1-c_0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L291-L292)

```lean
lemma star_c₀InE P s :
  star (c₀InE P s) = 1 - P.c₀InE s := by grind [by simpa using @star_sqrtNegDInE P s]
```
