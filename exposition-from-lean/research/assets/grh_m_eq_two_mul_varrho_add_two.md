---
type: lemma
title: "The number of lifts in terms of the index parameter"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_u3f1, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.m_eq_two_mul_varrho_add_two"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "27-27"
  statement_hash: "7f3d53651565"
  proof_hash: "040d5bca0566"
---

## Statement

For every [parameter record](../definitions/grh_parameters_2.md) $`P`$ and every [admissible data record](../definitions/grh_data_2.md) $`D`$ for $`P`$, let $`m\in\mathbb N`$ be the parameter $`m`$ of $`D`$ and let $`\varrho=\max\{\lfloor m/2\rfloor-1,0\}`$ be its [truncated half-count of lifts](../definitions/grh_data_u3f1.md). Then

```math
m=2\varrho+2.
```

## Proof

The power condition on $`m`$ in the definition of admissible data supplies an exponent $`e\in\mathbb N`$ with $`m=2^{e+1}`$. Put $`k=2^e`$. Then $`k\ge 1`$ because a power of $`2`$ is a positive integer, and $`m=2k`$. Thus $`\lfloor m/2\rfloor=k`$. In the definition of $`\varrho`$, the subtraction is therefore $`k-1`$, which is nonnegative. Hence $`\varrho+1=k`$, and distributivity gives $`2\varrho+2=2(\varrho+1)=2k=m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L27-L27)

```lean
/-- The number of lifts satisfies m = 2ϱ + 2, where ϱ = `Data.ϱ` is ⌊m/2⌋ − 1 truncated at
zero; so m is even and at least 2. -/
@[grind! .] lemma m_eq_two_mul_varrho_add_two : D.m = 2 * D.ϱ + 2 := by grind [ϱ]
```
