---
type: theorem
title: "Additivity of length along a submodule and its quotient"
status: draft
source:
  kind: textbook
  paper_id: eisenbud_commutative_algebra
  location: "§2.4, definition of length and Theorem 2.13(a), p. 72 (PDF p. 86); proof of 2.13(a), p. 73 (PDF p. 87). Additivity itself is not stated."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`R`$ be a commutative ring. For an $`R`$-module $`X`$ let $`\mathrm{length}_R(X)\in\mathbb N\cup\{\infty\}`$ be the supremum of the integers $`n\ge0`$ for which there is a strictly increasing chain $`X_0\subsetneq X_1\subsetneq\dots\subsetneq X_n`$ of $`R`$-submodules of $`X`$ (so $`\mathrm{length}_R(X)<\infty`$ exactly when $`X`$ has a composition series, and then it is the length of any composition series). Let $`M`$ be an $`R`$-module and $`N\subseteq M`$ a submodule. Then

```math
\mathrm{length}_R(M)=\mathrm{length}_R(N)+\mathrm{length}_R(M/N)
```

in $`\mathbb N\cup\{\infty\}`$, with $`a+\infty=\infty+a=\infty`$. In particular $`M`$ has finite length if and only if $`N`$ and $`M/N`$ both have finite length, and $`\mathrm{length}_R(N)\le\mathrm{length}_R(M)`$, $`\mathrm{length}_R(M/N)\le\mathrm{length}_R(M)`$. Isomorphic modules have the same length.
