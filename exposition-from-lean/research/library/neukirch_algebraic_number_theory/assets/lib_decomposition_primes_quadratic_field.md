---
type: theorem
title: "Decomposition of primes in a quadratic field"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. I, Prop. (8.5), p. 50 (PDF p. 66) (odd p ∤ D, split case); Ch. I, Prop. (8.2), p. 46 (PDF p. 62) (trichotomy); Ch. I, Prop. (8.3), p. 47-48 (PDF p. 63-64) (Kummer-Dedekind); Ch. I, §2, Exercise 4, p. 15 (PDF p. 31) (d_K, exercise); Ch. III, Cor. (2.12), p. 202 (PDF p. 216) (ramified iff p | d_K)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`D\neq0,1`$ be a squarefree integer, let $`K=\mathbb Q(\sqrt D)`$ with ring of integers $`\mathcal O_K`$ and discriminant $`d_K`$ (equal to $`D`$ if $`D\equiv1\pmod4`$ and to $`4D`$ otherwise), and let $`p`$ be a prime number. Then exactly one of the following holds:

1. $`p\mathcal O_K=\mathfrak p\mathfrak p'`$ with prime ideals $`\mathfrak p\neq\mathfrak p'`$ of absolute norm $`p`$ ($`p`$ splits);
2. $`p\mathcal O_K`$ is a prime ideal, of absolute norm $`p^2`$ ($`p`$ is inert);
3. $`p\mathcal O_K=\mathfrak p^2`$ with a prime ideal $`\mathfrak p`$ of absolute norm $`p`$ ($`p`$ ramifies).

The prime $`p`$ ramifies if and only if $`p\mid d_K`$. If $`p`$ is odd and $`p\nmid d_K`$, then $`p`$ splits if $`\bigl(\tfrac{D}{p}\bigr)=1`$ and is inert if $`\bigl(\tfrac{D}{p}\bigr)=-1`$, where $`\bigl(\tfrac{\cdot}{p}\bigr)`$ is the Legendre symbol. If $`D\equiv1\pmod4`$, then $`2`$ splits if $`D\equiv1\pmod8`$ and is inert if $`D\equiv5\pmod8`$.
