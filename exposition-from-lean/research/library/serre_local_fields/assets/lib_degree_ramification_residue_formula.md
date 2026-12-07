---
type: theorem
title: "Degree equals ramification index times residue degree"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Ch. II, §2, Prop. 3 and Cor. 1-2, pp. 28-29 (PDF pp. 36-37)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a field complete with respect to a discrete valuation $`v_K`$, normalized so that $`v_K(K^\times)=\mathbb Z`$, with valuation ring $`A`$ and residue field $`k`$. Let $`L/K`$ be a finite separable extension of degree $`n`$. Then $`v_K`$ extends uniquely to a discrete valuation of $`L`$, the field $`L`$ is complete, and its valuation ring $`B`$ is the integral closure of $`A`$ in $`L`$ and a free $`A`$-module of rank $`n`$. Let $`v_L`$ be the normalized valuation of $`L`$, let $`e`$ be the ramification index, so that $`v_L(a)=e\,v_K(a)`$ for every $`a\in K^\times`$, and let $`f=[l:k]`$ be the degree of the residue field $`l`$ of $`L`$ over $`k`$. Then

```math
n=ef.
```

In particular, if $`k`$ is finite with $`q`$ elements, then $`l`$ has $`q^f`$ elements.
