---
type: theorem
title: "Grunwald–Wang theorem with ramification in a set of density one"
status: draft
source:
  kind: textbook
  paper_id: neukirch_cohomology_number_fields
  location: "Theorem (9.2.7), IX §2, p. 540 (PDF p. 554), proof p. 541 (PDF p. 555); special case: Definitions (9.1.5) and (9.1.7), p. 526-527 (PDF p. 540-541), Lemma (9.1.8) and Remark 1, p. 527 (PDF p. 541), Remark 3, p. 528 (PDF p. 542); H^1 = Hom for trivial modules: I §2, p. 15 (PDF p. 29). Related: Theorem (9.2.8) (Grunwald-Wang), p. 541 (PDF p. 555), and IX §2 Exercise 2, p. 543 (PDF p. 557) [2nd edition, electronic version 2.3 (2020)]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with absolute Galois group $`G_K`$, and for each place $`v`$ of $`K`$ fix a decomposition group $`G_{K_v}\subseteq G_K`$. Let $`S\subseteq T`$ be sets of places of $`K`$ such that $`S`$ is finite and $`T`$ has Dirichlet density $`1`$. Let $`A`$ be a finite abelian group, with trivial Galois action, whose exponent $`m`$ is not divisible by $`8`$. For each $`v\in S`$ let $`\chi_v\colon G_{K_v}\to A`$ be a continuous homomorphism. Then there is a continuous homomorphism
```math
\chi\colon G_K\to A
```
that is unramified at every place $`v\notin T`$ (that is, $`\chi`$ factors through the Galois group of the maximal extension of $`K`$ unramified outside $`T`$) and satisfies $`\chi|_{G_{K_v}}=\chi_v`$ for every $`v\in S`$.

When $`8\mid m`$ the conclusion can fail, as Wang's counterexample over $`\mathbb Q`$ shows; the exceptions form the special case of the Grunwald–Wang theorem, which concerns the places of $`K`$ above $`2`$.
