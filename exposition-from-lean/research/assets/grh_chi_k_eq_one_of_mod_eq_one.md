---
type: lemma
title: "The quadratic character is one on the residue class of one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_2, grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.chiK_eq_one_of_modEq_one"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "137-137"
  statement_hash: "422f1d270adf"
  proof_hash: "98390a454269"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) with natural-number entries $`N_0`$ and $`d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, set $`N_1(s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. Let $`\chi_K\colon\mathbb Z/d\mathbb Z\to\mathbb Z`$ be the Legendre symbol modulo $`d`$. For every $`s,p\in\mathbb N`$, if $`p\equiv 1\pmod{N_1(s)d}`$, then $`\chi_K(\overline p)=1`$, where $`\overline p`$ denotes the residue class of $`p`$ modulo $`d`$.

## Proof

Fix $`s,p\in\mathbb N`$ and assume $`p\equiv 1\pmod{N_1(s)d}`$. The difference $`p-1`$, taken in $`\mathbb Z`$, is divisible by $`N_1(s)d`$. Since $`d`$ divides $`N_1(s)d`$, it also divides $`p-1`$. Thus $`\overline p=\overline 1`$ in $`\mathbb Z/d\mathbb Z`$. Since $`d`$ is prime, $`\overline 1`$ is nonzero and is the square of $`\overline 1`$. The Legendre symbol has value $`1`$ on every nonzero square, so $`\chi_K(\overline p)=\chi_K(\overline 1)=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L137-L137)

```lean
lemma chiK_eq_one_of_modEq_one : chiK P.d p = 1 := by simp [natCast_eq_natCast' _ _ g.of_mul_left]
```
