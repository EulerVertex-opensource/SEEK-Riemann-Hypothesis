---
type: theorem
title: "Galois character attached to an algebraic Hecke character"
status: draft
source:
  kind: textbook
  paper_id: serre_abelian_ladic_representations
  location: "Ch. II, §2.3, (***) and Proposition, pp. II-10-II-12 (PDF pp. 60-62); §2.4, Exercise, p. II-17 (PDF p. 67); §2.5, Proposition and Remark, pp. II-18-II-19 (PDF pp. 68-69); §2.6, Proposition, p. II-22 (PDF p. 72); Frobenius convention Ch. I, §2.1, p. I-6 (PDF p. 26)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with idele group $`\mathbb A_K^\times`$ and finite idele group $`\mathbb A_{K,f}^\times`$, and let $`\mathrm{Art}_K\colon\mathbb A_K^\times\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ be the global Artin map, normalized so that for each finite place $`v`$ its restriction $`\mathrm{Art}_v`$ to $`K_v^\times`$ sends uniformizers to arithmetic Frobenius elements. Let $`\chi\colon\mathbb A_{K,f}^\times\to\mathbb C^\times`$ be a homomorphism with open kernel, and suppose there are integers $`m_\sigma`$, indexed by the field embeddings $`\sigma\colon K\to\mathbb C`$, such that

```math
\chi(a)=\prod_\sigma\sigma(a)^{m_\sigma}\qquad\text{for every }a\in K^\times,
```

with $`a`$ embedded diagonally in $`\mathbb A_{K,f}^\times`$; thus $`\chi`$ is an algebraic Hecke character with infinity type $`(m_\sigma)_\sigma`$. Let $`p`$ be a prime and $`\iota\colon\mathbb C\to\overline{\mathbb Q}_p`$ a field isomorphism. For each $`\sigma`$, the embedding $`\iota\circ\sigma\colon K\to\overline{\mathbb Q}_p`$ is continuous for the topology of exactly one place $`v(\sigma)`$ of $`K`$ above $`p`$ and extends continuously to the completion $`K_{v(\sigma)}`$.

Then there is a unique continuous homomorphism $`\psi\colon\mathrm{Gal}(\overline K/K)\to\overline{\mathbb Q}_p^\times`$ such that, for every idele $`x`$ with finite part $`x_f`$ and components $`x_v`$,

```math
\psi\bigl(\mathrm{Art}_K(x)\bigr)=\iota\bigl(\chi(x_f)\bigr)\prod_\sigma(\iota\circ\sigma)\bigl(x_{v(\sigma)}\bigr)^{-m_\sigma}.
```

In particular, for a finite place $`v`$ and $`y\in K_v^\times`$, viewed as the finite idele with component $`y`$ at $`v`$ and $`1`$ elsewhere,

```math
\psi\bigl(\mathrm{Art}_v(y)\bigr)=\iota\bigl(\chi(y)\bigr)\prod_{\sigma:\,v(\sigma)=v}(\iota\circ\sigma)(y)^{-m_\sigma},
```

where the product is empty when $`v\nmid p`$. If $`v\nmid p`$ and $`\chi`$ is trivial on $`\mathcal O_{K_v}^\times`$, then $`\psi`$ is unramified at $`v`$ and $`\psi(\mathrm{Frob}_v)=\iota(\chi(\varpi_v))`$ for the arithmetic Frobenius $`\mathrm{Frob}_v`$ and any uniformizer $`\varpi_v`$ of $`K_v`$.
