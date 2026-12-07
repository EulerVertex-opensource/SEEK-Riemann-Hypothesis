---
type: lemma
title: "Nonnegativity and absolute bound for the residue-class von Mangoldt weight"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lambda_class, grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lambdaClass_nonneg_and_abs_le"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "41-43"
  statement_hash: "69b613ee23de"
  proof_hash: "c4edb4be9847"
---

## Statement

Let $`d\in\mathbb N`$ be prime. For every $`M,\nu\in\mathbb N`$, the real-valued [weight](../definitions/grh_lambda_class.md) $`\lambda_{d,M}(\nu)`$ satisfies

```math
0\le \lambda_{d,M}(\nu)\qquad\text{and}\qquad |\lambda_{d,M}(\nu)|\le 2\nu,
```

where $`\nu`$ on the right is viewed as a real number. The weight is $`\Lambda(\nu)(1-\chi_K(\nu))`$ if $`\nu\equiv 1\pmod M`$, and $`0`$ otherwise. Here $`\Lambda`$ is the von Mangoldt function, and $`\chi_K(\nu)`$, the quadratic character modulo $`d`$, is $`0`$ if the residue of $`\nu`$ modulo $`d`$ is zero, $`1`$ if it is a nonzero square, and $`-1`$ otherwise. The square rule also applies at $`d=2`$. For $`M=0`$, the congruence means $`\nu=1`$.

## Proof

By definition, $`\lambda_{d,M}(\nu)`$ is the product of the residue-class restriction of $`\Lambda`$ with $`1-\chi_K(\nu)`$. The restriction is $`\Lambda(\nu)`$ when the images of $`\nu`$ and $`1`$ in $`\mathbb Z/M\mathbb Z`$ agree, and $`0`$ otherwise. At $`M=0`$ this equality is tested in $`\mathbb Z`$. The definition of $`\chi_K`$ gives the three cases in the statement, so $`1-\chi_K(\nu)`$ is respectively $`1`$, $`0`$, or $`2`$. Thus $`\lambda_{d,M}(\nu)`$ is one of $`0`$, $`\Lambda(\nu)`$, and $`2\Lambda(\nu)`$.

The von Mangoldt function is nonnegative, $`\Lambda(\nu)\ge 0`$. All three possible values of the weight are therefore nonnegative and at most $`2\Lambda(\nu)`$. For $`\nu>0`$, $`\Lambda(\nu)\le \log(\nu)\le \nu`$. At $`\nu=0`$, the bound $`\Lambda(\nu)\le\log\nu`$ gives $`\Lambda(0)\le 0`$ with the convention $`\log(0)=0`$. Hence $`\Lambda(\nu)\le \nu`$ for every natural $`\nu`$. Since the weight is nonnegative, its absolute value equals the weight and is at most $`2\Lambda(\nu)\le 2\nu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L41-L43)

```lean
lemma lambdaClass_nonneg_and_abs_le ν : 0 ≤ lambdaClass d M ν ∧ |lambdaClass d M ν| ≤ 2 * ν := by
  simp [lambdaClass, chiK, Set.indicator, quadraticCharFun, sub_ite]
  grind [vonMangoldt_nonneg, vonMangoldt_le_log, Real.log_le_self]
```
