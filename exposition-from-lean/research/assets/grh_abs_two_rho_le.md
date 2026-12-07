---
type: lemma
title: "The absolute value of two rho is bounded by the cardinality of the index set"
status: draft
source:
  kind: note
  location: "Appendix A, item A.574 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "abs_twoRho_le"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "110-110"
---

## Statement

Let $`n`$ be a finite type. Let $`r`$ be a relation on $`n`$ with decidable values, and let $`i \in n`$. Then for every weight function $`l : n \to \mathbb{Z}`$,

```math
\bigl|\,\mathrm{two\,rho}(l, r, i)\,\bigr| \le |n| ,
```

where the inequality holds in $`\mathbb{Z}`$ and $`|n|`$, the cardinality of $`n`$, is cast from $`\mathbb{N}`$ to $`\mathbb{Z}`$. Here

```math
\mathrm{two\,rho}(l,r,i) \;=\; \#\{\,j\in n : r\,i\,j \wedge l(j)<l(i)\,\} \;-\; \#\{\,j\in n : r\,i\,j \wedge l(i)<l(j)\,\} \in \mathbb{Z},
```

with each cardinality a natural number cast to $`\mathbb{Z}`$ before subtracting.

Quantifier order: $`n`$, its finiteness, $`r`$ with its decidability, and $`i`$ are fixed context parameters. The statement is then $`\forall\, l : n\to\mathbb{Z}`$. The ambient $`\varepsilon`$, $`h`$, $`h'`$ and the gap hypothesis do not occur in the statement. So no gap hypothesis is assumed. The proof below uses none, so the result holds either way.

## Proof

Fix $`n`$, $`r`$, $`i`$ and $`l : n \to \mathbb{Z}`$. Define the two finite sets

```math
A=\{\,j : r\,i\,j \wedge l(j)<l(i)\,\},\qquad B=\{\,j : r\,i\,j \wedge l(i)<l(j)\,\}.
```

Both are subsets of the full index set, defined using the decidability of $`r`$ and the decidable order on $`\mathbb{Z}`$. Write $`a=\#A`$ and $`b=\#B`$, so $`\mathrm{two\,rho}(l,r,i)=a-b`$ in $`\mathbb{Z}`$.

**Step 1: $`A`$ and $`B`$ are disjoint.** Suppose $`j\in A\cap B`$. Then $`l(j)<l(i)`$ and $`l(i)<l(j)`$, which contradicts the asymmetry of $`<`$ on $`\mathbb{Z}`$. So $`A\cap B=\emptyset`$.

**Step 2: $`a+b\le |n|`$.** Since $`A`$ and $`B`$ are disjoint, $`\#(A\cup B)=a+b`$. Also $`A\cup B\subseteq n`$, so $`\#(A\cup B)\le \#n=|n|`$. Hence

```math
a+b\le |n| \quad\text{in } \mathbb{N}, \text{ and therefore in } \mathbb{Z}.
```

**Step 3: the absolute value.** Since $`a,b\ge 0`$ in $`\mathbb{Z}`$, we have $`a-b\le a\le a+b`$ and $`-(a-b)=b-a\le b\le a+b`$. Therefore

```math
|a-b|=\max(a-b,\,b-a)\le a+b\le |n|.
```

This is exactly $`|\mathrm{two\,rho}(l,r,i)|\le |n|`$. Nothing beyond finiteness of $`n`$, decidability of $`r`$ and the linear order on $`\mathbb{Z}`$ was used. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L110-L110)

```lean
lemma abs_twoRho_le l : |twoRho l r i| ≤ card n := by grind
```
