---
type: theorem
title: "Finite extensions of a henselian discretely valued field: $n=ef$"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. II, Prop. (6.8) and its proof, p. 150-151 (PDF p. 165-166); Theorem (6.2), p. 144 (PDF p. 159); Theorem (6.6), p. 147 (PDF p. 162); definitions of e, f, p. 149-150 (PDF p. 164-165)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a field of characteristic $`0`$ with a discrete valuation $`v_K`$, normalized so that $`v_K(K^\times)=\mathbb Z`$, with valuation ring $`\mathcal O_K`$ and finite residue field of $`q`$ elements. Assume that $`v_K`$ has exactly one extension to an algebraic closure $`\overline K`$, that is, $`K`$ is henselian with respect to $`v_K`$. Equivalently, the valuation ring of $`\overline K`$ over $`\mathcal O_K`$ is stable under $`\mathrm{Gal}(\overline K/K)`$. This holds, for example, when $`K`$ is complete, or when $`K`$ is the decomposition field of a valuation of $`\overline K`$ over a discrete valuation of a number field.

Let $`L\subseteq\overline K`$ be a finite extension of $`K`$ of degree $`n=[L:K]`$, the index of $`\mathrm{Gal}(\overline K/L)`$ in $`\mathrm{Gal}(\overline K/K)`$. Then $`L`$ is again henselian. The unique extension of $`v_K`$ to $`L`$ is a discrete valuation, and its valuation ring $`\mathcal O_L`$ is the integral closure of $`\mathcal O_K`$ in $`L`$, a free $`\mathcal O_K`$-module of rank $`n`$. Let $`v_L`$ be the normalized valuation of $`L`$, let $`e`$ be the ramification index, so that $`v_L(a)=e\,v_K(a)`$ for $`a\in K^\times`$, and let $`f`$ be the residue degree. Then

```math
n=ef,
```

and the residue field of $`L`$ has $`q^f`$ elements. Consequently, for every nonzero $`a\in\mathcal O_K`$,

```math
\#\bigl(\mathcal O_L/a\mathcal O_L\bigr)=\#\bigl(\mathcal O_K/a\mathcal O_K\bigr)^{n}.
```
