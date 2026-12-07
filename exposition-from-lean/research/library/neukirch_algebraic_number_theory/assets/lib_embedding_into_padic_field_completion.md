---
type: theorem
title: "Embeddings of a number field into an algebraic closure of Q_p and completions"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. II, Extension Theorem (8.1), p. 161-162 (PDF p. 176-177), with the construction before it, §8, p. 160-161 (PDF p. 175-176); special case K = Q, v = | |_p"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`E`$ be a number field, $`p`$ a prime, $`\overline{\mathbb Q}_p`$ an algebraic closure of $`\mathbb Q_p`$, and $`|\cdot|`$ the unique extension of the $`p`$-adic absolute value $`|\cdot|_p`$ to $`\overline{\mathbb Q}_p`$. Let $`\tau\colon E\to\overline{\mathbb Q}_p`$ be a field embedding. Then $`x\mapsto|\tau(x)|`$ is an absolute value on $`E`$ extending $`|\cdot|_p`$ on $`\mathbb Q`$, hence defines a place $`w`$ of $`E`$ above $`p`$, and every place of $`E`$ above $`p`$ arises in this way. The embedding $`\tau`$ extends uniquely to a continuous embedding
```math
\tau_w\colon E_w\longrightarrow\overline{\mathbb Q}_p
```
of the completion of $`E`$ at $`w`$; it is isometric for the absolute value of $`E_w`$ extending $`|\tau(\cdot)|`$, and its image is the composite field $`\mathbb Q_p\,\tau(E)`$, a finite extension of $`\mathbb Q_p`$. Two embeddings $`\tau,\tau'`$ define the same place if and only if $`\tau'=\sigma\circ\tau`$ for some $`\sigma\in\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$.
