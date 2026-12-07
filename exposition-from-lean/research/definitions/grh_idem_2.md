---
type: definition
title: "Idempotent finite adele attached to a set of finite places"
status: draft
source:
  kind: note
  location: "Appendix A, item A.100 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "idem"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "31-31"
---

## Statement

The finite adele $`\mathrm{idem}(S)`$ has component $`1`$ at every finite place in $`S`$ and component $`0`$ at every finite place outside $`S`$.

**Scope and conventions.** Let $`E`$ be a number field. Let $`\Sigma_f(E)`$ be the set of finite places of $`E`$. Let $`\mathbb{A}_f(E)`$ be the finite adele ring of $`E`$, defined as the restricted product of the completions at the finite places of $`E`$ with respect to the local completions of $`\mathcal O_E`$. Let $`S \subseteq \Sigma_f(E)`$ be an arbitrary subset. It need not be finite.

**Definition.** The element $`\mathrm{idem}(S) \in \mathbb{A}_f(E)`$ is the family $`(x_w)_{w \in \Sigma_f(E)}`$ given by

```math
x_w = \begin{cases} 1 & \text{if } w \in S, \\ 0 & \text{if } w \notin S. \end{cases}
```

This family lies in the restricted product because every component is $`0`$ or $`1`$. Both lie in the local integers at every $`w`$, so the family is integral at all but finitely many places, in fact at all of them. The preceding componentwise check establishes this membership. The definition uses the law of excluded middle for $`w \in S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L31-L31)

```lean
noncomputable def idem : 𝔸f E := ⟨(if · ∈ S then 1 else 0), by simp [ite_mem]⟩
```
