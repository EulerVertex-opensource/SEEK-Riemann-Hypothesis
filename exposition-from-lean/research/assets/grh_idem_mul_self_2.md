---
type: lemma
title: "The indicator idempotent of a set of finite places is idempotent"
status: draft
source:
  kind: note
  location: "Appendix A, item A.102 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "idem_mul_self"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "42-42"
---

## Statement

Let $`E`$ be a number field and let $`\Sigma_f(E)`$ be its set of finite places. Write $`\mathbb{A}_f(E)`$ for the ring of finite adeles. This is the restricted product of the completions $`E_w`$ with respect to the local integer rings $`\mathcal{O}_w`$, with componentwise operations. Let $`S \subseteq \Sigma_f(E)`$ be any set of finite places. Define $`e_S \in \mathbb{A}_f(E)`$ by

```math
(e_S)_w = \begin{cases} 1 & w \in S,\\ 0 & w \notin S. \end{cases}
```

Then

```math
e_S\cdot e_S = e_S
```

in $`\mathbb{A}_f(E)`$.

## Proof

**Well-definedness of $`e_S`$.** An element of the restricted product is a family $`(x_w)_w`$ with $`x_w \in E_w`$ such that $`x_w \in \mathcal{O}_w`$ for all but finitely many $`w`$. The family $`e_S`$ has every component in $`\{0,1\} \subseteq \mathcal{O}_w`$. So the condition holds for every $`w`$. Hence $`e_S \in \mathbb{A}_f(E)`$.

**Reduction to components.** Multiplication in $`\mathbb{A}_f(E)`$ is componentwise, so $`(xy)_w = x_w y_w`$. Two finite adeles are equal if and only if all their components agree. So it suffices to prove, for every finite place $`w`$,

```math
(e_S)_w \cdot (e_S)_w = (e_S)_w .
```

There are two cases.

- If $`w \in S`$, both sides are $`1\cdot 1`$ and $`1`$, respectively. These are equal.
- If $`w \notin S`$, both sides are $`0\cdot 0`$ and $`0`$, respectively. These are equal.

The two cases are exhaustive, so the identity holds at every $`w`$. Therefore $`e_S^2 = e_S`$. $`\qquad\blacksquare`$

The proof applies extensionality, expands $`e_S`$ at a place via the local lemma “coordinates of a finite adele idempotent”, splits on whether $`w \in S`$, and closes each case by $`1\cdot 1 = 1`$ or $`0\cdot 0 = 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L42-L42)

```lean
lemma idem_mul_self : idem S * idem S = idem S := by aesop
```
