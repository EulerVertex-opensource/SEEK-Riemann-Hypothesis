---
type: lemma
title: "The splitting character is unramified at every finite place"
status: draft
source:
  kind: note
depends_on: [grh_upsilon_eq_at_unif_zpow]
uses_definitions: [grh_splitting_char, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "WeilData.charUnramifiedAt_upsilon"
  module: "Lib.ClassField.HeckeL.AutCharLFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/AutCharLFunction.lean"
  lines: "46-47"
  statement_hash: "8a787d537c95"
  proof_hash: "4726da7b3abf"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\upsilon`$ be a splitting character of $`E`$. Thus $`\upsilon`$ is a continuous circle-valued character of $`\mathbb A_E^\times`$ that is trivial on the principal ideles, satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$, and satisfies $`\upsilon(x)=\prod_{w\mid\infty}x_w/|x_w|`$ whenever the finite component of $`x`$ is a unit of the subring of finite adeles integral at every finite place.

Let $`\upsilon_f\colon\mathbb A_{E,f}^\times\to\mathbb C^\times`$ be its restriction via $`a\mapsto(1,a)`$. For every finite place $`v`$ and every $`u\in E_v^\times`$ whose multiplicative valuation $`V_v(u)`$ is $`1`$, we have

```math
\upsilon_f([u]_v)=1,
```

where $`[u]_v`$ is the finite idele with component $`u`$ at $`v`$ and component $`1`$ at every other finite place.

## Proof

The idele $`(1,[u]_v)`$ has archimedean components $`1`$, and its finite part is a unit of $`\widehat{\mathcal O}_E`$ because $`V_v(u)=1`$. The defining property of the splitting character therefore gives $`\upsilon_f([u]_v)=\prod_{w\mid\infty}1/|1|=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/AutCharLFunction.lean#L46-L47)

```lean
lemma WeilData.charUnramifiedAt_upsilon [SplittingChar E] (v : FinPlace E) : CharUnramifiedAt
  υ.finPart v := by simp_all [CharUnramifiedAt, HeckeChar.finPart, upsilon_eq_atUnif_zpow v]
```
