---
type: theorem
title: "Conductor formula for the different"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Ch. III, §6, Prop. 11 and Cor. 1-2, pp. 55-57 (PDF pp. 62-64); standing hypotheses Ch. III intro and §3, pp. 47, 50 (PDF pp. 54, 57)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`A`$ be a Dedekind domain with fraction field $`K`$, let $`L/K`$ be a finite separable extension, let $`B`$ be the integral closure of $`A`$ in $`L`$, and let $`\mathfrak D_{B/A}`$ be the different of $`B`$ over $`A`$. Let $`x\in B`$ satisfy $`L=K(x)`$, let $`g\in A[X]`$ be the minimal polynomial of $`x`$ over $`K`$, and let

```math
\mathfrak f=\{b\in B:\ bB\subseteq A[x]\}
```

be the conductor of $`A[x]`$ in $`B`$. Then

```math
g'(x)\,B=\mathfrak f\cdot\mathfrak D_{B/A}.
```

In particular $`\mathfrak D_{B/A}=g'(x)B`$ if and only if $`B=A[x]`$.
