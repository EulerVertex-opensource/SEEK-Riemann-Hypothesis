---
type: lemma
title: "A prime congruent to one modulo $N_1(s)d$ does not divide $N_1(s)d$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_n1, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.not_dvd_N₁_mul_d_of_modEq_one"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "139-140"
  statement_hash: "bd456728684f"
  proof_hash: "8e342a6cfde1"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, define the [cyclotomic order](../definitions/grh_parameters_n1.md) $`N_1(s)=N_0\bigl(3^{\lfloor\log_3 s\rfloor+5}2^s\bigr)`$, where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. For every $`s,p\in\mathbb N`$, if $`p`$ is prime and $`p\equiv 1\pmod{N_1(s)d}`$, then $`p\nmid N_1(s)d`$. Congruence modulo $`M`$ means equality of natural-number remainders, with $`a\bmod 0=a`$.

## Proof

Set $`M=N_1(s)d`$ and suppose $`p\mid M`$. For every $`a\in\mathbb N`$, division with remainder gives $`a=(a\bmod M)+Mq`$, where $`q`$ is the natural-number quotient of $`a`$ by $`M`$. This holds also for $`M=0`$, when $`q=0`$ and $`a\bmod M=a`$. Since $`p\mid Mq`$, reducing the identity modulo $`p`$ gives $`a\bmod p=(a\bmod M)\bmod p`$. The hypothesis $`p\bmod M=1\bmod M`$ therefore gives $`p\bmod p=1\bmod p`$. Primality gives $`p\ge 2`$, so the left-hand remainder is $`0`$ and the right-hand remainder is $`1`$. This contradiction proves $`p\nmid M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L139-L140)

```lean
@[local simp] lemma not_dvd_N₁_mul_d_of_modEq_one : ¬p ∣ P.N₁ s * P.d :=
  g.dvd_iff.mt (by simp [hp.1.ne_one])
```
