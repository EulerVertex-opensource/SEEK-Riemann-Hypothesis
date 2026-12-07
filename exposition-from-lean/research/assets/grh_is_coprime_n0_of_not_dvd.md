---
type: lemma
title: "Integer coprimality of $p$ and $N_0$ when $p$ does not divide $N_1(s)$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.isCoprime_N₀_of_not_dvd"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "39-40"
  statement_hash: "d472e310b274"
  proof_hash: "aabe0ccfc6d5"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, set

```math
N_1(s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}\,2^s,
```

where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. For every $`s,p\in\mathbb N`$ with $`p`$ prime, if $`p\nmid N_1(s)`$ in $`\mathbb N`$, then $`p`$ and $`N_0`$, viewed as integers, are coprime in the Bézout sense. That is, there exist $`u,v\in\mathbb Z`$ such that

```math
up+vN_0=1\quad\text{in }\mathbb Z.
```

## Proof

Fix $`s,p\in\mathbb N`$ with $`p`$ prime and $`p\nmid N_1(s)`$. Put $`T=3^{\lfloor\log_3 s\rfloor+5}2^s`$. If $`p\mid N_0`$ in $`\mathbb N`$, then $`N_0=pk`$ for some $`k\in\mathbb N`$, so $`N_1(s)=N_0T=p(kT)`$. This contradicts the hypothesis, and hence $`p\nmid N_0`$. Since $`p`$ is prime, a natural number is coprime to $`p`$ exactly when $`p`$ does not divide it, so $`\gcd(p,N_0)=1`$ in $`\mathbb N`$. The nonnegative gcd of $`p`$ and $`N_0`$ as integers equals this natural gcd, since the two integers have absolute values $`p`$ and $`N_0`$. Bézout’s identity over $`\mathbb Z`$ therefore gives integers $`u,v`$ with $`up+vN_0=1`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L39-L40)

```lean
lemma isCoprime_N₀_of_not_dvd :
  IsCoprime (p : ℤ) P.N₀ := mod_cast by grind [hp.1.coprime_iff_not_dvd]
```
