---
type: theorem
title: "The tame Hilbert symbol"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. V, §3, Prop. (3.1), p. 333 (PDF p. 346); Prop. (3.4) with the notation ω(u) before it, p. 335 (PDF p. 348), proof p. 336 (PDF p. 349)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a nonarchimedean local field with valuation ring $`\mathcal O`$, maximal ideal $`\mathfrak p`$, residue field $`\kappa=\mathcal O/\mathfrak p`$ of $`q`$ elements, and normalized valuation $`v\colon K^\times\to\mathbb Z`$. Reduction modulo $`\mathfrak p`$ maps the group $`\mu_{q-1}`$ of $`(q-1)`$-th roots of unity in $`K`$ isomorphically onto $`\kappa^\times`$; for $`u\in\mathcal O^\times`$ write $`\omega(u)\in\mu_{q-1}`$ for the unique root of unity with $`\omega(u)\equiv u\pmod{\mathfrak p}`$. Let $`(\,\cdot\,,L/K)`$ denote the local norm residue symbol of a finite abelian extension $`L/K`$, normalized so that a uniformizer maps to the Frobenius automorphism in unramified extensions.

Let $`n`$ be a positive divisor of $`q-1`$, so that $`\mu_n\subseteq K`$. For $`a,b\in K^\times`$ the Hilbert symbol $`(a,b)\in\mu_n`$ is defined by

```math
(a,K(\sqrt[n]{b})/K)\,\sqrt[n]{b}=(a,b)\,\sqrt[n]{b},
```

which does not depend on the choice of the $`n`$-th root $`\sqrt[n]{b}`$. With $`\alpha=v(a)`$ and $`\beta=v(b)`$, the unit $`(-1)^{\alpha\beta}b^\alpha a^{-\beta}`$ satisfies

```math
(a,b)=\omega\!\left((-1)^{\alpha\beta}\,\frac{b^{\alpha}}{a^{\beta}}\right)^{(q-1)/n}.
```

In particular, if $`u\in\mathcal O^\times`$, $`\pi`$ is a uniformizer of $`K`$, and $`\varpi`$ is a root of $`X^{q-1}=\pi`$, then

```math
(u,K(\varpi)/K)\,\varpi=\omega(u)^{-1}\,\varpi.
```
